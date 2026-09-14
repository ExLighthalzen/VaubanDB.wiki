# vauban-executor

Crate `vauban-executor`: runs a bound statement and produces its rows.

# Shape of the executor

The executor evaluates scalar expressions and runs a `SELECT` without `FROM` or over
one table, plus the DDL of databases, tables and indexes. There is no volcano operator:
[`execute`] returns a **materialised** [`RowSet`] instead of writing to a
`session::ResultSink`, because `session` depends on `executor`, so `executor` cannot
name its types, and `ResultSink` speaks of `tds::ColumnMeta`, which the synchronous
engine must not depend on. A `SELECT` without `FROM` yields zero or one row, so
materialising costs nothing there. Where `ResultSink` and an `Operator` trait live once
millions of rows have to be streamed is an open question.

For the same reason [`ExecContext`] holds neither an `Engine` nor a `SessionState`:
the two things a scalar evaluation needs from the session already exist without
creating a cycle, `sysfn::EvalContext` and `binder::SessionOptions`. The structure
carries the engine parts side by side — storage, transaction manager, catalogue and
statement snapshot — because `Engine` is a type of `session`. The cancellation token
and the batch variables are not carried yet.

# Reading a table and running DDL

[`LogicalPlan::Scan`](vauban_binder::LogicalPlan::Scan) reads one table over
`storage.scan`, still materialised, and a
[`ColumnRef`](vauban_binder::BoundExprKind::ColumnRef) is evaluated by position in the
row of the node below. A statement that touches no table keeps the scalar shape through
[`ExecContext::scalar`].

The DDL of databases and tables runs through `catalog`, in the transaction the caller
opened ([`ExecContext::with_handle`]), and answers [`ExecOutcome::NoRows`] for it and
for a `USE`: neither sends column metadata, and what a `USE` changes belongs to
`session`.

The two index statements are routed from the same `Ddl` match to `ddl_index.rs`:
`CREATE INDEX` hands `catalog.create_index` the `IndexDef` the binder resolved, and
`DROP INDEX` turns the name and table it was written with into the identifier
`catalog.drop_index` takes. The index of a `PRIMARY KEY` or `UNIQUE` written inside a
`CREATE TABLE` is not replayed there: `catalog.create_table` already created it.

# File plan

| File(s) | Holds |
|---|---|
| `context.rs`, `row.rs`, this file | the context and the result types |
| `expr.rs` | the evaluation of a bound expression |
| `statement.rs`, `plan.rs` | the dispatch on a statement and on a plan node |
| `convert.rs` | `CAST`, `CONVERT` and their `TRY_` twins |
| `pattern.rs` | `LIKE` |
| `errors.rs` | the line a runtime error carries |
| `compile.rs` | the compile-time checks |
| `scan.rs` | reading one table |
| `ddl.rs` | the DDL of databases and tables |
| `ddl_index.rs` | `CREATE INDEX` and `DROP INDEX` |
| `tests/exec_shape.rs` | the names `session` compiles against |

## Contents

