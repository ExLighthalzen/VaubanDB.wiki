# vauban-binder

Crate `vauban-binder`: gives a meaning to the AST the `parser` produced.

The binder resolves names, infers and checks the type of every expression, and produces
a **bound logical plan** the `planner` can optimise without ever looking at the SQL text
again. It computes nothing: constant folding, even of `1 + 1`, is not its job.

# Catalogue access

[`BindContext::catalog`] is an `Option<&dyn CatalogView>`: a supplied view resolves
tables, views and table-valued functions, and
[`CatalogSnapshot`](vauban_catalog::CatalogSnapshot) implements [`CatalogView`]
(`catalog_view.rs`). [`BoundStatement`] is deliberately **not** `#[non_exhaustive]`:
adding a variant must break the compilation of the consumers of the workspace rather
than pass unnoticed.

# No boolean type

T-SQL has no boolean type: a predicate is not a scalar expression. The bound plan says
so by the **variant**, not by the type — [`BoundExpr::is_predicate`] tells the two
apart, and the `ty` of a predicate is `bit`. Implicit conversions are **inserted
explicitly** into the plan as [`BoundExprKind::Convert`] nodes: after binding, the
executor decides no conversion of its own.

# File plan

| File(s) | Contents |
|---|---|
| `context.rs`, `bound/mod.rs`, `errors.rs`, this file | context, bound tree, error helpers |
| `catalog_view.rs` | the catalogue snapshot as a [`CatalogView`] |
| `names.rs`, `star.rs` | name resolution and `*` expansion |
| `view.rs`, `ddl.rs`, `ddl_index.rs`, `alter.rs` | views and DDL |
| `statement.rs` | dispatch by statement kind |
| `datatype.rs`, `literal.rs` | type names and literals |
| `expr.rs`, `call.rs` | scalar expressions and function calls |
| `query.rs`, `join.rs`, `aggregate.rs`, `sort.rs`, `subquery.rs`, `setop.rs` | queries |
| `variables.rs`, `control.rs` | variables and control flow |
| `insert.rs`, `update_delete.rs`, `txn_stmt.rs`, `hints.rs` | DML, transactions, hints |
| `depth.rs`, `tests/nesting_depth.rs` | the depth guard |

A statement form the binder does not handle yet answers an internal error that names
the statement.

# Depth

The binder walks the tree the parser built **recursively**, and a flat text can build a
deep tree: `1 + 1 + 1 + …` is one loop of the parser and a comb of one node per term.
`depth.rs` bounds **that descent, and only that one** (`tests/nesting_depth.rs`): past
the bound the binder answers 8631 instead of recursing, so the tree it is handed does not
overflow the stack while it is bound.

Two other stages walk the tree on the thread and spend nothing of this counter: the
parse of a chain of *prefix* operators, which the parser's own depth guard bounds
(`SELECT 1 WHERE NOT NOT … 1 = 1` answers 191 from the parser), and the destructor of
the AST, which the parser made iterative. What is bounded here is the descent of
`bind_expr`, up to the `MAX_BIND_DEPTH` of `depth.rs` (830 nodes), and nothing else.

## Contents

