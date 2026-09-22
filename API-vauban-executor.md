# vauban-executor

Crate `vauban-executor`: runs a physical statement and hands its rows to a sink.

# Shape of the executor

[`execute`] takes the [`PhysicalStatement`](vauban_planner::PhysicalStatement) the
planner built, runs it against an [`ExecContext`], and hands each row of a query to a
[`RowSink`] as the operator tree produces it: `columns` once, `row` per row, `info`
for the messages the statement queued. The tree is made of [`Operator`]s, one per node
of the physical plan, opened once, pulled row by row and closed once
([`build_operator`], `operator.rs`).

[`RowSink`] is defined here and implemented by `session`, because `session` depends on
this crate and its own sink speaks of `tds::ColumnMeta`, which the synchronous engine
must not depend on. For the same reason the state of the session the executor writes,
variables, `@@ROWCOUNT`, `@@TRANCOUNT`, the open transaction, is an [`ExecSession`]
defined here and lent through the context, and [`ExecContext`] holds neither an
`Engine` nor a `SessionState`: it carries the engine parts side by side, storage,
transaction manager, catalogue and statement snapshot.

[`execute_collect`] runs a statement with a [`CollectSink`] and answers the rows as a
materialised [`RowSet`]: what the tests read, and what `session` streams from until
its own sink implements [`RowSink`].

# Cancellation

Cooperative: the caller raises a [`CancelToken`] the context carries, and the driving
loop reads it before the tree is opened, every 1024 rows and once the tree is
exhausted (`statement.rs`). A cancelled statement answers
[`ExecOutcome::Cancelled`]; no error number is attached to it.

# Reading a table and running DDL

[`TableScan`](vauban_planner::PhysicalPlan::TableScan) reads one table over
`storage.scan`, one row at a time (`ops/scan.rs`), and a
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
| `context.rs`, `row.rs`, this file | the context, the token, the session state, the sinks, the result types |
| `operator.rs` | the `Operator` trait, `build_operator`, the hashing helpers |
| `ops/` | one file per operator (`ops/mod.rs`) |
| `expr.rs` | the evaluation of a bound expression |
| `statement.rs` | the dispatch on a statement and the driving loop of a query |
| `plan.rs` | the row budget of a `TOP` |
| `convert.rs` | `CAST`, `CONVERT` and their `TRY_` twins |
| `pattern.rs` | `LIKE` |
| `errors.rs` | the line a runtime error carries |
| `compile.rs` | the compile-time checks |
| `ddl.rs` | the DDL of databases and tables |
| `ddl_index.rs` | `CREATE INDEX` and `DROP INDEX` |
| `ddl_options.rs`, `ddl_alter.rs` | `ALTER DATABASE ... SET`, `ALTER TABLE` |
| `dml/` | `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE TABLE` (`dml/mod.rs`) |
| `control.rs` | variables and the control of flow |
| `execute.rs` | `EXECUTE`: arguments evaluated, hand-off to the session |
| `txn_exec.rs` | the transaction statements and the frame around each statement |
| `locking.rs` | reading and writing under locks |
| `tests/exec_shape.rs` | the names `session` compiles against |

## Contents