- [`compile`](#module-compile)
- [`context`](#module-context)
- [`context::ExecContext`](#methods-of-contextexeccontext)
- [`expr`](#module-expr)
- [`row`](#module-row)
- [`statement`](#module-statement)

## Module `compile`

### `compile::compile`

*Function*

Runs the compile-time checks of one bound statement.

`Ok(())` means the statement reaches execution, which is what makes its column metadata
go out; an `Err` here is an error the client sees **without** a result set.
[`crate::execute`] calls this first, so a caller that only knows `execute` still gets
the checks in the right order; `session` calls it on its own to know where to send the
metadata.

Residual folding differences, `DATEPART` over a literal and `NULLIF` under a length
argument among them, are described in the module documentation.

## Errors

127 and 1060 for a `TOP` row count whose value is known before execution, 536 for a
negative length argument of `LEFT`, `RIGHT` or `SUBSTRING`, and the internal error
50000 for the two `TOP PERCENT` numbers this crate does not raise yet (1031 and 1014)
— those two are compilation errors on SQL Server as well, so their **scope** is right
here even while their number is not.

```rust
fn compile(stmt: &vauban_binder::BoundStatement, ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<()>
```


## Module `context`

### `context::ExecContext`

*Struct*

Everything the executor consults besides the bound statement it runs.

Borrowed, never owned: one context is built per statement by the caller (`session` in
production, the tests otherwise) and lives as long as the execution
(`tests/exec_shape.rs`). A scalar evaluation needs two things; reading a table or
running DDL adds the engine — storage, transaction manager, catalogue, the snapshot
the statement reads through and the transaction it writes in. The cancellation token
and the batch variables are not carried yet.

## Why five fields and not one `Engine`

An `engine: &Engine` grouping storage, transaction manager and catalogue would be the
natural shape, but `Engine` is a type of `session`, and `session` depends on
`executor`: naming it here would reverse the dependency of the engine. The three
references are therefore carried side by side, plus the [`Snapshot`] and the
[`TxnHandle`], which are not part of an `Engine`: the snapshot is taken per statement
by the caller ([`TransactionManager::statement_snapshot`]) and the handle is the
transaction that caller opened; this crate opens no transaction itself.

## Two shapes, one structure

[`ExecContext::scalar`] builds the scalar shape: no storage, no transaction manager, no
catalogue, no snapshot, no transaction handle. It is what a `SELECT` without `FROM`
needs. [`ExecContext::with_engine`] adds what a
[`Scan`](vauban_binder::LogicalPlan::Scan) needs, [`ExecContext::with_catalog`] and
[`ExecContext::with_handle`] what the DDL needs; running one of those without its
field is the internal error 50000 raised by the four accessors, and not a panic
(`context::tests::a_scalar_context_has_no_engine`).

**Generic Parameters:**
- 'a

**Fields:**
- `eval: &'a dyn EvalContext` - Session context for the built-in functions (`GETDATE`, `@@SPID`, `@@ROWCOUNT`…).
- `options: vauban_binder::SessionOptions` - `SET` options that change evaluation (`binder::SessionOptions`).
- `storage: Option<&'a dyn Storage>` - Where the rows live. `None` in a scalar context.
- `txn: Option<&'a vauban_txn::TransactionManager>` - The transaction manager of the server. `None` in a scalar context.
- `catalog: Option<&'a vauban_catalog::Catalog>` - The catalogue, for the statements that read or change metadata. `None` in a scalar
- `snap: Option<&'a vauban_storage::Snapshot>` - What this statement is allowed to see, taken by the caller before the statement
- `handle: Option<&'a vauban_txn::TxnHandle>` - The transaction the caller opened for this statement, which a mutation of the

**Methods:**

- `fn scalar(eval: &'a dyn EvalContext, options: SessionOptions) -> Self` - A context for a statement that touches no table: the scalar shape.
- `fn with_engine(self: Self, storage: &'a dyn Storage, txn: &'a TransactionManager, snap: &'a Snapshot) -> Self` - The same context, plus what reading a table takes.
- `fn with_catalog(self: Self, catalog: &'a Catalog) -> Self` - The same context, plus the catalogue the metadata statements read.
- `fn with_handle(self: Self, handle: &'a TxnHandle) -> Self` - The same context, plus the transaction the DDL takes part in.


## Methods of `context::ExecContext`

### `context::ExecContext::scalar`

*Function*

A context for a statement that touches no table: the scalar shape.

The engine fields are `None`; a plan that needs one answers 50000 instead of
reading it (`context::tests::a_scalar_context_has_no_engine`).

```rust
fn scalar(eval: &'a dyn EvalContext, options: SessionOptions) -> Self
```



### `context::ExecContext::with_catalog`

*Function*

The same context, plus the catalogue the metadata statements read.

```rust
fn with_catalog(self: Self, catalog: &'a Catalog) -> Self
```



### `context::ExecContext::with_engine`

*Function*

The same context, plus what reading a table takes.

`snap` is built by the caller, once per statement
([`TransactionManager::statement_snapshot`]): the executor neither opens nor ends a
transaction.

```rust
fn with_engine(self: Self, storage: &'a dyn Storage, txn: &'a TransactionManager, snap: &'a Snapshot) -> Self
```



### `context::ExecContext::with_handle`

*Function*

The same context, plus the transaction the DDL takes part in.

Kept apart from [`ExecContext::with_engine`] so that a caller that reads rows without
changing metadata hands over no handle: `snap` is what a read needs, the handle is
what a mutation of
the catalogue needs.

```rust
fn with_handle(self: Self, handle: &'a TxnHandle) -> Self
```


## Module `expr`

### `expr::eval_expr`

*Function*

Evaluates one bound expression over `row` and returns its value.

`row` is the row the column references of `expr` are read from. It is `None` for a
statement with no source, an expression of a `SELECT` without `FROM`, and `Some`
under a [`Scan`](vauban_binder::LogicalPlan::Scan), where a
[`ColumnRef`](vauban_binder::BoundExprKind::ColumnRef) takes the value at its `index`
(unit tests `column_ref_reads_the_index` and `column_ref_without_row_is_a_bug`).

A predicate (`=`, `AND`, `NOT`, `IS NULL`…) has no boolean type in T-SQL: it answers a
[`Value::Bit`] for true and false, and [`Value::Null`] for the *unknown* of the
three-valued logic. [`IsNull`](BoundExprKind::IsNull) is the one predicate that never
answers unknown.

## Errors

A runtime error is a `SqlError` with the number SQL Server uses (8134 divide by zero,
8115 overflow, 245 conversion…), raised by `types` or by `sysfn` with no line, and
given one here: each fallible call is wrapped in [`crate::errors::at`] with the `line`
of the node that made it. Nesting takes care of itself, `at` not overwriting a line
that is already set, so the node that failed is the one the client is told about —
where SQL Server names the line of the whole **statement**, a line this crate does not
hold. The gap is described in [`crate::errors`]; it is invisible on a statement written
on one line.

A broken precondition — two operands `types` cannot compare, a variant that is not
evaluated yet — is the internal error 50000 instead, because a bug of the binder is
what produces it.

```rust
fn eval_expr(expr: &vauban_binder::BoundExpr, row: Option<&crate::row::Row>, ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<vauban_types::Value>
```


## Module `row`

### `row::ExecOutcome`

*Enum*

What one executed statement answers.

A `SELECT` produces `Rows`. `NoRows` is the answer of the statements without a result
set (`USE`, DDL); the outcomes of the control flow (`Return`, `Break`, `Continue`) are
not represented yet.

**Variants:**
- `Rows(RowSet)` - The statement produced a result set.
- `NoRows` - The statement produced no result set at all.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ExecOutcome`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `row::Row`

*Type Alias*: `Vec<vauban_types::Value>`

One row: one [`Value`] per column of the [`OutputSchema`] that describes it.

An alias and not a structure: a row is passed around by slice, and
[`crate::eval_expr`] receives one for each column reference it evaluates.



### `row::RowSet`

*Struct*

A materialised result set: the schema the client is sent, then the rows.

Materialised on purpose (see the crate documentation): `session` turns it into
`columns`/`row`/`done`. Each row has `schema.columns.len()` values, in the same order.

**Fields:**
- `schema: vauban_binder::OutputSchema` - The columns, in the order the client receives them.
- `rows: Vec<Vec<vauban_types::Value>>` - The rows, each of the width of `schema`.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> RowSet`


## Module `statement`

### `statement::execute`

*Function*

Runs one bound statement against `ctx` and returns what it produced.

The result set is **materialised** in the [`ExecOutcome::Rows`] it answers: there is
no `ResultSink` here (see the crate documentation).

## How many rows

`RowSet.rows.len()` is the number of rows the statement produced, and the number
`session` needs: it goes into the `DONE` token (`done(Some(n), more)`) and into
`@@ROWCOUNT`. The executor neither reads nor writes `@@ROWCOUNT` — it has no session
state to write it into — so a caller that forgets to post it leaves the variable stale.
A `SELECT` answers `Rows`, zero rows included: `SELECT 1 WHERE 1 = 0` sends its column
metadata and no row, not "no result set" (`tests/execute_select.rs`).

## Errors

The compile-time checks of [`crate::compile`] first — a client sees those **without**
the column metadata of the statement, which is why `session` runs them itself — then
the runtime errors, each a `SqlError` with the number SQL Server uses (8134 divide by
zero, 8115 overflow, 245 conversion…). Two numbers are not raised yet: 1031 (a `TOP`
percentage outside 0 to 100) and 1014 (a `NULL` `TOP` percentage) come out as the
internal error 50000, so on those two shapes a client tells the engines apart,
`SELECT TOP (150) PERCENT 1;` answering 1031 on SQL Server and 50000 here (the rustdoc
of `plan::execute_limit`). The statement stops at the first error and this function
returns it; whether the **batch** stops there too is `session`'s decision.

```rust
fn execute(stmt: &vauban_binder::BoundStatement, ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<crate::row::ExecOutcome>
```
