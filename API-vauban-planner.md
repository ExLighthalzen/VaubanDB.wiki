# vauban-planner

Crate `vauban-planner`: turns the bound logical plan into the physical plan the
`executor` runs.

The `binder` says **what** to compute, this crate says **how**: which access path reads
a table, which algorithm pairs two inputs, in which order the operators are stacked.
It computes no value and reads no row: its whole view of the database is the one
question [`PlanCatalog`] answers, which is the single field of [`PlanContext`]
(`context.rs`).

# What is translated, and what is not

The nodes whose translation is one-to-one,
[`LogicalPlan::OneRow`](vauban_binder::LogicalPlan::OneRow),
`Values`, `Scan`, `Filter`, `Project` and `Limit`, become
[`PhysicalPlan::OneRow`], `Values`, [`TableScan`](PhysicalPlan::TableScan), `Filter`,
`Project` and [`Top`](PhysicalPlan::Top). A `Filter` over a scan becomes an
[`IndexSeek`](PhysicalPlan::IndexSeek) when its predicate covers a prefix of an index
of the scanned table (`seek.rs`; `tests/trivial.rs`,
`filter_project_over_scan_becomes_a_seek_under_the_project`).

Four nodes go through a rule file, which picks the operator that runs them: `Join`
becomes a [`HashJoin`](PhysicalPlan::HashJoin) or a
[`NestedLoopJoin`](PhysicalPlan::NestedLoopJoin) (`tests/trivial.rs`,
`a_join_with_an_equality_on_a_literal_produces_a_hash_join`), `Aggregate` a
[`HashAggregate`](PhysicalPlan::HashAggregate) or a
[`StreamAggregate`](PhysicalPlan::StreamAggregate) (`tests/trivial.rs`,
`an_aggregate_over_a_scan_produces_a_hash_aggregate`), `Sort` a
[`Sort`](PhysicalPlan::Sort) which disappears when its input delivers the order asked
for (`tests/aggregate_sort.rs`, `a_sort_the_index_already_delivers_is_dropped`), and
`Distinct` its [`Distinct`](PhysicalPlan::Distinct) (`tests/aggregate_sort.rs`,
`distinct_is_a_distinct_node`).

The two nodes of [`LogicalPlan`](vauban_binder::LogicalPlan) left, `SetOp` and
`Subquery`, answer an internal error saying they are not implemented yet
(`tests/trivial.rs`, `a_set_operator_is_not_implemented_yet`,
`a_subquery_expression_is_not_implemented_yet`).

# File plan

`physical.rs` declares the variants of [`PhysicalPlan`]; the rule files produce them
and declare no type of their own.

| File(s) | Holds |
|---|---|
| `physical.rs` | the types of the physical plan |
| `context.rs` | what a rule may read about the database |
| `plan.rs` | the translation, one operator per node |
| `explain.rs` | the textual form of a plan |
| `testing.rs` | the test double of [`PlanCatalog`] |
| `seek.rs` | an index seek in place of a filter |
| `join.rs` | the join operators |
| `aggregate.rs`, `sort.rs` | aggregation, ordering, top-N and `DISTINCT` |
| `subquery.rs` | subqueries |
| `dml.rs` | `INSERT`, `UPDATE` and `DELETE` |
| `setop.rs` | `UNION`, `EXCEPT` and `INTERSECT` |

Each rule file holds the entry point `plan.rs` calls. An entry point that builds a
node of its own answers an internal error until its rule is written, which fails
[`plan`]; `setop.rs` and `subquery.rs` are where that stands. The two hooks that
rewrite a node `plan.rs` builds anyway are written, and each answers `Ok(None)` where
its rule does not apply: the seek in place of a filter (`seek::try_index_seek`;
`tests/seek.rs`, `a_non_indexed_column_keeps_the_table_scan`) and the top-N in place
of a sort followed by a top (`sort::try_top_n`; `tests/aggregate_sort.rs`,
`top_over_a_sort_becomes_a_top_n` and `top_without_order_by_stays_a_plain_top`).