- [`vauban_executor`](#module-vauban_executor)
- [`compile`](#module-compile)
- [`context`](#module-context)
- [`context::CancelToken`](#methods-of-contextcanceltoken)
- [`context::ExecContext`](#methods-of-contextexeccontext)
- [`expr`](#module-expr)
- [`operator`](#module-operator)
- [`ops`](#module-ops)
- [`ops::limit`](#module-opslimit)
- [`ops::nl_join`](#module-opsnl_join)
- [`row`](#module-row)
- [`statement`](#module-statement)
- [`txn_exec`](#module-txn_exec)

## Module `vauban_executor`

**vauban_executor**



### `execute_bound`

*Function*

Evaluates one bound `EXECUTE` and answers what the session runs next.

The entry point until the planner carries `Execute` on [`PhysicalStatement`]: nothing
is handed to `sink`.

## Errors

As [`execute`].

```rust
fn execute_bound(stmt: &vauban_binder::BoundExecute, ctx: & mut ExecContext, _sink: & mut dyn RowSink) -> vauban_errors::SqlResult<ExecOutcome>
```



### Module: ops

The operators, one file each: the [`Operator`](crate::Operator) implementations that
[`build_operator`](crate::build_operator) dispatches to.

| File | Node(s) of [`PhysicalPlan`](vauban_planner::PhysicalPlan) |
|---|---|
| `values.rs` | `OneRow`, `Values` |
| `scan.rs` | `TableScan` |
| `seek.rs` | `IndexSeek` |
| `filter.rs` | `Filter` |
| `project.rs` | `Project` |
| `limit.rs` | `Top` |
| `nl_join.rs` | `NestedLoopJoin` |
| `hash_join.rs` | `HashJoin` |
| `aggregate.rs` | `HashAggregate`, `StreamAggregate` |
| `sort.rs` | `Sort`, `TopN`, `Distinct` |
| `subquery.rs` | `SubqueryEval` |
| `setop.rs` | `Union`, `Except`, `Intersect` |

The `build` function of a file whose operator is not written yet answers the internal
error 50000 ([`not_implemented`]).



### Module: txn_exec

Transactions: `BEGIN`, `COMMIT`, `ROLLBACK` and `SAVE TRANSACTION`, `@@TRANCOUNT`,
`XACT_ABORT`, and the frame around each statement that gives it its atomicity.


## Module `compile`

### `compile::compile`

*Function*

Runs the compile-time checks of one physical statement.

`Ok(())` means the statement reaches execution, which is what makes its column metadata
go out; an `Err` here is an error the client sees **without** a result set.
[`crate::execute`] calls this first, so a caller that only knows `execute` still gets
the checks in the right order; `session` calls it on its own to know where to send the
metadata.

The checks walk the expressions a statement carries, wherever the statement puts
them: the nodes of a query, the source of an `INSERT`, the assignments of an
`UPDATE`, the condition of an `IF`, the value of a `SET`. A statement whose execution
is not written yet still compiles here; it is its execution that answers the internal
error 50000.

Residual folding differences, `DATEPART` over a literal and `NULLIF` under a length
argument among them, are described in the module documentation.

## Errors

127 and 1060 for a `TOP` row count whose value is known before execution, 536 for a
negative length argument of `LEFT`, `RIGHT` or `SUBSTRING`, and the internal error
50000 for the two `TOP PERCENT` numbers this crate does not raise yet (1031 and 1014)
— those two are compilation errors on SQL Server as well, so their **scope** is right
here even while their number is not.

```rust
fn compile(stmt: &vauban_planner::PhysicalStatement, ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<()>
```


## Module `context`

### `context::CancelToken`

*Struct*

A flag shared between the connection task and the statement it runs: raised once,
read between two batches of rows.

Cloning a token gives another handle on the same flag. [`CancelToken::never`] is a
token without a flag: it cannot be raised (`context::tests::a_never_token_stays_down`),
and a context built without a token carries it.

**Methods:**

- `fn new() -> Self` - A token that is not raised yet.
- `fn never() -> Self` - A token that cannot be raised: [`CancelToken::cancel`] does nothing on it and
- `fn from_shared(flag: Arc<AtomicBool>) -> Self` - A token backed by a caller-provided flag, so that [`CancelHandle`] and
- `fn cancel(self: &Self)` - Raises the flag: the running statement stops at its next read of the token.
- `fn is_cancelled(self: &Self) -> bool` - `true` once [`CancelToken::cancel`] was called on this token or on a clone of it.
- `fn lock_wait(self: &Self) -> LockWait` - The wait token passed to a lock the statement takes while it runs.

**Trait Implementations:**

- **Default**
  - `fn default() -> CancelToken`
- **Clone**
  - `fn clone(self: &Self) -> CancelToken`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `context::CollectSink`

*Struct*

A [`RowSink`] that keeps what it is given, for the tests and for
[`execute_collect`](crate::execute_collect).

A row handed over before the columns is refused with the internal error 50000: the
order of the calls is part of what a test reads on this sink
(`context::tests::a_row_before_the_columns_is_refused`).

**Fields:**
- `schema: Option<vauban_binder::OutputSchema>` - The schema announced by [`RowSink::columns`], `None` until then.
- `rows: Vec<crate::row::Row>` - The rows, in the order they were handed over.
- `infos: Vec<vauban_errors::InfoMessage>` - The messages, in the order they were handed over.

**Methods:**

- `fn new() -> Self` - An empty sink.

**Trait Implementations:**

- **Default**
  - `fn default() -> CollectSink`
- **Clone**
  - `fn clone(self: &Self) -> CollectSink`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **RowSink**
  - `fn columns(self: & mut Self, schema: &OutputSchema) -> SqlResult<()>`
  - `fn row(self: & mut Self, row: &[Value]) -> SqlResult<()>`
  - `fn info(self: & mut Self, message: &InfoMessage) -> SqlResult<()>`



### `context::ExecContext`

*Struct*

Everything the executor consults besides the statement it runs.

Borrowed, never owned: one context is built per statement by the caller (`session` in
production, the tests otherwise) and lives as long as the execution
(`tests/exec_shape.rs`). A scalar evaluation needs two things; reading a table or
running DDL adds the engine — storage, transaction manager, catalogue, the snapshot
the statement reads through and the transaction it writes in. The cancellation token
and the session state come on top, through [`ExecContext::with_cancel`] and
[`ExecContext::with_session`].

## Why five engine fields and not one `Engine`

An `engine: &Engine` grouping storage, transaction manager and catalogue would be the
natural shape, but `Engine` is a type of `session`, and `session` depends on
`executor`: naming it here would reverse the dependency of the engine. The three
references are therefore carried side by side, plus the [`Snapshot`] and the
[`TxnHandle`], which are not part of an `Engine`: the snapshot is taken per statement
by the caller ([`TransactionManager::statement_snapshot`]) and the handle is the
transaction that caller opened; this crate opens no transaction itself.

## Two shapes, one structure

[`ExecContext::scalar`] builds the scalar shape: no storage, no transaction manager, no
catalogue, no snapshot, no transaction handle, no session state, and a token that
cannot be raised. It is what a `SELECT` without `FROM` needs.
[`ExecContext::with_engine`] adds what a
[`TableScan`](vauban_planner::PhysicalPlan::TableScan) needs,
[`ExecContext::with_catalog`] and [`ExecContext::with_handle`] what the DDL needs,
[`ExecContext::with_session`] what a statement that writes a variable or
`@@ROWCOUNT` needs; running one of those without its field is the internal error
50000 raised by the five accessors, and not a panic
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
- `cancel: &'a CancelToken` - The token the caller raises to stop the statement, read by the driving loop
- `session: Option<&'a  mut ExecSession>` - The state of the session this statement writes: variables, `@@ROWCOUNT`,

**Methods:**

- `fn scalar(eval: &'a dyn EvalContext, options: SessionOptions) -> Self` - A context for a statement that touches no table: the scalar shape.
- `fn with_engine(self: Self, storage: &'a dyn Storage, txn: &'a TransactionManager, snap: &'a Snapshot) -> Self` - The same context, plus what reading a table takes.
- `fn with_catalog(self: Self, catalog: &'a Catalog) -> Self` - The same context, plus the catalogue the metadata statements read.
- `fn with_handle(self: Self, handle: &'a TxnHandle) -> Self` - The same context, plus the transaction the DDL takes part in.
- `fn with_cancel(self: Self, cancel: &'a CancelToken) -> Self` - The same context, plus the token the caller raises to stop the statement.
- `fn with_session(self: Self, session: &'a  mut ExecSession) -> Self` - The same context, plus the session state the statement writes.
- `fn cancelled(self: &Self) -> bool` - Whether the caller raised the token: the driving loop and the operators that
- `fn push_outer(self: & mut Self, row: Row, bindings: Vec<ColumnBinding>)` - Pushes a row onto the outer-row stack for a correlated join or a
- `fn pop_outer(self: & mut Self) -> Option<Row>` - Pops the row that [`ExecContext::push_outer`] or [`ExecContext::push_query_row`]
- `fn emit_info(self: & mut Self, message: InfoMessage)` - Queues an informational message for the sink. An operator has no sink of its own;
- `fn session(self: & mut Self) -> SqlResult<& mut ExecSession>` - The session state, or the internal error 50000 when the caller built a context



### `context::ExecSession`

*Struct*

The state of a session that the executor reads and writes.

Defined here and not in `session`, which depends on this crate: `session` embeds one
and lends it to each statement through [`ExecContext::with_session`]. The fields are
what the statements of a batch share: the variables, `@@ROWCOUNT`, `@@TRANCOUNT`, the
transaction the session keeps open across statements, `XACT_ABORT` and `@@ERROR`.

Isolation level and lock timeout are the session-wide defaults set by
`SET TRANSACTION ISOLATION LEVEL` and `SET LOCK_TIMEOUT`; the level is applied when
`BEGIN TRANSACTION` opens a new transaction, the timeout when a lock is taken.

**Fields:**
- `variables: std::collections::HashMap<String, vauban_types::Value>` - The declared variables, keyed by name with the `@`.
- `variable_types: std::collections::HashMap<String, vauban_types::TypeInfo>` - The declared type of each variable, keyed by name with the `@`. `DECLARE` writes
- `rowcount: i64` - `@@ROWCOUNT`: what the previous statement produced or changed.
- `trancount: i32` - `@@TRANCOUNT`: how many `BEGIN TRANSACTION` are open.
- `txn: Option<vauban_txn::TxnHandle>` - The transaction the session keeps open across statements, `None` in autocommit.
- `xact_abort: bool` - `SET XACT_ABORT`: whether a run-time error rolls back the whole transaction.
- `last_error: u32` - `@@ERROR`: the number of the last error, `0` after a statement that raised no error.
- `last_identity: Option<vauban_types::Decimal>` - Last identity value generated by an `INSERT` in the current statement, `None` when the
- `identity_updated: bool` - `true` when the current statement was an `INSERT` that ran `insert.rs`, which alone
- `savepoints: std::collections::HashMap<String, vauban_storage::SavepointId>` - Named savepoints created by `SAVE TRANSACTION`, keyed by name as written.
- `stmt_savepoint: Option<vauban_storage::SavepointId>` - The savepoint of the currently running statement, taken by [`begin_statement`] and
- `isolation: vauban_txn::IsolationLevel` - The isolation level of the session, applied when `BEGIN TRANSACTION` opens a new
- `lock_timeout: vauban_txn::LockTimeout` - The lock timeout of the session, applied when a lock is taken.

**Trait Implementations:**

- **Default**
  - `fn default() -> Self`
- **Clone**
  - `fn clone(self: &Self) -> ExecSession`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `context::RowSink`

*Trait*

Where the rows of a statement go, one call per row.

Defined here and implemented by `session`, which turns each call into the matching
token of the wire. The executor calls [`RowSink::columns`] once before the first row of
a result set, then [`RowSink::row`] per row, then [`RowSink::info`] for each message
the statement queued through [`ExecContext::emit_info`] (`statement.rs`).

**Methods:**

- `columns`: The columns of the result set that follows, sent once before its first row.
- `row`: One row, of the width of the schema announced by [`RowSink::columns`].
- `info`: An informational message the statement produced.


## Methods of `context::CancelToken`

### `context::CancelToken::cancel`

*Function*

Raises the flag: the running statement stops at its next read of the token.

```rust
fn cancel(self: &Self)
```



### `context::CancelToken::is_cancelled`

*Function*

`true` once [`CancelToken::cancel`] was called on this token or on a clone of it.

```rust
fn is_cancelled(self: &Self) -> bool
```



### `context::CancelToken::never`

*Function*

A token that cannot be raised: [`CancelToken::cancel`] does nothing on it and
[`CancelToken::is_cancelled`] answers `false` (`context::tests::a_never_token_stays_down`).

```rust
fn never() -> Self
```


## Methods of `context::ExecContext`

### `context::ExecContext::emit_info`

*Function*

Queues an informational message for the sink. An operator has no sink of its own;
the driving loop hands the queue over after the last row, in the order the
messages were queued (`context::tests::infos_are_queued_in_order`).

```rust
fn emit_info(self: & mut Self, message: InfoMessage)
```



### `context::ExecContext::pop_outer`

*Function*

Pops the row that [`ExecContext::push_outer`] or [`ExecContext::push_query_row`]
pushed. The caller must match each push with one pop; the row is returned so that
the caller does not need to clone it to keep it.

```rust
fn pop_outer(self: & mut Self) -> Option<Row>
```



### `context::ExecContext::push_outer`

*Function*

Pushes a row onto the outer-row stack for a correlated join or a
[`SubqueryEval`](vauban_planner::PhysicalPlan::SubqueryEval): the row is what
[`eval_expr`](crate::expr::eval_expr) reads when it is given no row. Position `i`
of `row` holds the value of `bindings[i]`.

The row is not one of an enclosing query: a [`ColumnBinding::depth`] does not
count it. Popped by [`ExecContext::pop_outer`].

```rust
fn push_outer(self: & mut Self, row: Row, bindings: Vec<ColumnBinding>)
```



### `context::ExecContext::scalar`

*Function*

A context for a statement that touches no table: the scalar shape.

The engine fields are `None`; a plan that needs one answers 50000 instead of
reading it (`context::tests::a_scalar_context_has_no_engine`). The token cannot be
raised.

```rust
fn scalar(eval: &'a dyn EvalContext, options: SessionOptions) -> Self
```



### `context::ExecContext::session`

*Function*

The session state, or the internal error 50000 when the caller built a context
without one for a statement that writes a variable, `@@ROWCOUNT` or `@@TRANCOUNT`.

## Errors

`InternalError::Bug` when `session` is `None`, same cause as
[`ExecContext::storage`] (`a_scalar_context_has_no_engine`).

```rust
fn session(self: & mut Self) -> SqlResult<& mut ExecSession>
```



### `context::ExecContext::with_cancel`

*Function*

The same context, plus the token the caller raises to stop the statement.

```rust
fn with_cancel(self: Self, cancel: &'a CancelToken) -> Self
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



### `context::ExecContext::with_session`

*Function*

The same context, plus the session state the statement writes.

```rust
fn with_session(self: Self, session: &'a  mut ExecSession) -> Self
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


## Module `operator`

### `operator::Operator`

*Trait*

One node of a running plan: opened once, pulled row by row, closed once.

`'a` is the lifetime of the context the operator runs in (module documentation).

**Methods:**

- `open`: Prepares the operator: opens its inputs, evaluates what is evaluated once (the
- `next`: The next row, or `None` once the operator is exhausted. Calling it again after a
- `close`: Releases what `open` took. Called once, on an operator that was exhausted,
- `schema`: The columns of the rows this operator produces, known before it is opened.



### `operator::bucket_hash`

*Function*

A coarse hash of a value, invariant under the collation: two values that
[`keys_equal`] finds equal hash the same, and the hash decides the bucket alone.

The hash reads the family of the value and, inside a family, what the comparison of
`types::compare` reads too, coarsened where that comparison ignores something:

| family | what is hashed |
|---|---|
| `NULL` | the family alone |
| `bit` | the boolean |
| integers | the value widened to `i64`, so `I8(3)` and `I64(3)` hash the same |
| `decimal` | the family alone: two decimals of different scales may be equal |
| `money` | the amount |
| floats | the bits of the value widened to `f64`, `-0.0` folded onto `0.0` |
| strings | the number of characters once the trailing spaces are gone: the collation ignores those and the case |
| bytes | the bytes once the trailing `0x00` are gone: the comparison pads with them |
| `uniqueidentifier` | the 16 bytes |
| `date`, `time`, `datetime`, `datetime2` | the fields the comparison orders on |
| `datetimeoffset` | the UTC instant alone, which is what the comparison reads |

A degenerate hash keeps the operators correct and makes them slow: the equality of two
keys is decided by [`keys_equal`], never by the hash
(`operator::tests::equal_keys_hash_the_same`).

```rust
fn bucket_hash(value: &vauban_types::Value) -> u64
```



### `operator::build_operator`

*Function*

Builds the operator tree of `plan`, without opening it.

## Errors

The internal error 50000 for a node whose operator is not written yet: the message
names the node (`tests/operator_basics.rs`, `unserved_variant_is_a_bug`).

```rust
fn build_operator<'a>(plan: &vauban_planner::PhysicalPlan) -> vauban_errors::SqlResult<Box<dyn Operator>>
```



### `operator::keys_equal`

*Function*

Whether two keys of type `ty` are equal, under the collation of `ty` for a string.

The rule is `types::compare`'s: `NULL` is equal to nothing, `NULL` included
(`operator::tests::null_keys_are_never_equal`), trailing spaces and case do not
separate two strings, and two values of different families are an internal error,
because the caller was to convert both sides to `ty` first.

## Errors

The internal error 50000 of `types::compare` for two values of different families.

```rust
fn keys_equal(a: &vauban_types::Value, b: &vauban_types::Value, ty: &vauban_types::TypeInfo) -> vauban_errors::SqlResult<bool>
```


## Module `ops`

### Module: limit

`Top`: `TOP n [PERCENT]` over its input.

The row count is evaluated **once, when the operator opens**, and a budget of zero
rows leaves the input unopened. Both halves are observable, and each statement below
answers something else under the opposite rule (`tests/execute_select.rs`):

| Query | Answer | What it rules out |
|---|---|---|
| `SELECT TOP (-1) 1 / 0;` | 127 | evaluating the select list first would give 8134 |
| `SELECT TOP (-1) 1 WHERE 1 / 0 = 1;` | 127 | evaluating the `WHERE` first would give 8134 |
| `SELECT TOP (0) 1 / 0;` | 0 rows, no error | pulling a row to drop it would give 8134 |
| `SELECT TOP (0) 1 WHERE 1 / 0 = 1;` | 0 rows, no error | same, one operator lower |
| `SELECT TOP (0) PERCENT 1 / 0;` | 0 rows, no error | a percentage of zero short-circuits too |
| `SELECT TOP (1) 1 / 0;` | 8134 | a non-zero budget does read the input |

A row count that is not zero pulls exactly the rows it keeps: `TOP 1` over three rows
asks its input for one row (`tests/operator_basics.rs`, `limit_stops_early`).

## `PERCENT` rounds **up**

`ceil(n × p / 100)`, so a percentage above zero keeps the single row of a `SELECT`
without `FROM`: over one row, rounding up answers **one** row where truncating would
answer no row, and `SELECT TOP (50) PERCENT 1;` answers one. `SELECT TOP (0.0001)
PERCENT 1;` answers one row too. A percentage needs the size of the input, so the
operator reads the whole input when it opens, reading the cancellation token as it
goes, and hands the kept rows out one at a time.

The errors of the row count, 127, 1060 and the two shapes still answered as the
internal error 50000, are listed in `plan.rs`.



### Module: nl_join

`NestedLoopJoin`: runs `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS` and correlated seek.

For each row of the outer input, the inner input is **reopened** and walked
(`CROSS`, `INNER`, `LEFT`), or the inner is **materialised** once at `open`
(`RIGHT`, `FULL`). A materialised inner is bounded by the size of the input — no
spill-to-disk in V1.

## Correlated seek

When the inner sub-tree is an [`IndexSeek`](crate::ops::seek::IndexSeek) whose bounds
reference the outer row, the join pushes the outer row into the context before opening
the inner, so that `eval_expr` resolves the column references against it.

## Inner scan bindings

A cross or semi join without `on` drives its inner input with scan-local bindings
pushed on the context (`SubqueryLocalsSource::JoinInnerScan`), so that an expression
inside the inner tree reads the inner row by scan-local position. Those bindings are
pushed around each `open` and `next` of the inner operator and popped before the join
hands a row upward: the `on`, and the operators above the join, read the concatenated
row by index, which is what tells two aliases of one table apart
(`tests/nl_join.rs`, `self_cross_join_projects_both_aliases`).


## Module `ops::limit`

### `ops::limit::Limit`

*Struct*

`TOP n [PERCENT]` over `input`.

Public so that a test can put an operator of its own under it
(`tests/operator_basics.rs`, `limit_stops_early`).

**Generic Parameters:**
- 'a

**Methods:**

- `fn new(input: Box<dyn Operator>, top: BoundTop) -> Self` - `top` over the rows of `input`, not opened yet.

**Trait Implementations:**

- **Operator**
  - `fn open(self: & mut Self, ctx: & mut ExecContext<'a>) -> SqlResult<()>`
  - `fn next(self: & mut Self, ctx: & mut ExecContext<'a>) -> SqlResult<Option<Row>>`
  - `fn close(self: & mut Self)`
  - `fn schema(self: &Self) -> &OutputSchema`


## Module `ops::nl_join`

### `ops::nl_join::NestedLoopJoin`

*Struct*

Runs a nested-loop join of any supported kind.

**Generic Parameters:**
- 'a

**Fields:**
- `outer: Box<dyn Operator>` - The outer (left) operator.
- `inner_plan: vauban_planner::PhysicalPlan` - The physical plan of the inner (right) side, rebuilt for each outer row in
- `kind: vauban_planner::PhysicalJoinKind` - The join kind.
- `on: Option<vauban_binder::BoundExpr>` - The join predicate, `None` for a cross join.
- `schema: vauban_binder::OutputSchema` - The schema of the output rows (outer columns then inner columns).
- `outer_width: usize` - The number of columns of the outer side.
- `inner_width: usize` - The number of columns of the inner side.
- `phase: Phase<'a>` - Where the join stands between two `next()` calls.
- `inner_rows: Vec<crate::row::Row>` - Materialised inner rows for RIGHT / FULL.
- `matched: Vec<bool>` - Whether each inner row had at least one match.
- `unmatched_outer: Vec<crate::row::Row>` - Unmatched outer rows saved for the FULL leftover phase.
- `rows_since_cancel: u64` - How many outer rows were pulled since the last cancellation check.
- `outer_bindings: Vec<vauban_binder::ColumnBinding>` - Scan bindings of the outer side, passed to [`ExecContext::push_outer`].

**Trait Implementations:**

- **Operator**
  - `fn open(self: & mut Self, ctx: & mut ExecContext<'a>) -> SqlResult<()>`
  - `fn next(self: & mut Self, ctx: & mut ExecContext<'a>) -> SqlResult<Option<Row>>`
  - `fn close(self: & mut Self)`
  - `fn schema(self: &Self) -> &OutputSchema`



### `ops::nl_join::Phase`

*Enum*

Where the join stands between two `next()` calls.

**Generic Parameters:**
- 'a

**Variants:**
- `Done` - Not opened, or exhausted: `next` answers `None`.
- `NeedOuter` - Waiting for the next outer row.
- `Scanning{ inner: Box<dyn Operator>, outer_row: crate::row::Row, had_match: bool }` - Walking the inner rows of the current outer row (`INNER`, `CROSS`, `LEFT`).
- `ScanningMaterialised{ outer_row: crate::row::Row, pos: usize, had_match: bool }` - Walking the materialised inner rows for the current outer row (`RIGHT`, `FULL`).
- `EmitUnmatchedOuter{ pos: usize }` - Emitting unmatched outer rows (used in FULL JOIN).
- `EmitUnmatchedInner{ pos: usize }` - Emitting unmatched inner rows (RIGHT, FULL).


## Module `row`

### `row::EvaluatedExecArg`

*Struct*

One argument of an `EXECUTE`, evaluated and ready for the session.

**Fields:**
- `name: Option<String>` - The parameter name for a named argument; `None` for a positional one.
- `value: Option<(vauban_types::Value, vauban_types::TypeInfo)>` - The value and its type, or `None` for `DEFAULT`.
- `output: bool` - `OUTPUT` was written on this argument.
- `output_variable: Option<String>` - For an `OUTPUT` argument, the caller's variable (`@o` in `@o OUTPUT`).

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &EvaluatedExecArg) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> EvaluatedExecArg`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `row::ExecOutcome`

*Enum*

What one executed statement answers.

A `SELECT` produces `Rows`, with the number of rows the sink received. `NoRows` is
the answer of the statements without a result set (`USE`, DDL). The outcomes of the
control flow (`Return`, `Break`, `Continue`, `Goto`) are declared for the statements that
produce them; `Cancelled` is what a statement answers once the caller raised its
token, and it is not an error: no number is attached to it. `BatchAbort` carries an
error that ends the batch, not the statement alone.

**Variants:**
- `Rows(u64)` - The statement produced a result set of this many rows.
- `NoRows` - The statement produced no result set at all.
- `Return(i32)` - `RETURN`, with its value.
- `Break` - `BREAK`, out of the enclosing `WHILE`.
- `Continue` - `CONTINUE`, to the next iteration of the enclosing `WHILE`.
- `Goto(String)` - `GOTO`, with the label it named: the statement stops, and so does each statement
- `Cancelled` - The caller raised the cancellation token and the statement stopped.
- `BatchAbort(vauban_errors::SqlError)` - An error whose scope is the whole batch.
- `CallProcedure{ name: String, database: Option<String>, args: Vec<EvaluatedExecArg>, return_into: Option<String>, line: u32 }` - A stored procedure call, with its arguments evaluated. The session resolves the
- `RunDynamic{ text: String, line: u32 }` - T-SQL text to run dynamically. The session parses and executes it.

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

What [`execute_collect`](crate::execute_collect) answers: the rows a statement handed
to its sink, kept in a `Vec` for the callers that read them after the fact, `session`
and the tests. Each row has `schema.columns.len()` values, in the same order.

**Fields:**
- `schema: vauban_binder::OutputSchema` - The columns, in the order the client receives them.
- `rows: Vec<Vec<vauban_types::Value>>` - The rows, each of the width of `schema`.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> RowSet`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `statement`

### `statement::execute`

*Function*

Runs one physical statement against `ctx`, handing its rows to `sink`, and returns
what it produced.

## How many rows

[`ExecOutcome::Rows`] carries the number of rows the sink received, which is the
number `session` needs: it goes into the `DONE` token (`done(Some(n), more)`) and into
`@@ROWCOUNT` (`tests/operator_basics.rs`, `row_count_is_what_the_sink_saw`). A
`SELECT` answers `Rows`, zero rows included: `SELECT 1 WHERE 1 = 0` sends its column
metadata and no row, not "no result set" (`tests/execute_select.rs`).

## Errors

The compile-time checks of [`crate::compile`] first — a client sees those **without**
the column metadata of the statement, which is why `session` runs them itself — then
the runtime errors, each a `SqlError` with the number SQL Server uses (8134 divide by
zero, 8115 overflow, 245 conversion…). Two numbers are not raised yet: 1031 (a `TOP`
percentage outside 0 to 100) and 1014 (a `NULL` `TOP` percentage) come out as the
internal error 50000, so on those two shapes a client tells the engines apart,
`SELECT TOP (150) PERCENT 1;` answering 1031 on SQL Server and 50000 here (`plan.rs`).
The statement stops at the first error and this function returns it; whether the
**batch** stops there too is `session`'s decision. A statement whose execution is not
written yet answers the internal error 50000 with a message that names it.

```rust
fn execute<'a>(stmt: &vauban_planner::PhysicalStatement, ctx: & mut crate::context::ExecContext<'a>, sink: & mut dyn RowSink) -> vauban_errors::SqlResult<crate::row::ExecOutcome>
```



### `statement::execute_collect`

*Function*

Runs `stmt` with a [`CollectSink`] and answers the outcome with what the sink saw.

The `RowSet` carries the schema the sink was announced, or an empty one for a
statement that announced no columns; its rows are the rows the sink received, in
order.

## Errors

As [`execute`].

```rust
fn execute_collect(stmt: &vauban_planner::PhysicalStatement, ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<(crate::row::ExecOutcome, crate::row::RowSet)>
```


## Module `txn_exec`

### `txn_exec::begin_statement`

*Function*

What the executor does before a statement runs: take a savepoint for the atomicity of
the statement when a transaction is open.

## Errors

`InternalError::Bug` when the TransactionManager is missing from the context while a
transaction is open.

```rust
fn begin_statement(ctx: & mut crate::context::ExecContext) -> vauban_errors::SqlResult<()>
```



### `txn_exec::end_statement`

*Function*

What the executor does after a statement ran, on success as on error: rolls the
statement back to its savepoint on error (unless `XACT_ABORT ON`), or discards the
savepoint on success.

On `XACT_ABORT ON` the whole transaction is rolled back.

## Errors

`InternalError::Bug` when the TransactionManager is missing from the context while a
transaction is open, or when a rollback to the statement savepoint fails.

```rust
fn end_statement(ctx: & mut crate::context::ExecContext, result: &vauban_errors::SqlResult<crate::row::ExecOutcome>) -> vauban_errors::SqlResult<()>
```