- [`bound`](#module-bound)
- [`bound::BoundExpr`](#methods-of-boundboundexpr)
- [`bound::LogicalPlan`](#methods-of-boundlogicalplan)
- [`bound::SubqueryId`](#methods-of-boundsubqueryid)
- [`context`](#module-context)
- [`context::BindContext`](#methods-of-contextbindcontext)
- [`context::SessionOptions`](#methods-of-contextsessionoptions)
- [`datatype`](#module-datatype)
- [`execute`](#module-execute)
- [`statement`](#module-statement)
- [`stored_text`](#module-stored_text)
- [`variables`](#module-variables)
- [`variables::BatchVariables`](#methods-of-variablesbatchvariables)

## Module `bound`

### `bound::AggregateCall`

*Struct*

One aggregate computed by a [`LogicalPlan::Aggregate`]..

**Fields:**
- `def: &'static vauban_sysfn::FunctionDef` - The definition the `sysfn` registry handed out, whose
- `arg: Option<BoundExpr>` - The argument, already converted to the type the aggregate takes. `None` is a call
- `distinct: bool` - True for `COUNT(DISTINCT c)` and its siblings.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> AggregateCall`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::BoundCaseArm`

*Struct*

One `WHEN … THEN …` arm of a bound `CASE`.

**Fields:**
- `when: BoundExpr` - The `WHEN` part: a predicate for a searched `CASE`, a value for a simple one.
- `then: BoundExpr` - The `THEN` part, already converted to the result type of the `CASE`.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundCaseArm`



### `bound::BoundDeclaration`

*Struct*

One `@x <type> [= e]` of a `DECLARE`, bound.

**Fields:**
- `name: String` - The name, `@` included, as written.
- `ty: vauban_types::TypeInfo` - The declared type, nullability and collation included.
- `value: Option<BoundExpr>` - The initial value, already converted to `ty`; `None` for a `DECLARE` written without

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundDeclaration`



### `bound::BoundExpr`

*Struct*

A bound expression: what it is, what type it has, and where it was written.

**Fields:**
- `kind: BoundExprKind` - The shape of the expression.
- `ty: vauban_types::TypeInfo` - The inferred type. `bit` for the predicate variants: T-SQL has no boolean type, so
- `line: u32` - 1-based line of the AST node this comes from, taken from its `parser::Span`.

**Methods:**

- `fn is_predicate(self: &Self) -> bool` - `true` for the variants that only make sense in a boolean context: `Compare`,

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundExpr`



### `bound::BoundExprKind`

*Enum*

The shape of a bound expression.

Three families of operators, where the AST has one: [`BoundExprKind::Arith`] carries a
[`vauban_types::BinaryOp`] (the executor calls `types::eval_binary` with it),
[`BoundExprKind::Compare`] a [`CompareOp`] and [`BoundExprKind::Logical`] a
[`LogicalOp`]. `BETWEEN` is desugared into `Logical`/`Compare`, and an implicit
conversion is materialised as a [`BoundExprKind::Convert`] node.

**Variants:**
- `Literal(vauban_types::Value)` - A literal value.
- `ColumnRef(ColumnBinding)` - A column of the input row of the node that holds the expression.
- `Variable{ name: String }` - A local variable `@x`. `@@x` is a function, not a variable.
- `Arith{ op: vauban_types::BinaryOp, left: Box<BoundExpr>, right: Box<BoundExpr> }` - An arithmetic, bitwise or concatenation operation.
- `Negate(Box<BoundExpr>)` - `- expr`.
- `BitNot(Box<BoundExpr>)` - `~ expr`.
- `Compare{ op: CompareOp, left: Box<BoundExpr>, right: Box<BoundExpr> }` - A comparison. Predicate.
- `Logical{ op: LogicalOp, left: Box<BoundExpr>, right: Box<BoundExpr> }` - `AND` or `OR`. Predicate.
- `Not(Box<BoundExpr>)` - `NOT p`. Predicate.
- `IsNull{ expr: Box<BoundExpr>, negated: bool }` - `e IS [NOT] NULL`. Predicate.
- `In{ expr: Box<BoundExpr>, list: Vec<BoundExpr>, negated: bool }` - `e [NOT] IN (v1, v2, …)`. Predicate.
- `Like{ expr: Box<BoundExpr>, pattern: Box<BoundExpr>, escape: Option<Box<BoundExpr>>, negated: bool }` - `e [NOT] LIKE p [ESCAPE c]`. Predicate.
- `Case{ operand: Option<Box<BoundExpr>>, arms: Vec<BoundCaseArm>, else_: Option<Box<BoundExpr>> }` - A `CASE`, simple when `operand` is set, searched otherwise.
- `Convert{ expr: Box<BoundExpr>, style: Option<i32>, try_: bool }` - A conversion, written by the user (`CAST`, `CONVERT`, `TRY_*`) or **inserted by the
- `Function{ def: &'static vauban_sysfn::FunctionDef, args: Vec<BoundExpr> }` - A call of a built-in function.
- `Collate{ expr: Box<BoundExpr> }` - `e COLLATE Latin1_General_CI_AS`: the collation is in the `ty` of the node, so the
- `Exists(BoundSubquery)` - `[NOT] EXISTS (SELECT …)`. Predicate..
- `ScalarSubquery(BoundSubquery)` - A scalar subquery, `(SELECT …)` in the place of a value..
- `InSubquery{ expr: Box<BoundExpr>, plan: BoundSubquery, negated: bool }` - `e [NOT] IN (SELECT …)`. Predicate..

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundExprKind`



### `bound::BoundObjectExpression`

*Struct*

One object expression of [`TargetExpressions`], bound.

**Fields:**
- `column: Option<ColumnBinding>` - The column a `DEFAULT` or a computed column fills; `None` for a `CHECK`.
- `constraint: Option<String>` - The name of the constraint, which message 547 prints for a `CHECK`; `None` for a
- `expr: BoundExpr` - The expression, a predicate for a `CHECK`.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> BoundObjectExpression`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::BoundProjection`

*Struct*

One column of a `Project`: the expression and the name it is returned under.

The name is the one the client sees in the `COLMETADATA` of the result set; it is empty
for a column SQL Server leaves unnamed (`SELECT 1`).

**Fields:**
- `expr: BoundExpr` - The expression to evaluate for each row.
- `name: String` - The output column name, possibly empty.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> BoundProjection`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::BoundStatement`

*Enum*

A statement, bound.

This enum is deliberately **not** `#[non_exhaustive]`: a new variant must break the
compilation of the consumers of the workspace.

**Variants:**
- `Query(Box<LogicalPlan>)` - A `SELECT` and its bound plan.
- `Ddl(DdlStatement)` - A DDL statement, checked against the catalogue.
- `Use{ database: String }` - `USE <database>`: the rest of the batch binds against another database.
- `Insert(InsertPlan)` - `INSERT`..
- `SelectInto(SelectIntoPlan)` - `SELECT … INTO`: a table definition deduced from the source plan and the rows that
- `Update(UpdatePlan)` - `UPDATE`..
- `Delete(DeletePlan)` - `DELETE`..
- `SetVariable{ name: String, value: BoundExpr }` - `SET @x = e`, the assignment of one variable..
- `SelectAssign{ input: Box<LogicalPlan>, assignments: Vec<(String, BoundExpr)> }` - `SELECT @x = a, @y = b FROM t …`, the assignment of variables from the rows of a
- `Declare(Vec<BoundDeclaration>)` - `DECLARE @a int, @b varchar(10) = 'x'`, in the order the declarations were written.
- `If{ condition: BoundExpr, then_: Box<BoundStatement>, else_: Option<Box<BoundStatement>> }` - `IF p stmt [ELSE stmt]`..
- `While{ condition: BoundExpr, body: Box<BoundStatement> }` - `WHILE p stmt`..
- `Block(Vec<BoundStatement>)` - `BEGIN … END`, the statements in the order they were written..
- `Break` - `BREAK`..
- `Continue` - `CONTINUE`..
- `Return(Option<BoundExpr>)` - `RETURN [e]`, the expression being `None` for a bare `RETURN`..
- `Goto{ label: String }` - `GOTO label`: the transfer of control to the label of that name..
- `Label{ name: String }` - `label:`, the target of a `GOTO`. Runs nothing..
- `Print(BoundExpr)` - `PRINT e`..
- `Execute(crate::execute::BoundExecute)` - `EXECUTE`: a procedure call or a text, with its arguments.
- `Transaction(TxnStatement)` - `BEGIN`, `COMMIT`, `ROLLBACK` and `SAVE TRANSACTION`..
- `SetOption(Box<vauban_parser::SetOptionStatement>)` - `SET <option>`, `SET NOCOUNT ON` for instance, as the parser built it.
- `Deferred(Box<DeferredStatement>)` - A statement of a branch or of a loop body that names a table the catalogue does not

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundStatement`



### `bound::BoundSubquery`

*Struct*

The plan of a subquery, with the identity the planner and the executor find it by.

**Fields:**
- `id: SubqueryId` - The identity of this subquery; a clone of the node keeps it.
- `plan: Box<LogicalPlan>` - The bound plan of the inner query.

**Methods:**

- `fn new(plan: LogicalPlan) -> Self` - Wraps `plan` under a [`SubqueryId::fresh`] identity.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> BoundSubquery`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::BoundTop`

*Struct*

A bound `TOP` clause.

**Fields:**
- `expr: BoundExpr` - The number of rows, or the percentage when `percent`.
- `percent: bool` - True for `TOP (n) PERCENT`.
- `with_ties: bool` - True for `WITH TIES`.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundTop`



### `bound::ColumnBinding`

*Struct*

One column of a source, named once at bind time and read by position afterwards.

The same type serves a [`LogicalPlan::Scan`], where it lists what the node reads, and a
[`BoundExprKind::ColumnRef`], where it says which value of the input row the expression
takes. `name` and `ty` are copied out of the catalogue while the statement is bound: the
executor evaluates a `ColumnRef` by `index` alone and consults nothing, and the tests
have the name and the type to print without a catalogue.

**Fields:**
- `column: vauban_catalog::ColumnId` - Identifier of the column within its table (`sys.columns.column_id`), which survives
- `index: usize` - 0-based `ordinal` of the value in the row `storage` produces, which the executor
- `name: String` - Name of the column, for the `COLMETADATA` of a `SELECT *` and for the messages of
- `ty: vauban_types::TypeInfo` - Type of the column, nullability and collation included.
- `depth: u8` - How many queries up the column lives: 0 for a column of the query that reads it,

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnBinding`



### `bound::CompareOp`

*Enum*

A comparison operator, **normalised**.

The AST keeps the form the user wrote, the bound plan keeps the meaning: `!<` becomes
[`CompareOp::Ge`] and `!>` becomes [`CompareOp::Le`], `!=` and `<>` are the same
[`CompareOp::Ne`]. The executor therefore never sees a spelling, only an operator.

**Variants:**
- `Eq` - `=`
- `Ne` - `<>`, `!=`
- `Lt` - `<`
- `Le` - `<=`, `!>`
- `Gt` - `>`
- `Ge` - `>=`, `!<`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &CompareOp) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> CompareOp`



### `bound::DdlStatement`

*Enum*

A DDL statement, bound.

The payloads are the **minimum** each variant needs to reach the catalogue. A `DROP`
carries the names it was written with, not the resolved
[`ObjectId`](vauban_catalog::ObjectId): which of them exist, and what `IF EXISTS` does
with the others, is decided where the statement runs.

**Variants:**
- `CreateDatabase{ name: String, collation: Option<vauban_types::Collation> }` - `CREATE DATABASE d [COLLATE c]`..
- `DropDatabase{ names: Vec<String>, if_exists: bool }` - `DROP DATABASE [IF EXISTS] d1, d2`..
- `CreateTable{ def: vauban_catalog::TableDef }` - `CREATE TABLE t (…)`..
- `DropTable{ names: Vec<vauban_catalog::QualifiedName>, if_exists: bool }` - `DROP TABLE [IF EXISTS] t1, t2`..
- `CreateIndex{ def: vauban_catalog::IndexDef }` - `CREATE INDEX ix ON t (c)`, and the index behind a `PRIMARY KEY` or a `UNIQUE`
- `DropIndex{ name: String, table: vauban_catalog::QualifiedName, if_exists: bool }` - `DROP INDEX [IF EXISTS] ix ON t`..
- `AlterDatabase{ name: String, options: Vec<(String, Option<String>)> }` - `ALTER DATABASE d SET <option>`..
- `AlterTable{ table: vauban_catalog::QualifiedName, action: vauban_catalog::AlterTable }` - `ALTER TABLE t <action>`..
- `TruncateTable{ name: vauban_catalog::QualifiedName }` - `TRUNCATE TABLE t`..

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DdlStatement`



### `bound::DeferredStatement`

*Struct*

A statement kept as it was parsed, with what binding it takes besides the catalogue.

The fields are the parts of a [`BindContext`](crate::BindContext) that the text alone
cannot give back: whoever binds it later supplies the catalogue of that moment and the
variables in scope, and reads the rest here.

**Fields:**
- `text: std::sync::Arc<str>` - Text the spans of `statement` index into, so an error carries the line and the
- `statement: Box<vauban_parser::Statement>` - The statement, as the parser built it.
- `database: String` - Current database when the enclosing statement was bound.
- `default_schema: String` - Default schema when the enclosing statement was bound.
- `line: u32` - Line the first binding attempt reported, put on a later error whose own line is 0.

**Methods:**

- `fn bind(self: &Self, ctx: &BindContext) -> SqlResult<BoundStatement>` - Binds the statement against `ctx`, as [`bind`] does, with one difference: a

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DeferredStatement`



### `bound::DeletePlan`

*Struct*

A `DELETE`, bound.

**Fields:**
- `table: vauban_catalog::TableId` - The table rows are deleted from.
- `input: Box<LogicalPlan>` - The rows to delete, built like [`UpdatePlan::input`].

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> DeletePlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::InsertPlan`

*Struct*

An `INSERT`, bound.

The three spellings — `VALUES`, `INSERT … SELECT` and `DEFAULT VALUES` — differ by
`source` alone: a [`LogicalPlan::Values`] for the first, the bound query for the
second, a `Values` of one empty row for the third.

**Fields:**
- `table: vauban_catalog::TableId` - The table written into, as the catalogue holds it in
- `columns: Vec<ColumnBinding>` - The target columns, in the order the rows of `source` fill them: the written column
- `source: Box<LogicalPlan>` - The rows to insert, one column of the schema per entry of `columns`.
- `target: TargetExpressions` - The `DEFAULT` of each column of the table that `columns` leaves out, the computed

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> InsertPlan`



### `bound::JoinKind`

*Enum*

How a [`LogicalPlan::Join`] pairs the rows of its two inputs.

The binder's own enum, deliberately distinct from
[`vauban_parser::JoinKind`](vauban_parser::JoinKind): the parser keeps what was written,
the bound plan keeps what is computed, and the binder is free to turn a written `RIGHT`
into another shape without the plan saying `Right`.

**Variants:**
- `Inner` - Keeps the paired rows alone.
- `Left` - Keeps the unpaired rows of the left input too, padded with `NULL` on the right side.
- `Right` - Keeps the unpaired rows of the right input too, padded with `NULL` on the left side.
- `Full` - Keeps the unpaired rows of both inputs too, padded with `NULL` on the other side.
- `Cross` - Pairs each row of the left input with each row of the right: `CROSS JOIN`, and the

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> JoinKind`
- **PartialEq**
  - `fn eq(self: &Self, other: &JoinKind) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `bound::LockHints`

*Struct*

The locking hints written on a table reference, one flag per word.

[`LockHints::default`] is the value of a reference written without a hint. `hints.rs`
reads the words into this struct and raises 1047 and 1065.

**Fields:**
- `nolock: bool` - `NOLOCK` and `READUNCOMMITTED`, which read uncommitted rows.
- `readcommitted: bool` - `READCOMMITTED` and `READCOMMITTEDLOCK`.
- `repeatableread: bool` - `REPEATABLEREAD`.
- `serializable: bool` - `SERIALIZABLE` and `HOLDLOCK`, which are the same hint under two words.
- `snapshot: bool` - `SNAPSHOT`.
- `updlock: bool` - `UPDLOCK`, an update lock taken while reading.
- `xlock: bool` - `XLOCK`, an exclusive lock taken while reading.
- `rowlock: bool` - `ROWLOCK`, which asks for row granularity.
- `paglock: bool` - `PAGLOCK`, which asks for page granularity.
- `tablock: bool` - `TABLOCK`, a shared lock on the whole table.
- `tablockx: bool` - `TABLOCKX`, an exclusive lock on the whole table.
- `readpast: bool` - `READPAST`, which skips the locked rows instead of waiting.
- `nowait: bool` - `NOWAIT`, which raises instead of waiting.

**Methods:**

- `fn locks_the_table(self: &Self) -> bool` - Whether the hints ask for a lock on the whole table: `TABLOCK` or `TABLOCKX`.
- `fn locks_exclusively(self: &Self) -> bool` - Whether the hints ask for an exclusive lock: `XLOCK` or `TABLOCKX`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> LockHints`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockHints) -> bool`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Clone**
  - `fn clone(self: &Self) -> LockHints`



### `bound::LogicalOp`

*Enum*

A logical connective. `NOT` is [`BoundExprKind::Not`], not an operator here.

**Variants:**
- `And` - `AND`
- `Or` - `OR`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &LogicalOp) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LogicalOp`



### `bound::LogicalPlan`

*Enum*

A node of the bound logical plan: what to compute, never how.

Choosing an algorithm, an index or a join order belongs to the `planner`; evaluating
belongs to the `executor`.

**Variants:**
- `OneRow` - One row, zero column: the implicit source of a `SELECT` without `FROM`.
- `Scan{ table: vauban_catalog::TableId, columns: Vec<ColumnBinding>, alias: String, schema: OutputSchema, hints: LockHints }` - Reads the rows of one table (`FROM t`).
- `Values{ rows: Vec<Vec<BoundExpr>>, schema: OutputSchema }` - Constant rows (`INSERT … VALUES`).
- `Filter{ input: Box<LogicalPlan>, predicate: BoundExpr }` - Keeps the rows of `input` for which `predicate` is true (`WHERE`, `HAVING`).
- `Project{ input: Box<LogicalPlan>, exprs: Vec<BoundProjection>, schema: OutputSchema }` - Computes a new row from each row of `input` (the select list).
- `Limit{ input: Box<LogicalPlan>, top: BoundTop }` - `TOP n [PERCENT] [WITH TIES]` over `input`.
- `Join{ left: Box<LogicalPlan>, right: Box<LogicalPlan>, kind: JoinKind, on: Option<BoundExpr>, schema: OutputSchema }` - Pairs the rows of two inputs: `FROM a JOIN b ON …`, and `FROM a, b`, which is the
- `Aggregate{ input: Box<LogicalPlan>, group_by: Vec<BoundExpr>, aggregates: Vec<AggregateCall>, schema: OutputSchema }` - Groups the rows of `input` and computes one row per group: `GROUP BY`, and a select
- `Sort{ input: Box<LogicalPlan>, keys: Vec<SortKey> }` - Orders the rows of `input` (`ORDER BY`)..
- `Distinct(Box<LogicalPlan>)` - Removes the duplicate rows of its input (`SELECT DISTINCT`); its schema is that of
- `SetOp{ op: SetOpKind, all: bool, left: Box<LogicalPlan>, right: Box<LogicalPlan>, schema: OutputSchema }` - `UNION [ALL]`, `EXCEPT` and `INTERSECT`..
- `Subquery{ input: Box<LogicalPlan>, alias: String, schema: OutputSchema }` - A derived table, `FROM (SELECT …) AS d`..

**Methods:**

- `fn schema(self: &Self) -> &OutputSchema` - The columns this node produces.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> LogicalPlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::OutputColumn`

*Struct*

One column of an [`OutputSchema`].

**Fields:**
- `name: String` - The name sent to the client, possibly empty.
- `ty: vauban_types::TypeInfo` - The type sent to the client, nullability and collation included.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> OutputColumn`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::OutputSchema`

*Struct*

The columns a plan node produces, in order.

**Fields:**
- `columns: Vec<OutputColumn>` - The columns, in the order the client receives them.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> OutputSchema`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::SelectIntoPlan`

*Struct*

A `SELECT … INTO`, bound.

**Fields:**
- `def: vauban_catalog::TableDef` - The table to create, with one column per output column of `source`.
- `source: Box<LogicalPlan>` - The query whose rows populate the new table.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SelectIntoPlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::SetOpKind`

*Enum*

Which set operator a [`LogicalPlan::SetOp`] applies..

**Variants:**
- `Union` - `UNION`
- `Except` - `EXCEPT`
- `Intersect` - `INTERSECT`

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SetOpKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SetOpKind`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `bound::SortKey`

*Struct*

One key of a [`LogicalPlan::Sort`]..

**Fields:**
- `expr: BoundExpr` - The expression to order by, already resolved. Over a `Project` or a `Distinct`, the
- `desc: bool` - True for `DESC`. `ASC` is the default and is not kept.
- `collation: Option<vauban_types::Collation>` - The collation of a `ORDER BY c COLLATE …`, `None` when the clause was not written,

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SortKey`



### `bound::SubqueryId`

*Struct*

The identity of one subquery: told apart from the other subqueries the process binds,
and kept by a clone of the expression that holds it.

The planner keys the plan it builds for a subquery by this identity, and the executor
finds that plan by the identity the evaluated node carries. A subquery left unevaluated
by a short-circuit (a `CASE` branch not taken, the second argument of an `ISNULL` whose
first is not `NULL`) therefore shifts nothing for the subqueries evaluated after it.

**Tuple Struct**: `()`

**Methods:**

- `fn fresh() -> Self` - A fresh identity, distinct from the ones handed out before it in this process.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SubqueryId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SubqueryId`



### `bound::TargetExpressions`

*Struct*

The object expressions of the table a DML statement writes, each parsed from the text
the catalogue stores and bound once for the statement.

Each expression reads the row of the **table**: a [`BoundExprKind::ColumnRef`] in it
carries the `ordinal` of the column in the row `storage` hands out, as the columns of a
`Scan` of the table do (`tests/catalog_view.rs`,
`an_insert_carries_the_bound_object_expressions_of_its_table`). A `DEFAULT` and a computed column keep the type they are written with; the conversion
towards the column is the one an explicit value goes through.

**Fields:**
- `defaults: Vec<BoundObjectExpression>` - One entry per column that takes its `DEFAULT`, in the order of the columns.
- `computed: Vec<BoundObjectExpression>` - One entry per computed column, in the order of the columns.
- `checks: Vec<BoundObjectExpression>` - One entry per `CHECK` constraint, each a predicate, in the order the table declares

**Trait Implementations:**

- **Default**
  - `fn default() -> TargetExpressions`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TargetExpressions`



### `bound::TxnStatement`

*Enum*

A transaction statement, bound.

The name of a transaction is kept as written and unquoted; SQL Server takes it on
`BEGIN`, `COMMIT` and `ROLLBACK`, and requires it on `SAVE TRANSACTION`.

**Variants:**
- `Begin{ name: Option<String>, mark: Option<String> }` - `BEGIN TRAN[SACTION] [name [WITH MARK ['text']]]`.
- `Commit{ name: Option<String> }` - `COMMIT [TRAN[SACTION] [name]]` and `COMMIT WORK`.
- `Rollback{ name: Option<String> }` - `ROLLBACK [TRAN[SACTION] [name]]` and `ROLLBACK WORK`.
- `Save{ name: String }` - `SAVE TRAN[SACTION] name`, which names a savepoint.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TxnStatement`



### `bound::UpdatePlan`

*Struct*

An `UPDATE`, bound.

**Fields:**
- `table: vauban_catalog::TableId` - The table written into.
- `input: Box<LogicalPlan>` - The rows to update: the `Scan` of the table, under the `Filter` of the `WHERE` and,
- `assignments: Vec<(ColumnBinding, BoundExpr)>` - One `SET c = e` per entry, in the order they were written: the column assigned and
- `target: TargetExpressions` - The computed columns and the `CHECK` constraints of the table, bound against its

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> UpdatePlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `bound::BoundExpr`

### `bound::BoundExpr::is_predicate`

*Function*

`true` for the variants that only make sense in a boolean context: `Compare`,
`Logical`, `Not`, `IsNull`, `In`, `Like`, and the two relational predicates
`Exists` and `InSubquery`.

[`BoundExprKind::ScalarSubquery`] is **not** one of them: `(SELECT 1)` is a value,
and `WHERE (SELECT 1)` answers 4145 as `WHERE 1` does.

T-SQL has no boolean type, so a predicate is recognised by its variant and not by
its type. `expr.rs` uses this to raise error 4145 where a condition was expected;
the other direction — a predicate used as a value, `SELECT (1 = 1)` — does not reach
the binder, the parser rejects it as a syntax error, like SQL Server.

```rust
fn is_predicate(self: &Self) -> bool
```


## Methods of `bound::LogicalPlan`

### `bound::LogicalPlan::schema`

*Function*

The columns this node produces.

An operator that does not change the shape of its input (`Filter`, `Limit`,
`Sort`, `Distinct`) delegates to that input; `OneRow` has no column at all. The
order the operators that do build a schema put their columns in is written on each
of them, and pinned by `tests/bound_shape_relational.rs`.

```rust
fn schema(self: &Self) -> &OutputSchema
```


## Methods of `bound::SubqueryId`

### `bound::SubqueryId::fresh`

*Function*

A fresh identity, distinct from the ones handed out before it in this process.

```rust
fn fresh() -> Self
```


## Module `context`

### `context::BindContext`

*Struct*

Everything the binder consults besides the statement it binds.

Borrowed, not owned: one context is built per batch by the caller (`session` in
production, [`BindContext::scalar`] in the tests) and lives as long as the binding.

**Generic Parameters:**
- 'a

**Fields:**
- `text: &'a str` - Text of the batch, to slice the `near '…'` of messages 102 and 4145 out of a
- `catalog: Option<&'a dyn CatalogView>` - Optional catalogue; `None` binds scalar expressions without a `FROM`.
- `database: &'a str` - Current database (`DB_NAME()`), for three- and four-part names.
- `default_schema: &'a str` - Default schema of the user, `dbo`.
- `variables: &'a dyn VariableScope` - Batch variables in scope; `&NoVariables` when there are none.
- `options: SessionOptions` - `SET` options that change typing and evaluation.

**Methods:**

- `fn scalar(text: &'a str, options: SessionOptions) -> Self` - A minimal context: no catalogue, no variable, default database and schema.



### `context::CatalogView`

*Trait*

The view of the catalogue the binder needs.

Two methods have a default body: [`CatalogView::object_expressions`], which answers as a
table without object expressions, and [`CatalogView::is_internal_table`], which answers
`false`; each other method is answered by the implementation itself, so a question the
production implementation leaves out does not compile instead of answering as an empty
catalogue would. `catalog_view.rs` implements the trait for a
[`CatalogSnapshot`](vauban_catalog::CatalogSnapshot), which is what `session` hands over
in production, and `tests/catalog_view.rs` asks each method of it over a catalogue built
by [`Catalog::bootstrap`](vauban_catalog::Catalog::bootstrap).

What the catalogue checks itself when a statement runs is not asked here: the objects
that still depend on a column an `ALTER TABLE … DROP COLUMN` removes (5074), and the
name an `ADD CONSTRAINT` takes (2714 state 5), are refused by
[`Catalog::alter_table`](vauban_catalog::Catalog::alter_table); the index a constraint
is used for (3723) by [`Catalog::drop_index`](vauban_catalog::Catalog::drop_index); the
table a `FOREIGN KEY` of another table references (4712) by the execution of
`TRUNCATE TABLE`.

**Methods:**

- `resolve_table`: Resolves a one- to four-part table or view name against the current database and the
- `view_definition`: The T-SQL text of the view of identifier `object`, `None` when `object` is not a
- `identity_column`: The `IDENTITY` column of the table of identifier `object`, `None` for a table
- `computed_columns`: The computed columns of the table of identifier `object`, empty when it declares
- `constraint_names_on_table`: Names of the constraints on `table` (`alter.rs`, 3728 on `DROP CONSTRAINT`).
- `primary_key_columns`: Key columns of the `PRIMARY KEY` of `table`, when one is declared (`alter.rs`, the
- `unique_key_on`: Whether `table` carries a unique index exactly on `columns`, in order (`alter.rs`,
- `object_expressions`: The stored texts of the `DEFAULT`, computed column and `CHECK` expressions of the
- `is_internal_table`: Whether the table of storage identifier `table` is an internal table of the catalogue,
- `classify_table_reference`: Classifies the written name in the current database and default schema.



### `context::ExpressionText`

*Struct*

The text of one object expression and what it belongs to.

**Fields:**
- `column: Option<vauban_catalog::ColumnId>` - The column a `DEFAULT` or a computed column belongs to; `None` for a `CHECK`.
- `constraint: Option<String>` - The name of the constraint, for a `DEFAULT` and a `CHECK` that have one; `None` for a
- `text: String` - The text the catalogue stores: `((0))` for `DEFAULT 0`, `([a]>=(0))` for



### `context::NoVariables`

*Struct*

A scope with no variable at all: a client's `SELECT 1`, and the tests.

**Unit Struct**

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &NoVariables) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> NoVariables`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> NoVariables`
- **VariableScope**
  - `fn type_of(self: &Self, _name: &str) -> Option<TypeInfo>`



### `context::ObjectExpressionTexts`

*Struct*

The stored texts of the object expressions of one table, as
[`CatalogView::object_expressions`] hands them out.

**Fields:**
- `name: Option<vauban_catalog::QualifiedName>` - The three-part name of the table, which a column qualified by it in a text resolves
- `columns: Vec<crate::bound::ColumnBinding>` - The columns of the table, in the order of the row `storage` hands out, as
- `defaults: Vec<ExpressionText>` - One entry per column that has a `DEFAULT`, in the order of the columns.
- `computed: Vec<ExpressionText>` - One entry per computed column, in the order of the columns.
- `checks: Vec<ExpressionText>` - One entry per `CHECK` constraint, in the order the table declares them.



### `context::ResolvedTable`

*Struct*

What [`CatalogView::resolve_table`] found behind a written name.

**Fields:**
- `object: vauban_catalog::ObjectId` - Identifier of the object, as `sys.objects.object_id` publishes it. The argument of
- `table: Option<vauban_catalog::TableId>` - Identifier of the rows in `storage`, for a [`ResolvedTableKind::Table`]; `None` for
- `columns: Vec<crate::bound::ColumnBinding>` - The columns, in the order of the row `storage` hands out.
- `kind: ResolvedTableKind` - Whether the name reached a table or a view.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ResolvedTable`



### `context::ResolvedTableKind`

*Enum*

What a resolved name turned out to be.

**Variants:**
- `Table` - A table, with its own rows in `storage`.
- `View` - A view, whose rows come from the query of its definition.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ResolvedTableKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ResolvedTableKind`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `context::SessionOptions`

*Struct*

The subset of the `SET` options that typing and evaluation depend on.

`session::SetOptions` (the whole state of a connection) derives a value of this type;
`binder` and `executor` know nothing of the session crate, which depends on them. The
five booleans plus the table of `SET IDENTITY_INSERT`, a field of [`BindContext`] by
value.

**Fields:**
- `ansi_nulls: bool` - `SET ANSI_NULLS`: `= NULL` compares as unknown instead of as `IS NULL`.
- `ansi_warnings: bool` - `SET ANSI_WARNINGS`: an aggregate over a `NULL`, a divide by zero or a truncation
- `arithabort: bool` - `SET ARITHABORT`: an overflow or a divide by zero ends the batch.
- `concat_null_yields_null: bool` - `SET CONCAT_NULL_YIELDS_NULL`: `'a' + NULL` is `NULL` instead of `'a'`.
- `numeric_roundabort: bool` - `SET NUMERIC_ROUNDABORT`: losing precision in a numeric operation raises.
- `identity_insert: Option<([u8; 128], u8, [u8; 128], u8, [u8; 128], u8)>` - Database, schema and object of the table `SET IDENTITY_INSERT` opened, or absent.

**Methods:**

- `fn with_identity_insert(self: Self, database: &str, schema: &str, name: &str) -> Self` - Names the table whose identity column may take an explicit value.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SessionOptions) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SessionOptions`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> Self`



### `context::TableReferenceKind`

*Enum*

The classification needed before interpreting arguments attached to a table name.

**Variants:**
- `Table` - A table or view whose arguments may spell a table hint.
- `TableValuedFunction` - A table-valued function whose arguments are expressions, not hints.
- `Unknown` - No classification is available; the arguments are read as a table hint.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TableReferenceKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableReferenceKind) -> bool`



### `context::VariableScope`

*Trait*

The variables declared in the batch being bound.

`@x` is a local variable, looked up here; `@@x` is a built-in function, looked up in
the `sysfn` registry instead.

**Methods:**

- `type_of`: The declared type of `name`, `@` included, or `None` when no such variable is in


## Methods of `context::BindContext`

### `context::BindContext::scalar`

*Function*

A minimal context: no catalogue, no variable, default database and schema.

`database` is `master` and `default_schema` is `dbo`, the pair a client connecting
without a database name gets. `session` builds production contexts from the
connection state instead.

```rust
fn scalar(text: &'a str, options: SessionOptions) -> Self
```


## Methods of `context::SessionOptions`

### `context::SessionOptions::with_identity_insert`

*Function*

Names the table whose identity column may take an explicit value.

`database`, `schema` and `name` are the three parts `insert.rs` compares with the
`INSERT` target, filling missing parts of the target from the bind context
(`tests/bind_insert.rs`, `identity_insert_on_for_the_target_accepts_an_explicit_value`).

```rust
fn with_identity_insert(self: Self, database: &str, schema: &str, name: &str) -> Self
```


## Module `datatype`

### `datatype::resolve_declared_type`

*Function*

Resolves the declared type of a parameter or variable into the type it carries, nullable.

This is [`resolve_data_type`] for callers outside the binder that read a declaration
list themselves, such as the `@params` of `sp_executesql` and `sp_prepare`. It applies
the declaration defaults (`varchar` is `varchar(1)`, `decimal` is `decimal(18, 0)`,
`datetime2` keeps its written scale) and answers 2715 for an unknown name, 2716 for
`int(10)` (`declared_type_is_the_resolved_type_nullable`). `position` is the 1-based
rank of the declaration in its list, the `#<n>` of those two messages.

A declared parameter or variable accepts `NULL`, hence the nullable [`TypeInfo`].

```rust
fn resolve_declared_type(ty: &vauban_parser::DataType, position: u32) -> vauban_errors::SqlResult<vauban_types::TypeInfo>
```


## Module `execute`

### `execute::BoundExecArg`

*Struct*

One argument of an `EXECUTE`.

**Fields:**
- `name: Option<String>` - The parameter name, `@` included, for a named argument; `None` for a positional one.
- `value: Option<crate::bound::BoundExpr>` - The value: a bound constant or variable, with the type binding inferred for it, or
- `output: bool` - `OUTPUT` was written.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundExecArg`



### `execute::BoundExecTarget`

*Enum*

What an `EXECUTE` runs.

**Variants:**
- `Procedure{ name: String, raw: vauban_parser::ObjectName }` - A stored procedure, by name. `name` is normalised and **not** resolved: the session
- `ProcedureVariable(crate::bound::BoundExpr)` - A stored procedure whose name is read from a variable, `EXEC @t`: the session
- `Dynamic(crate::bound::BoundExpr)` - T-SQL text built by the statement: `EXEC('…')`, `EXEC(@t)` and `EXEC('a' + @b')`.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> BoundExecTarget`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `execute::BoundExecute`

*Struct*

An `EXECUTE`, bound.

**Fields:**
- `target: BoundExecTarget` - What is run.
- `args: Vec<BoundExecArg>` - The arguments, in the order they were written.
- `return_into: Option<String>` - The `@rc =` variable receiving the return status, `None` when the form was not
- `line: u32` - Line of the statement.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> BoundExecute`


## Module `statement`

### `statement::bind`

*Function*

Binds one statement of a batch against `ctx`.

## Errors

A binding error is a `SqlError` with the number SQL Server uses (137, 195, 207, 263,
1060, 4145, 8117…), so that a client cannot tell the two apart. An expression whose tree
is deeper than the binder walks is 8631, carrying the line of the statement. A statement
the binder does not bind yet is the internal error 50000 built by `unsupported`, which
names it. The DDL of `ddl.rs` adds 2714, 2715 and 448 to that list.

## Where the line of a binding error comes from

From the node the check hangs on, and **there is no rule** saying which node that is
(`crate::errors`, module header). The raising sites therefore each answer their own
line, and this function puts the **statement**'s line on the numbers that want it
(`crate::errors::NAMES_THE_STATEMENT`) and on those alone — the mirror of what `session`
does for run-time errors, which want it without exception. 257 belongs to that list
although the very call that raises it raises 402 and 8117, which do not: the number
decides, not the site.

```rust
fn bind(stmt: &vauban_parser::Statement, ctx: &crate::context::BindContext) -> vauban_errors::SqlResult<crate::bound::BoundStatement>
```


## Module `stored_text`

### `stored_text::ExpressionKind`

*Enum*

How the text of an object expression is read back: a `CHECK` is a predicate, a `DEFAULT`
and a computed column are values. The two are parsed in different positions of a `SELECT`
([`parse_stored_expression`]).

**Variants:**
- `Predicate` - The predicate of a `CHECK`.
- `Value` - The value of a `DEFAULT` or of a computed column.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ExpressionKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ExpressionKind`



### `stored_text::parse_stored_expression`

*Function*

Reads back the stored text of an object expression.

A predicate is read as the `WHERE` of `SELECT 1 WHERE <text>`, a value as the one item of
`SELECT <text>`. A type name written between brackets, `CONVERT([int],(1))`, is kept with
its brackets by the parser; it is taken off here so that the tree names the type `int`,
as it would for `CONVERT(int, 1)` (unit test `a_bracketed_type_name_reads_back_bare`).

## Errors

The syntax error of the text, or the internal error when the text holds something else
than one expression.

```rust
fn parse_stored_expression(text: &str, kind: ExpressionKind) -> vauban_errors::SqlResult<vauban_parser::Expr>
```


## Module `variables`

### `variables::BatchVariables`

*Struct*

The variables a batch has declared so far, with their declared types.

The scope the session builds for a batch: empty at the start, one entry per
[`BoundDeclaration`] the session enters with [`BatchVariables::declare`] after the
binder answered a [`BoundStatement::Declare`]. Names are found by their
[`BatchVariables::name_key`]: `@x` and `@X` are one variable, and so are `@É` and `@é`
(`tests/bind_variables.rs`, `the_scope_is_case_insensitive`,
`the_scope_folds_names_as_the_instance_collation_does`).

Each name takes the next position when it is declared, and a lookup hashes its key to
find that position rather than walking the names declared before it.

The type is read through [`VariableScope`], the trait [`BindContext`] borrows; nothing
here is mutable behind a shared reference, so the scope does not change while a
statement is being bound.

**Methods:**

- `fn new() -> Self` - A scope with no variable.
- `fn declare(self: & mut Self, name: &str, ty: TypeInfo) -> SqlResult<()>` - Enters `name` (`@` included) with its declared type.
- `fn declare_held_by(self: & mut Self, stmt: &BoundStatement) -> SqlResult<()>` - Enters the declarations `stmt` carries: those of a [`BoundStatement::Declare`], and
- `fn name_key(name: &str) -> Cow<str>` - The key a variable name is found under, so that two names the instance collation

**Trait Implementations:**

- **VariableScope**
  - `fn type_of(self: &Self, name: &str) -> Option<TypeInfo>`
- **Clone**
  - `fn clone(self: &Self) -> BatchVariables`
- **Default**
  - `fn default() -> BatchVariables`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `variables::BatchVariables`

### `variables::BatchVariables::declare`

*Function*

Enters `name` (`@` included) with its declared type.

## Errors

Error 134 when a variable of that name, in any case, is already in the scope. The
binder raises the same 134 on a `DECLARE` of a name already in scope
(`tests/bind_variables.rs`, `a_second_declare_of_the_same_name_is_134`), so a
caller that declares what the binder accepted does not meet this error; it stands
for a caller that skips the binder.

```rust
fn declare(self: & mut Self, name: &str, ty: TypeInfo) -> SqlResult<()>
```



### `variables::BatchVariables::name_key`

*Function*

The key a variable name is found under, so that two names the instance collation
holds equal share it.

The collation ignores case, width and the difference between a letter and the
letters it is written as, and keeps accents. On the pairs of
`the_scope_folds_names_as_the_instance_collation_does` (`tests/bind_variables.rs`),
and on those alone: `@X` and `@x`, `@É` and `@é`, `@ß` and `@SS`, `@σ` and `@ς`,
`@Ａ` and `@a`, `@Æ` and `@ae` share a key, while `@e` and `@é`, `@İ` and `@i`,
`@Ѣ` and `@ѣ`, the ohm sign and `@ω`, the kelvin sign and `@k` do not. A few
capitals the collation does not hold equal to their lower case keep their own key
([`KEPT_CAPITALS`]). Kana and the other ligatures are not folded here.

A name written in lower-case ASCII is its own key, borrowed as it is.

```rust
fn name_key(name: &str) -> Cow<str>
```