# Where the context comes from

[`PlanContext`] carries one thing, [`PlanCatalog`], keyed on the
[`TableId`](vauban_storage::TableId) a bound `Scan` holds. [`SnapshotIndexes`] is the
production implementation, which keeps the indexes of [`StorageIndexes`] to those the
snapshot of the binding sees, [`NoIndexes`] the one that reports no index, and
[`testing::FakeCatalog`] the double the rule tests declare their indexes with. The
reasons for this shape are in `context.rs`.

## Contents

- [`vauban_planner`](#module-vauban_planner)
- [`context`](#module-context)
- [`explain`](#module-explain)
- [`physical`](#module-physical)
- [`physical::PhysicalPlan`](#methods-of-physicalphysicalplan)
- [`plan`](#module-plan)
- [`testing`](#module-testing)
- [`testing::FakeCatalog`](#methods-of-testingfakecatalog)

## Module `vauban_planner`

**vauban_planner**



### Module: testing

The test double of [`PlanCatalog`], for the tests of the planning rules.

A planning rule is tested by declaring the indexes it may choose from, not by building
a catalogue over a storage and a transaction manager. [`FakeCatalog`] is that
declaration; it is `pub` because the integration tests of the crate use it, and it is
part of no production path.


## Module `context`

### `context::NoIndexes`

*Struct*

A catalogue that reports no index, which leaves a read planned as a scan.

Meant for a caller that has no catalogue yet, and the one the tests of
`tests/trivial.rs` build their [`PlanContext`] on.

**Unit Struct**

**Traits:** Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> NoIndexes`
- **PlanCatalog**
  - `fn indexes_of(self: &Self, _table: TableId) -> Vec<(IndexId, IndexShape)>` - Answers the empty vector for any table.
- **Clone**
  - `fn clone(self: &Self) -> NoIndexes`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `context::PlanCatalog`

*Trait*

What a planning rule may read about the database.

The trait has the single question the planning rules ask: which indexes a table
has, and of which shape. Growing it is the business of the rule that needs more.

**Methods:**

- `indexes_of`: The indexes of `table`, each with the identifier



### `context::PlanContext`

*Struct*

What [`plan`](crate::plan) is given besides the statement.

**Generic Parameters:**
- 'a

**Fields:**
- `catalog: &'a dyn PlanCatalog` - The indexes the rules may choose from.



### `context::SnapshotIndexes`

*Struct*

The [`PlanCatalog`] of a statement bound against a [`CatalogSnapshot`]: the indexes
`storage` holds for a table, kept to those the snapshot sees.

`storage` holds an index from its `CREATE INDEX` on, committed or not, while the snapshot
sees it under the rules of the transaction it was built for: another transaction's
`CREATE INDEX` it has not committed is left out of the plan, and so is an index the
transaction of the snapshot has dropped and not committed yet
(`crates/vauban-session/tests/ddl_visibility.rs`,
`an_uncommitted_create_index_is_waited_for_then_left_out`). A table the snapshot does not
hold keeps the answer of `storage`.

**Generic Parameters:**
- 'a

**Fields:**
- `storage: &'a dyn Storage` - The storage the shapes of the indexes are read from.
- `snapshot: &'a vauban_catalog::CatalogSnapshot` - The snapshot the statement was bound against.

**Trait Implementations:**

- **PlanCatalog**
  - `fn indexes_of(self: &Self, table: TableId) -> Vec<(IndexId, IndexShape)>` - The answer of [`StorageIndexes`], less the indexes the snapshot does not list for



### `context::StorageIndexes`

*Struct*

The production [`PlanCatalog`]: the indexes the storage layer holds.

**Generic Parameters:**
- 'a

**Tuple Struct**: `(&'a dyn Storage)`

**Trait Implementations:**

- **PlanCatalog**
  - `fn indexes_of(self: &Self, table: TableId) -> Vec<(IndexId, IndexShape)>` - Delegates to [`Storage::indexes`](vauban_storage::Storage::indexes).


## Module `explain`

### `explain::explain`

*Function*

Writes `plan` as one line per node, each indented by two spaces per level.

The root is written at indentation zero and the lines are joined by `\n`, with no
trailing newline: a `Project` over a `Filter` over a `TableScan` is three lines
indented by 0, 2 and 4 spaces (`tests/trivial.rs`, `explain_writes_one_line_per_node`).

A node that holds a vector of inputs writes each of them one level deeper, as a node
that holds one input does (`tests/setop.rs`, `explain_indents_union_inputs`).

```rust
fn explain(plan: &crate::physical::PhysicalPlan) -> String
```


## Module `physical`

### `physical::KeyRangeExpr`

*Enum*

The keys a [`PhysicalPlan::IndexSeek`] serves, with bounds still to evaluate.

The shape of [`KeyRange`](vauban_storage::KeyRange), one level earlier: where the
storage range holds [`Value`](vauban_types::Value)s, this one holds the expressions
the executor evaluates into them before calling
[`Storage::seek`](vauban_storage::Storage::seek). A bound of `p` columns is a prefix of
the index key, with the same meaning as in `storage`.

**Variants:**
- `Point(Vec<vauban_binder::BoundExpr>)` - The keys whose first columns equal the given expressions.
- `Between(std::ops::Bound<Vec<vauban_binder::BoundExpr>>, std::ops::Bound<Vec<vauban_binder::BoundExpr>>)` - The keys between two bounds, in index order.
- `Full` - The whole index.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> KeyRangeExpr`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalDeclaration`

*Struct*

One variable of a [`PhysicalStatement::Declare`], with the plans of the subqueries its
initial value holds.

The three fields the binder wrote are carried across unchanged; `subplans` is what
planning adds.

**Fields:**
- `name: String` - The name, `@` included, as written.
- `ty: vauban_types::TypeInfo` - The declared type, nullability and collation included.
- `value: Option<vauban_binder::BoundExpr>` - The initial value, already converted to `ty`; `None` for a `DECLARE` written
- `subplans: Vec<SubPlan>` - One plan per subquery `value` holds, in the order

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalDeclaration`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalDelete`

*Struct*

A `DELETE`, planned. Not produced yet.

**Fields:**
- `table: vauban_catalog::TableId` - The table rows are deleted from.
- `input: PhysicalPlan` - The rows to delete, and how they are reached.
- `spool: bool` - True when the rows must be read entirely before the first one is deleted.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalDelete`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalInsert`

*Struct*

An `INSERT`, planned. Not produced yet.

**Fields:**
- `table: vauban_catalog::TableId` - The table written into.
- `columns: Vec<vauban_binder::ColumnBinding>` - The target columns, in the order the rows of `source` fill them.
- `source: PhysicalPlan` - The rows to insert.
- `spool: bool` - True when the rows must be read entirely before the first one is written: the
- `target: vauban_binder::TargetExpressions` - The `DEFAULT` of each column `columns` leaves out, the computed columns and the

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalInsert`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalJoinKind`

*Enum*

How a physical join pairs the rows of its two inputs.

The five kinds of [`JoinKind`] plus the two a decorrelated subquery produces: an
`EXISTS` becomes [`PhysicalJoinKind::Semi`] and a `NOT EXISTS`
[`PhysicalJoinKind::AntiSemi`].

**Variants:**
- `Inner` - Keeps the paired rows alone.
- `Left` - Keeps the unpaired rows of the left input too, padded with `NULL`.
- `Right` - Keeps the unpaired rows of the right input too, padded with `NULL`.
- `Full` - Keeps the unpaired rows of both inputs, padded with `NULL` on the other side.
- `Cross` - Pairs each row of the left input with each row of the right.
- `Semi` - Keeps one copy of each left row that has at least one match on the right.
- `AntiSemi` - Keeps the left rows that have no match on the right.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &PhysicalJoinKind) -> bool`
- **From**
  - `fn from(kind: JoinKind) -> Self` - Maps the five bound kinds onto the five of the same name; `Semi` and `AntiSemi`
- **Clone**
  - `fn clone(self: &Self) -> PhysicalJoinKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `physical::PhysicalPlan`

*Enum*

A node of the physical plan: how the rows are produced.

The bound plan says what to compute ([`LogicalPlan`](vauban_binder::LogicalPlan)); this
one says with which operator. An executor is meant to build one operator per variant,
which is why the whole list is declared here and the enum is not `#[non_exhaustive]`.

**Variants:**
- `OneRow` - One row, zero column: the source of a `SELECT` without `FROM`.
- `Values{ rows: Vec<Vec<vauban_binder::BoundExpr>>, schema: vauban_binder::OutputSchema }` - Constant rows.
- `TableScan{ table: vauban_catalog::TableId, columns: Vec<vauban_binder::ColumnBinding>, alias: String, schema: vauban_binder::OutputSchema, hints: vauban_binder::LockHints }` - Reads the rows of one table, in the order `storage` hands them out.
- `IndexSeek{ index: vauban_storage::IndexId, range: KeyRangeExpr, columns: Vec<vauban_binder::ColumnBinding>, direction: vauban_storage::Direction, schema: vauban_binder::OutputSchema, hints: vauban_binder::LockHints }` - Reads the rows an index serves for a range of keys.
- `Filter{ input: Box<PhysicalPlan>, predicate: vauban_binder::BoundExpr }` - Keeps the rows of `input` for which `predicate` is true.
- `Project{ input: Box<PhysicalPlan>, exprs: Vec<vauban_binder::BoundProjection>, schema: vauban_binder::OutputSchema }` - Computes a new row from each row of `input`.
- `Top{ input: Box<PhysicalPlan>, top: vauban_binder::BoundTop }` - `TOP n [PERCENT] [WITH TIES]` over `input`, without a sort of its own.
- `NestedLoopJoin{ outer: Box<PhysicalPlan>, inner: Box<PhysicalPlan>, kind: PhysicalJoinKind, on: Option<vauban_binder::BoundExpr>, schema: vauban_binder::OutputSchema }` - Pairs the rows of two inputs by walking the inner one for each row of the outer.
- `HashJoin{ build: Box<PhysicalPlan>, probe: Box<PhysicalPlan>, kind: PhysicalJoinKind, keys: Vec<(vauban_binder::BoundExpr, vauban_binder::BoundExpr)>, residual: Option<vauban_binder::BoundExpr>, schema: vauban_binder::OutputSchema }` - Pairs the rows of two inputs through a hash table built on one of them. Not
- `HashAggregate{ input: Box<PhysicalPlan>, group_by: Vec<vauban_binder::BoundExpr>, aggregates: Vec<vauban_binder::AggregateCall>, schema: vauban_binder::OutputSchema }` - Groups the rows of `input` through a hash table, in whichever order they arrive.
- `StreamAggregate{ input: Box<PhysicalPlan>, group_by: Vec<vauban_binder::BoundExpr>, aggregates: Vec<vauban_binder::AggregateCall>, schema: vauban_binder::OutputSchema }` - Groups the rows of an input already ordered on `group_by`, one group at a time.
- `Sort{ input: Box<PhysicalPlan>, keys: Vec<vauban_binder::SortKey> }` - Orders the rows of `input`.
- `TopN{ input: Box<PhysicalPlan>, keys: Vec<vauban_binder::SortKey>, top: vauban_binder::BoundTop }` - Orders the rows of `input` and keeps the first ones, without sorting the whole
- `Distinct(Box<PhysicalPlan>)` - Removes the duplicate rows of its input.
- `SubqueryEval{ input: Box<PhysicalPlan>, subplans: Vec<SubPlan>, schema: vauban_binder::OutputSchema }` - Evaluates the subqueries an expression of `input` holds, once per row for a
- `Union{ inputs: Vec<PhysicalPlan>, all: bool, schema: vauban_binder::OutputSchema }` - `UNION [ALL]` of its operands, in the order they were written. Not produced yet.
- `Except{ inputs: Vec<PhysicalPlan>, all: bool, schema: vauban_binder::OutputSchema }` - `EXCEPT` of its operands, applied left to right. Not produced yet.
- `Intersect{ inputs: Vec<PhysicalPlan>, all: bool, schema: vauban_binder::OutputSchema }` - `INTERSECT` of its operands, applied left to right. Not produced yet.

**Methods:**

- `fn row_id_tables(self: &Self) -> Vec<TableId>` - The table of each row identifier the rows of this node carry after their visible
- `fn row_id_count(self: &Self) -> usize` - How many row identifiers the rows of this node carry after their visible values:
- `fn schema(self: &Self) -> &OutputSchema` - The columns this node produces.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalPlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalSelectInto`

*Struct*

A `SELECT … INTO`, planned.

**Fields:**
- `def: vauban_catalog::TableDef` - The table to create.
- `source: PhysicalPlan` - The rows to write into it.
- `spool: bool` - True when the source must be read entirely before the first row is written.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalSelectInto`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalStatement`

*Enum*

A statement, planned: what the `executor` runs.

One variant per variant of [`BoundStatement`](vauban_binder::BoundStatement).
Deliberately **not** `#[non_exhaustive]`: adding a variant must break the compilation
of the consumers rather than pass unnoticed.

The variants that carry no relational plan — DDL, `USE`, the transaction statements —
hold the payload the binder built, unchanged: planning has nothing to choose for them,
and `plan.rs` moves them across. A `DECLARE`, a `SET`, the condition of an `IF` or of a
`WHILE` and a `RETURN` carry, beside their expression, the plan of each subquery it
holds ([`SubPlan`], [`StatementExpr`]), since an expression evaluated outside a plan has
no operator to hang one on.

**Variants:**
- `Query(PhysicalPlan)` - A `SELECT` and its physical plan.
- `Ddl(vauban_binder::DdlStatement)` - A DDL statement, carried across from the bound statement.
- `Use{ database: String }` - `USE <database>`, carried across from the bound statement.
- `Insert(PhysicalInsert)` - `INSERT`. Not produced yet.
- `SelectInto(PhysicalSelectInto)` - `SELECT … INTO`.
- `Update(PhysicalUpdate)` - `UPDATE`. Not produced yet.
- `Delete(PhysicalDelete)` - `DELETE`. Not produced yet.
- `SetVariable{ name: String, value: vauban_binder::BoundExpr, subplans: Vec<SubPlan> }` - `SET @x = e`, the assignment of one variable.
- `SelectAssign{ input: PhysicalPlan, assignments: Vec<(String, vauban_binder::BoundExpr)> }` - `SELECT @x = a, @y = b FROM t …`, the assignment of variables from the rows of a
- `Declare(Vec<PhysicalDeclaration>)` - `DECLARE @a int, @b varchar(10) = 'x'`, in the order the declarations were written.
- `If{ condition: StatementExpr, then_: Box<PhysicalStatement>, else_: Option<Box<PhysicalStatement>> }` - `IF p stmt [ELSE stmt]`, both branches planned.
- `While{ condition: StatementExpr, body: Box<PhysicalStatement> }` - `WHILE p stmt`, body planned.
- `Block(Vec<PhysicalStatement>)` - `BEGIN … END`, the statements planned in the order they were written.
- `Break` - `BREAK`.
- `Continue` - `CONTINUE`.
- `Return(Option<StatementExpr>)` - `RETURN [e]`, the expression being `None` for a bare `RETURN`.
- `Goto{ label: String }` - `GOTO label`, the name carried across from the bound statement: there is nothing to
- `Label{ name: String }` - `label:`, carried across from the bound statement. Runs nothing.
- `Print(vauban_binder::BoundExpr)` - `PRINT e`.
- `Transaction(vauban_binder::TxnStatement)` - `BEGIN`, `COMMIT`, `ROLLBACK` and `SAVE TRANSACTION`.
- `Execute(vauban_binder::BoundExecute)` - `EXECUTE`, carried across from the bound statement.
- `SetOption(Box<vauban_binder::SetOptionStatement>)` - `SET <option>`, carried across from the bound statement: there is nothing to plan,
- `Deferred(Box<vauban_binder::DeferredStatement>)` - A statement of a branch or of a loop body left unbound, carried across from the

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalStatement`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::PhysicalUpdate`

*Struct*

An `UPDATE`, planned. Not produced yet.

**Fields:**
- `table: vauban_catalog::TableId` - The table written into.
- `input: PhysicalPlan` - The rows to update, and how they are reached.
- `assignments: Vec<(vauban_binder::ColumnBinding, vauban_binder::BoundExpr)>` - One `SET c = e` per entry, in the order they were written.
- `spool: bool` - True when the rows must be read entirely before the first one is written.
- `target: vauban_binder::TargetExpressions` - The computed columns and the `CHECK` constraints of the table, bound once for the

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PhysicalUpdate`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::ROW_ID_NAME`

*Constant*: `&str`

Name of a row-identifier binding. No scope of the binder holds it, so a query cannot
name the column.



### `physical::StatementExpr`

*Struct*

An expression a statement evaluates outside any plan — the condition of an `IF` or of a
`WHILE`, the value of a `RETURN` — and the plans of the subqueries it holds.

The bound expression is carried across unchanged; `subplans` is what planning adds, one
plan per subquery written directly in `expr`, in the order
[`SubqueryEval`](PhysicalPlan::SubqueryEval) lists them. A subquery nested in one of
those is planned inside the plan of its parent, as it is in a query.

**Fields:**
- `expr: vauban_binder::BoundExpr` - The expression, as the binder bound it.
- `subplans: Vec<SubPlan>` - One plan per subquery `expr` holds, empty for `IF 1 = 1`

**Trait Implementations:**

- **From**
  - `fn from(expr: BoundExpr) -> Self` - An expression planned with no subquery plan, which is what an expression that holds
- **Clone**
  - `fn clone(self: &Self) -> StatementExpr`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::SubPlan`

*Struct*

One subquery of a [`PhysicalPlan::SubqueryEval`], or of an expression a statement
evaluates outside any plan ([`PhysicalDeclaration`], [`StatementExpr`],
[`PhysicalStatement::SetVariable`]).

**Fields:**
- `id: vauban_binder::SubqueryId` - The identity of the bound node this plan was built from; the executor finds the
- `plan: PhysicalPlan` - The plan of the subquery.
- `correlated: bool` - True when the plan reads a column of the outer row, which makes it run once per

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SubPlan`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `physical::row_id_binding`

*Function*

The binding that asks a [`PhysicalPlan::TableScan`] or a [`PhysicalPlan::IndexSeek`] of
`table` to emit, after the columns of its `schema`, the
[`RowId`](vauban_storage::RowId) of each row it reads.

## The row identifier in the row stream

A plan asks for row identifiers so that a write statement can reach, from a row of its
input, the row of its target table that produced it. The identifier is an invisible
column: it has no entry in any `schema`, and no expression of the plan reads it, so the
positions the binder resolved are left as they were. Each row carries the identifiers
after its visible values, as a tail:

- a scan or a seek appends one value per row-identifier binding of its `columns`;
- `Filter`, `Top`, `Sort`, `TopN` and `SubqueryEval` hand the row over, tail included;
- `Project` appends the tail of its input after the values it computes;
- a join puts the visible values of both sides first, then the tail of the left side,
  then that of the right; a side padded with `NULL` has a `NULL` per identifier;
- `Distinct`, the aggregates and the set operators build rows of their own, without
  a tail.

[`PhysicalPlan::row_id_tables`] lists the table each value of the tail belongs to, in
that order (`tests/row_id.rs`, `the_tail_follows_the_join_order`).

The binding is recognised by its `column`, which holds the table, negated and moved one
down so that it stays below 0, the identifier the binder gives a computed column, and
below the identifiers of the columns of a table, which start at 1 (`tests/row_id.rs`,
`the_binding_names_its_table`). Its `index` is 0, a position inside each row of a table
with a column: a reader that picks the values of `columns` by `index` without telling
this binding apart still reads inside the row.

`None` for a table whose identifier does not fit in a column identifier.

```rust
fn row_id_binding(table: vauban_catalog::TableId) -> Option<vauban_binder::ColumnBinding>
```



### `physical::row_id_table`

*Function*

The table a row-identifier binding names, `None` for the binding of a column
(`tests/row_id.rs`, `the_binding_names_its_table`).

```rust
fn row_id_table(binding: &vauban_binder::ColumnBinding) -> Option<vauban_catalog::TableId>
```


## Methods of `physical::PhysicalPlan`

### `physical::PhysicalPlan::row_id_tables`

*Function*

The table of each row identifier the rows of this node carry after their visible
values, in the order of the tail ([`row_id_binding`]). Empty for a plan nothing
asked a row identifier of.

```rust
fn row_id_tables(self: &Self) -> Vec<TableId>
```


## Module `plan`

### `plan::plan`

*Function*

Turns a bound statement into the physical statement the `executor` runs.

## Errors

The internal error 50000 of a form not implemented yet (`tests/trivial.rs`,
`join_is_not_implemented_yet`), and what a planning rule raises once it is written.

```rust
fn plan(stmt: vauban_binder::BoundStatement, ctx: &crate::context::PlanContext) -> vauban_errors::SqlResult<crate::physical::PhysicalStatement>
```


## Module `testing`

### `testing::FakeCatalog`

*Struct*

A [`PlanCatalog`] whose indexes are the ones the test declared.

```
use vauban_planner::{PlanCatalog, PlanContext, testing::FakeCatalog};
use vauban_storage::{KeyColumn, TableId};

let catalog = FakeCatalog::new().with_index(
    TableId(1),
    &[KeyColumn { column: 0, descending: false }],
    true,
);
assert_eq!(catalog.indexes_of(TableId(1)).len(), 1);
assert!(catalog.indexes_of(TableId(2)).is_empty());
let ctx = PlanContext { catalog: &catalog };
let _ = ctx.catalog.indexes_of(TableId(1));
```

**Methods:**

- `fn new() -> Self` - A catalogue with no index, which answers like [`NoIndexes`](crate::NoIndexes).
- `fn with_index(self: Self, table: TableId, columns: &[KeyColumn], unique: bool) -> Self` - Declares one index on `table`, over the given key columns.

**Trait Implementations:**

- **Default**
  - `fn default() -> FakeCatalog`
- **Clone**
  - `fn clone(self: &Self) -> FakeCatalog`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PlanCatalog**
  - `fn indexes_of(self: &Self, table: TableId) -> Vec<(IndexId, IndexShape)>` - The indexes declared by [`FakeCatalog::with_index`] on `table`, in declaration


## Methods of `testing::FakeCatalog`

### `testing::FakeCatalog::with_index`

*Function*

Declares one index on `table`, over the given key columns.

The [`IndexId`] is handed out by the double, starting at `1` and increasing in the
order the indexes were declared, so a test can name the index it expects to be
chosen. [`IndexShape::included`] is empty: a rule that reads it adds it here.

```rust
fn with_index(self: Self, table: TableId, columns: &[KeyColumn], unique: bool) -> Self
```
