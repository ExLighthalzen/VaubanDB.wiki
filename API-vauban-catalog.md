# vauban-catalog

Crate `vauban-catalog`: the metadata of the instance — databases, schemas, tables,
columns, indexes, constraints — and the `sys.*` / `INFORMATION_SCHEMA` views built on
them.

# Metadata, definitions, identifiers

- A `*Meta` ([`TableMeta`], [`ColumnMeta`], [`IndexMeta`], [`ConstraintMeta`],
  [`ObjectMeta`], [`DatabaseMeta`]) describes an object the catalogue **holds**.
- A `*Def` ([`TableDef`], [`IndexDef`]) describes an object a caller **asks for**. The
  translation from the AST of `parser` is done by this crate, not by its callers.
- An [`ObjectId`] is what a client reads in `sys.objects.object_id`; a
  [`TableId`](vauban_storage::TableId) is what `storage` handed out when the table was
  created. [`TableMeta`] carries both.

# File map

| File | Content |
|---|---|
| `ids.rs` | [`ObjectId`], [`ColumnId`] |
| `meta.rs` | [`QualifiedName`], [`IdentitySpec`], the `*Meta` types, [`ObjectKind`], [`AlterTable`] |
| `def.rs` | [`TableDef`], [`IndexDef`], [`ColumnDef`], [`ConstraintDef`], [`SortedColumn`], the internal table description |
| `catalog.rs` | [`Catalog`]: its fields and the dispatch of each method |
| `snapshot.rs` | [`CatalogSnapshot`]: type and name resolution |
| `bootstrap.rs` | system databases, schemas, internal tables |
| `database.rs` | `create_database` / `drop_database` |
| `table.rs` | `create_table` / `alter_table` / `drop_table` |
| `index.rs` | indexes, `PRIMARY KEY` and `UNIQUE` constraints |
| `constraints.rs` | `FOREIGN KEY`, `CHECK` and `DEFAULT` constraints |
| `identity.rs` | `next_identity` and its autonomous transaction |
| `sys_rows.rs` | the rows the internal tables carry about a user table, written at each DDL |
| `views/` | one file per group of system views, listed in `views/mod.rs` |

The internal tables are named `vauban_sys_*` and are not published to clients; what a
client reads is a view over them.

## Contents

- [`catalog`](#module-catalog)
- [`catalog::Catalog`](#methods-of-catalogcatalog)
- [`constraints`](#module-constraints)
- [`def`](#module-def)
- [`ids`](#module-ids)
- [`meta`](#module-meta)
- [`meta::SnapshotIsolationState`](#methods-of-metasnapshotisolationstate)
- [`snapshot`](#module-snapshot)
- [`snapshot::CatalogSnapshot`](#methods-of-snapshotcatalogsnapshot)
- [`views::dm_exec::live`](#module-viewsdm_execlive)
- [`views::sys_extra`](#module-viewssys_extra)
- [`views::sys_principals`](#module-viewssys_principals)

## Module `catalog`

### `catalog::Catalog`

*Struct*

The metadata of the instance: databases, schemas, tables, columns, indexes, constraints,
and the `sys.*` / `INFORMATION_SCHEMA` views built on them.

Built by [`Catalog::bootstrap`], shared behind an `Arc` by the sessions. Its state lives
in ordinary `storage` tables, so a mutation takes the [`TxnHandle`] it must be part of.

**Methods:**

- `fn live_sessions(self: &Self) -> &LiveSessions` - The live sessions of the engine.
- `fn live_rows(self: &Self, table: TableId) -> Option<Vec<Row>>` - The rows a scan of `table` reads instead of `storage`: those of the live sessions
- `fn bump_identity_after_explicit(self: &Self, txn: &TxnHandle, table: ObjectId, explicit: i64) -> SqlResult<()>` - Raises the identity counter after an explicit value was written under
- `fn bootstrap(storage: Arc<dyn Storage>, txn: Arc<TransactionManager>) -> Result<Self, InternalError>` - Opens the catalogue of `storage`, creating the system databases, their schemas and
- `fn snapshot(self: &Self, txn: &TxnHandle) -> CatalogSnapshot` - The catalogue as `txn` sees it: the rows its snapshot makes visible.
- `fn create_database(self: &Self, txn: &TxnHandle, name: &str, collation: Option<Collation>) -> SqlResult<DbId>` - Creates a database named `name`, with `collation` or the collation of the instance.
- `fn drop_database(self: &Self, txn: &TxnHandle, name: &str) -> SqlResult<()>` - Drops the database named `name`.
- `fn create_table(self: &Self, txn: &TxnHandle, def: &TableDef) -> SqlResult<TableMeta>` - Creates the table described by `def` and returns what was stored.
- `fn alter_table(self: &Self, txn: &TxnHandle, table_id: ObjectId, change: &AlterTable) -> SqlResult<TableMeta>` - Applies `change` to `table` and returns the table as it now stands.
- `fn drop_table(self: &Self, txn: &TxnHandle, table_id: ObjectId) -> SqlResult<()>` - Drops the table of identifier `table`.
- `fn create_index(self: &Self, txn: &TxnHandle, def: &IndexDef) -> SqlResult<IndexMeta>` - Creates the index described by `def` and returns what was stored.
- `fn drop_index(self: &Self, txn: &TxnHandle, index_id: IndexId) -> SqlResult<()>` - Drops the index of identifier `index`.
- `fn next_identity(self: &Self, txn: &TxnHandle, table_id: ObjectId) -> SqlResult<Decimal>` - Hands out the next `IDENTITY` value of `table`.
- `fn identity_current(self: &Self, txn: &TxnHandle, table_id: ObjectId) -> SqlResult<Option<Decimal>>` - Reads the last identity value generated for `table_id`, for `IDENT_CURRENT`.
- `fn reset_identity_for_truncate(self: &Self, txn: &TxnHandle, table_id: ObjectId) -> SqlResult<()>` - Clears the identity counter of `table_id` so the next [`Self::next_identity`] starts
- `fn set_database_option(self: &Self, txn: &TxnHandle, db: DbId, option: DatabaseOption, on: bool) -> SqlResult<()>` - Switches `option` on or off for the database `db`, inside `txn`.
- `fn alter_table_filling(self: &Self, txn: &TxnHandle, table: ObjectId, change: &AlterTable, fill: & mut dyn FnMut) -> SqlResult<TableMeta>` - [`Catalog::alter_table`], with the value each existing row takes in a `NOT NULL`
- `fn referencing_foreign_keys(self: &Self, table: ObjectId) -> SqlResult<Vec<ReferencingForeignKey>>` - The foreign keys that point at `table`, by increasing child [`ObjectId`].
- `fn constraints_of(self: &Self, table: ObjectId) -> SqlResult<Vec<ObjectMeta>>` - The constraint objects of `table` — its `FOREIGN KEY`, `CHECK` and `DEFAULT` — by
- `fn resolve_constraint(self: &Self, database: DbId, schema: &str, name: &str) -> SqlResult<Option<ObjectMeta>>` - The constraint of the database `database` written `schema.name`, `None` when the name


## Methods of `catalog::Catalog`

### `catalog::Catalog::alter_table`

*Function*

Applies `change` to `table` and returns the table as it now stands.

## Errors

For now, on each call: the stub `not_implemented` of `table.rs`; `ALTER TABLE` is
not implemented yet.

```rust
fn alter_table(self: &Self, txn: &TxnHandle, table_id: ObjectId, change: &AlterTable) -> SqlResult<TableMeta>
```



### `catalog::Catalog::bootstrap`

*Function*

Opens the catalogue of `storage`, creating the system databases, their schemas and
the internal tables when they are not there yet.

Idempotent: a second call on the same storage finds what the first one created and
creates nothing (integration test `bootstrap_is_idempotent`, `tests/bootstrap.rs`).
What a first start writes is laid out in `bootstrap.rs`.

## Errors

[`InternalError`] when a call to `storage` or to the transaction manager fails; the
message starts with `bootstrap:` and keeps the text of the underlying error.

```rust
fn bootstrap(storage: Arc<dyn Storage>, txn: Arc<TransactionManager>) -> Result<Self, InternalError>
```



### `catalog::Catalog::create_index`

*Function*

Creates the index described by `def` and returns what was stored.

## Errors

The errors of `index.rs`: 1913 for a name already taken on the table, among others;
the stub `not_implemented` for a `CLUSTERED` index.

```rust
fn create_index(self: &Self, txn: &TxnHandle, def: &IndexDef) -> SqlResult<IndexMeta>
```



### `catalog::Catalog::create_table`

*Function*

Creates the table described by `def` and returns what was stored.

## Errors

The errors of `table.rs`, `index.rs` and `constraints.rs`: 2714 for a name already
taken, among others.

```rust
fn create_table(self: &Self, txn: &TxnHandle, def: &TableDef) -> SqlResult<TableMeta>
```



### `catalog::Catalog::next_identity`

*Function*

Hands out the next `IDENTITY` value of `table`.

Outside the transaction, as in SQL Server: a rolled-back `INSERT` leaves its value
consumed. How `identity.rs` does it, and what it does not cover: the module
documentation of that file.

## Errors

The errors of `identity.rs`: an internal bug for a table this catalogue does not
hold, or holds without an `IDENTITY` column; the error of a `storage` or `txn` call
otherwise.

```rust
fn next_identity(self: &Self, txn: &TxnHandle, table_id: ObjectId) -> SqlResult<Decimal>
```



### `catalog::Catalog::referencing_foreign_keys`

*Function*

The foreign keys that point at `table`, by increasing child [`ObjectId`].

A table no foreign key points at answers an empty vector, and a foreign key of the
table pointing at itself is in the answer — `drop_table` is what leaves that one out,
SQL Server accepting the `DROP` of a self-referencing table (module documentation;
`tests/constraints.rs`, `referencing_foreign_keys_lists_the_child`).

On [`Catalog`] and not on [`CatalogSnapshot`](crate::CatalogSnapshot): the fields of
that type are private to `snapshot.rs`, so a block written here cannot read the
tables it holds.

## Errors

The error of the `storage` calls [`table::refresh`] makes.

```rust
fn referencing_foreign_keys(self: &Self, table: ObjectId) -> SqlResult<Vec<ReferencingForeignKey>>
```



### `catalog::Catalog::set_database_option`

*Function*

Switches `option` on or off for the database `db`, inside `txn`.

The row of the catalogue is rewritten as an ordinary versioned row, so the switch is
visible to `txn` at once, to the others at the commit, and undone by a rollback
without a compensating action (unit tests `set_database_option_changes_the_snapshot_view`
and `set_database_option_rolls_back`). A [`CatalogSnapshot`](crate::CatalogSnapshot)
is rebuilt from the rows at each [`Catalog::snapshot`] call (`snapshot.rs`), so the
write is what a later reader sees; the catalogue holds no cached copy of a
[`DatabaseMeta`](crate::DatabaseMeta) to invalidate.

Binding `ALTER DATABASE … SET`, executing it and making the options effective belong
to other crates: this method writes the flag and nothing else.

## Errors

[`InternalError::Bug`] when no row of the catalogue visible to `txn` carries `db` —
the caller resolved a database the catalogue does not hold — and the error of a
`storage` call otherwise.

```rust
fn set_database_option(self: &Self, txn: &TxnHandle, db: DbId, option: DatabaseOption, on: bool) -> SqlResult<()>
```



### `catalog::Catalog::snapshot`

*Function*

The catalogue as `txn` sees it: the rows its snapshot makes visible.

```rust
fn snapshot(self: &Self, txn: &TxnHandle) -> CatalogSnapshot
```


## Module `constraints`

### `constraints::ReferencingForeignKey`

*Struct*

One foreign key that points at a table: what
[`Catalog::referencing_foreign_keys`] answers.

The executor reads it for a `DELETE`, to find the rows a child table holds for the row
being deleted; `drop_table` reads it to refuse 3726 (`tests/constraints.rs`,
`referencing_foreign_keys_lists_the_child`, `drop_table_referenced_is_3726`).

**Fields:**
- `table: crate::ids::ObjectId` - Table that carries the foreign key — the child.
- `constraint: crate::ids::ObjectId` - The constraint object, whose name is read through
- `columns: Vec<crate::ids::ColumnId>` - Columns of the child, in the order they were declared.
- `referenced_columns: Vec<crate::ids::ColumnId>` - Columns of the referenced table, in the same order.
- `on_delete: crate::def::RefAction` - `ON DELETE` action as declared. Stored and not applied (module documentation).
- `on_update: crate::def::RefAction` - `ON UPDATE` action as declared, under the same rule.


## Module `def`

### `def::AlterTable`

*Enum*

What [`Catalog::alter_table`](crate::Catalog::alter_table) is asked to do.

One variant per call: a statement that lists several changes is split by the binder.

**Variants:**
- `AddColumn{ column: Box<ColumnDef>, default_name: Option<String> }` - `ADD` a column with the same fields as [`ColumnDef`].
- `AddColumns{ columns: Vec<(Box<ColumnDef>, Option<String>)> }` - `ADD a …, b …, …`: several columns added by the same statement, each with the same
- `DropColumn{ name: String }` - `DROP COLUMN`.
- `AddConstraint{ constraint: Box<ConstraintDef> }` - `ADD CONSTRAINT` with the same shapes as [`ConstraintDef`].
- `DropConstraint{ name: String }` - `DROP CONSTRAINT`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> AlterTable`
- **PartialEq**
  - `fn eq(self: &Self, other: &AlterTable) -> bool`



### `def::ColumnDef`

*Struct*

A column of a [`TableDef`]. The catalogue answers with a
[`ColumnMeta`](crate::ColumnMeta), which adds the identifier and the position.

Distinct from the column of a parsed statement: this one holds a resolved [`TypeInfo`] and
the stored text of its expressions.

**Fields:**
- `name: String` - Name of the column.
- `ty: vauban_types::TypeInfo` - Type, nullability and collation of the column.
- `default: Option<String>` - Stored text of its `DEFAULT`, `((0))` for `DEFAULT 0`, `None` when the column has no
- `identity: Option<crate::meta::IdentitySpec>` - `IDENTITY` property, `None` for a column declared without the clause. A bare
- `computed: Option<String>` - Stored text of the expression of a computed column, `([a]+(1))` for `AS a + 1`, `None`

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnDef`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnDef) -> bool`



### `def::ConstraintDef`

*Enum*

A constraint of a [`TableDef`].

`name` is `None` when the statement did not name the constraint: SQL Server then
generates one, and the code that creates the constraint decides the generated text.

**Variants:**
- `PrimaryKey{ name: Option<String>, columns: Vec<SortedColumn>, clustered: bool }` - `PRIMARY KEY`.
- `Unique{ name: Option<String>, columns: Vec<SortedColumn>, clustered: bool }` - `UNIQUE`.
- `ForeignKey{ name: Option<String>, columns: Vec<String>, referenced: crate::meta::QualifiedName, referenced_columns: Vec<String>, on_delete: RefAction, on_update: RefAction }` - `FOREIGN KEY`.
- `Check{ name: Option<String>, expr: String }` - `CHECK`.
- `Default{ name: Option<String>, column: String, expr: String }` - `DEFAULT`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ConstraintDef`
- **PartialEq**
  - `fn eq(self: &Self, other: &ConstraintDef) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `def::IndexDef`

*Struct*

The index [`Catalog::create_index`](crate::Catalog::create_index) is asked to create.

**Fields:**
- `table: crate::ids::ObjectId` - Table the index is built on.
- `name: String` - Name of the index.
- `columns: Vec<SortedColumn>` - Key columns, in key order.
- `unique: bool` - `true` for `UNIQUE`.
- `clustered: bool` - `true` for `CLUSTERED`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> IndexDef`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexDef) -> bool`



### `def::RefAction`

*Enum*

The action of a `FOREIGN KEY` on `DELETE` or `UPDATE` of the row it points at.

**Variants:**
- `NoAction` - `NO ACTION`, the action of a clause left out.
- `Cascade` - `CASCADE`.
- `SetNull` - `SET NULL`.
- `SetDefault` - `SET DEFAULT`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &RefAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> RefAction`



### `def::SortedColumn`

*Struct*

A key column named by its name, as a `CREATE` statement writes it.

The catalogue turns it into a [`KeyColumn`] — a position in the row — once it knows the
columns of the table.

**Fields:**
- `column: String` - Name of the column.
- `descending: bool` - `true` for `DESC`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SortedColumn) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SortedColumn`



### `def::TableDef`

*Struct*

The table [`Catalog::create_table`](crate::Catalog::create_table) is asked to create.

**Fields:**
- `name: crate::meta::QualifiedName` - Three-part name of the table.
- `columns: Vec<ColumnDef>` - Columns, in the order they were declared.
- `constraints: Vec<ConstraintDef>` - Constraints declared on the table, column constraints included.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TableDef`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableDef) -> bool`


## Module `ids`

### `ids::ColumnId`

*Struct*

Identifier of a column within its table, as published by `sys.columns.column_id`.

An `int` in SQL Server, so an `i32`. It is not the position of the column in a
[`Row`](vauban_storage::Row): a dropped column leaves a hole in the identifiers, not in
the row, which is why [`ColumnMeta`](crate::ColumnMeta) carries `ordinal` as well.

**Tuple Struct**: `(i32)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name (`ColumnId(7)` gives `7`).
- **Ord**
  - `fn cmp(self: &Self, other: &ColumnId) -> $crate::cmp::Ordering`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ColumnId`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &ColumnId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ids::ObjectId`

*Struct*

Identifier of a catalogue object — table, view, constraint, index as an object — unique
within its database, as published by `sys.objects.object_id`.

An `int` in SQL Server, so an `i32` here and not a
[`TableId`](vauban_storage::TableId): the two count different things and a table has one
of each. Negative values are what SQL Server uses for its own internal objects; nothing
in this crate assigns one yet.

**Tuple Struct**: `(i32)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name (`ObjectId(7)` gives `7`),
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &ObjectId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &ObjectId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ObjectId`
- **Ord**
  - `fn cmp(self: &Self, other: &ObjectId) -> $crate::cmp::Ordering`


## Module `meta`

### `meta::ColumnMeta`

*Struct*

A column of a [`TableMeta`].

**Fields:**
- `id: crate::ids::ColumnId` - Identifier of the column within its table (`sys.columns.column_id`).
- `name: String` - Name of the column.
- `ty: vauban_types::TypeInfo` - Type, nullability and collation of the column.
- `ordinal: u16` - Position of the column in the [`Row`](vauban_storage::Row) of `storage`, from `0`.
- `default: Option<String>` - Stored text of the `DEFAULT` constraint of the column, the text
- `identity: Option<IdentitySpec>` - `IDENTITY` property of the column, `None` for a column declared without the clause.
- `computed: Option<String>` - Stored text of the expression of a computed column, the text

**Methods:**

- `fn computed_text(self: &Self) -> Option<String>` - The stored text of the expression of a computed column, `None` for a stored column:
- `fn default_text(self: &Self) -> Option<String>` - The stored text of the `DEFAULT` of the column, `None` for a column without one: the text

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnMeta) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnMeta`



### `meta::ConstraintMeta`

*Enum*

A constraint declared on a table.

The variants carry what the constraint *does*; its **name** is in the [`ObjectMeta`] of
kind [`ObjectKind::Constraint`] that the catalogue stores beside it, one lookup table
answering `OBJECT_NAME` for a table as for a constraint. The `FOREIGN KEY`, `CHECK` and
`DEFAULT` variants carry the identifier of that object, so that a reader of a
[`ConstraintMeta::ForeignKey`] reaches the object without a search
(`tests/constraints.rs`, `named_constraints_become_objects`); a `PRIMARY KEY` and a
`UNIQUE` are named by their index.

**Variants:**
- `PrimaryKey(vauban_storage::IndexId)` - `PRIMARY KEY`, backed by the index of this identifier.
- `Unique(vauban_storage::IndexId)` - `UNIQUE`, backed by the index of this identifier.
- `ForeignKey{ constraint: crate::ids::ObjectId, system_named: bool, columns: Vec<crate::ids::ColumnId>, referenced_table: crate::ids::ObjectId, referenced_columns: Vec<crate::ids::ColumnId>, referenced_index: vauban_storage::IndexId, on_delete: crate::def::RefAction, on_update: crate::def::RefAction }` - `FOREIGN KEY`.
- `Check{ constraint: crate::ids::ObjectId, system_named: bool, definition: String }` - `CHECK`.
- `Default{ constraint: crate::ids::ObjectId, system_named: bool, column: crate::ids::ColumnId, definition: String }` - `DEFAULT`.

**Methods:**

- `fn expression_text(self: &Self) -> Option<String>` - The stored text of the expression of a `CHECK` or of a `DEFAULT`, `None` for the

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ConstraintMeta`
- **PartialEq**
  - `fn eq(self: &Self, other: &ConstraintMeta) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::DatabaseMeta`

*Struct*

A database, as `sys.databases` publishes it.

**Fields:**
- `id: vauban_storage::DbId` - Identifier handed out by
- `name: String` - Name of the database, with the case it was created with.
- `collation: vauban_types::Collation` - Collation of the database, which the objects it holds inherit.
- `read_committed_snapshot: bool` - `READ_COMMITTED_SNAPSHOT`, published as `sys.databases.is_read_committed_snapshot_on`:
- `snapshot_isolation: SnapshotIsolationState` - `ALLOW_SNAPSHOT_ISOLATION`, published as `sys.databases.snapshot_isolation_state` and

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DatabaseMeta`
- **PartialEq**
  - `fn eq(self: &Self, other: &DatabaseMeta) -> bool`



### `meta::DatabaseOption`

*Enum*

A database option [`Catalog::set_database_option`](crate::Catalog::set_database_option)
switches. The other options of `ALTER DATABASE … SET` are not stored.

**Variants:**
- `ReadCommittedSnapshot` - `READ_COMMITTED_SNAPSHOT`, stored in [`DatabaseMeta::read_committed_snapshot`].
- `AllowSnapshotIsolation` - `ALLOW_SNAPSHOT_ISOLATION`, stored in [`DatabaseMeta::snapshot_isolation`] as

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &DatabaseOption) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DatabaseOption`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::IdentitySpec`

*Struct*

The `IDENTITY(seed, increment)` property of a column.

A bare `IDENTITY` means `IDENTITY(1, 1)`, which is what [`IdentitySpec::default`]
builds. Both parts are `i64`, which holds the integer types (`tinyint`, `smallint`,
`int`, `bigint`), `bigint` being the widest of those four; an `IDENTITY` on a
`decimal(38, 0)` column, whose seed can exceed `i64`, is not served. The value handed to
a row is a [`Decimal`](vauban_types::Decimal).

**Fields:**
- `seed: i64` - First value handed out.
- `increment: i64` - Added to the last value handed out to get the next one.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> Self` - `IDENTITY(1, 1)`, the property of a bare `IDENTITY`.
- **PartialEq**
  - `fn eq(self: &Self, other: &IdentitySpec) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> IdentitySpec`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::IndexMeta`

*Struct*

An index, as `sys.indexes` publishes it.

**Fields:**
- `id: vauban_storage::IndexId` - Identifier handed out by
- `name: String` - Name of the index.
- `unique: bool` - `true` when two live rows may not share a key.
- `clustered: bool` - `true` when the index carries the clustered key of its table.
- `primary_key: bool` - `true` when the index backs a `PRIMARY KEY` constraint.
- `columns: Vec<vauban_storage::KeyColumn>` - Key columns, in key order, numbered as `storage` numbers them (position in the row).

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> IndexMeta`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexMeta) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::ObjectKind`

*Enum*

What kind of object an [`ObjectMeta`] describes.

The four variants are the ones the catalogue needs to tell apart to answer
`sys.objects`, `sys.tables`, `sys.views`, `sys.indexes` and the constraint views.
Procedures, functions and triggers are not stored yet.

**Variants:**
- `Table` - A user or system table, `type` `U` or `S` in `sys.objects`.
- `View` - A view, `type` `V`.
- `Constraint` - A constraint: `PK`, `UQ`, `F`, `C` or `D` in `sys.objects`.
- `Index` - An index. Not a row of `sys.objects` in SQL Server; the catalogue gives it an

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ObjectKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ObjectKind`



### `meta::ObjectMeta`

*Struct*

A named object of the catalogue — table, view, constraint, index: the row behind
`sys.objects` and
the result of [`CatalogSnapshot::resolve_object`](crate::CatalogSnapshot::resolve_object).

The name of a constraint or of an index lives here, not in
[`ConstraintMeta`] or [`IndexMeta`]: a name is a property of the object, and one lookup
table answers `OBJECT_NAME` for a table as for a constraint.

**Fields:**
- `id: crate::ids::ObjectId` - Identifier of the object, unique within its database.
- `kind: ObjectKind` - Kind of object, which says which other `*Meta` describes it further.
- `name: QualifiedName` - Three-part name of the object.
- `database: vauban_storage::DbId` - Database the object belongs to, as `storage` numbers them.
- `parent: Option<crate::ids::ObjectId>` - Containing object for a constraint or an index — its table — `None` for a table or a
- `definition: Option<String>` - T-SQL text of a [`ObjectKind::View`], read by

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ObjectMeta`
- **PartialEq**
  - `fn eq(self: &Self, other: &ObjectMeta) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::QualifiedName`

*Struct*

A name as a client wrote it, in three parts, database included.

The parts are stored with the case they were given; comparison is the business of the
resolution in `snapshot.rs`, which uses the collation of the database.

**Fields:**
- `database: String` - Database part, `master` in `master.sys.objects`.
- `schema: String` - Schema part, `sys` in `master.sys.objects`.
- `name: String` - Object part, `objects` in `master.sys.objects`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> QualifiedName`
- **PartialEq**
  - `fn eq(self: &Self, other: &QualifiedName) -> bool`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `meta::SnapshotIsolationState`

*Enum*

The state of `ALLOW_SNAPSHOT_ISOLATION` of a database: the pair `sys.databases` publishes
as `snapshot_isolation_state` (`tinyint`) and `snapshot_isolation_state_desc`
(`nvarchar(60)`).

[`Self::Off`] 0 / `OFF` is what a fresh database shows, [`Self::On`] 1 / `ON` what it
shows after `ALTER DATABASE … SET ALLOW_SNAPSHOT_ISOLATION ON` (unit test
`snapshot_isolation_state_desc_has_four_labels` in `database.rs`).

[`Self::InTransitionToOn`] 2 and [`Self::InTransitionToOff`] 3 are the states a database
shows while a switch waits for the transactions another session holds open. The catalogue
represents them and does not produce them.

**Variants:**
- `Off` - 0, `OFF`: the database refuses `SET TRANSACTION ISOLATION LEVEL SNAPSHOT`.
- `On` - 1, `ON`: the database keeps the versions a snapshot transaction reads.
- `InTransitionToOn` - 2, `IN_TRANSITION_TO_ON`: a switch to `ON` waits for the open transactions.
- `InTransitionToOff` - 3, `IN_TRANSITION_TO_OFF`: a switch to `OFF` waits for them.

**Methods:**

- `fn state(self: Self) -> u8` - The number `sys.databases.snapshot_isolation_state` carries for this state.
- `fn desc(self: Self) -> &'static str` - The text `sys.databases.snapshot_isolation_state_desc` carries for this state.
- `fn from_state(state: u8) -> Option<Self>` - The state a stored `snapshot_isolation_state` names, `None` for a number outside the

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SnapshotIsolationState) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SnapshotIsolationState`



### `meta::TableMeta`

*Struct*

A table, with its columns and its constraints.

**Fields:**
- `id: crate::ids::ObjectId` - Identifier of the table as an object (`sys.tables.object_id`).
- `storage_id: vauban_storage::TableId` - Identifier of the table in `storage`. The two are distinct: `alter_table` builds a
- `database: vauban_storage::DbId` - Database the table lives in.
- `schema: String` - Schema part of its name.
- `name: String` - Object part of its name.
- `columns: Vec<ColumnMeta>` - Columns, in the order of the [`Row`](vauban_storage::Row) of `storage`.
- `clustered: Option<vauban_storage::IndexId>` - Index built on the clustered key, when the table has one. `storage` does not treat a
- `constraints: Vec<ConstraintMeta>` - Constraints declared on the table.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TableMeta`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableMeta) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `meta::SnapshotIsolationState`

### `meta::SnapshotIsolationState::state`

*Function*

The number `sys.databases.snapshot_isolation_state` carries for this state.

```rust
fn state(self: Self) -> u8
```


## Module `snapshot`

### `snapshot::CatalogSnapshot`

*Struct*

The catalogue as it stands for one transaction: the databases, objects and tables its
snapshot makes visible.

Handed out by [`Catalog::snapshot`]. Binder and planner read a snapshot, they do not read
the [`Catalog`]: two statements of the same transaction see the same catalogue, and a
`CREATE DATABASE` of another transaction does not appear in the middle of a statement.

The rows are copied in when the snapshot is built, so its answers do not change under its
reader. A snapshot built without a transaction — [`CatalogSnapshot::default`], which
`binder` uses in its tests — holds no row and its six methods answer `None` or an empty
slice (unit test `an_empty_snapshot_resolves_nothing`).

**Methods:**

- `fn database(self: &Self, name: &str) -> Option<&DatabaseMeta>` - The database named `name`, `None` when the name matches no database.
- `fn database_by_id(self: &Self, id: vauban_storage::DbId) -> Option<&DatabaseMeta>` - The database of identifier `id`, `None` when this snapshot holds no such database.
- `fn schema_name(self: &Self, schema_id: i32) -> Option<String>` - The name of the schema of identifier `schema_id`, `None` when no schema carries that
- `fn resolve_object(self: &Self, db: &str, schema: Option<&str>, name: &str, default_schema: &str) -> Option<&ObjectMeta>` - The object named by one to three parts, `None` when the name resolves to nothing.
- `fn take_resolved_tables(self: &Self, with_foreign_keys: bool) -> Vec<TableId>` - The storage tables the name resolutions made through this snapshot reached since the
- `fn table(self: &Self, id: ObjectId) -> Option<&crate::meta::TableMeta>` - The table of identifier `id`, `None` when `id` is not a table of this snapshot.
- `fn table_by_storage(self: &Self, storage_id: vauban_storage::TableId) -> Option<&TableMeta>` - The table whose storage identifier is `storage_id`, `None` when no table of this
- `fn is_internal_table(self: &Self, storage_id: TableId) -> bool` - Whether the table whose storage identifier is `storage_id` is one of the internal
- `fn view_definition(self: &Self, id: ObjectId) -> Option<&str>` - The T-SQL text of the view of identifier `id`, `None` when `id` is not a view.
- `fn indexes_of(self: &Self, table: ObjectId) -> &[IndexMeta]` - The indexes of the table of identifier `table`, by increasing
- `fn object_name(self: &Self, id: ObjectId) -> Option<QualifiedName>` - The three-part name of the object of identifier `id`, `None` when `id` names nothing.
- `fn constraint_name(self: &Self, id: ObjectId) -> Option<QualifiedName>` - The three-part name of the `FOREIGN KEY`, `CHECK` or `DEFAULT` constraint of
- `fn tables(self: &Self) -> impl Trait` - The tables of this snapshot, of each database, by increasing [`ObjectId`].

**Trait Implementations:**

- **Default**
  - `fn default() -> CatalogSnapshot`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `snapshot::CatalogSnapshot`

### `snapshot::CatalogSnapshot::indexes_of`

*Function*

The indexes of the table of identifier `table`, by increasing
[`IndexId`](vauban_storage::IndexId).

An empty slice for a table this snapshot holds that carries no index, for an
identifier it does not hold and for an empty snapshot (`tests/snapshot.rs`,
`indexes_of_an_unknown_table_is_empty`; unit test
`an_empty_snapshot_resolves_nothing`).

The index a `PRIMARY KEY` or a `UNIQUE` constraint is backed by is one of them, with
`unique` set; for a clustered `PRIMARY KEY` its identifier is the one
[`TableMeta::clustered`] carries, which is how a reader goes from the table to the
metadata of its key (`tests/snapshot.rs`,
`indexes_of_a_table_with_a_primary_key_has_its_index`,
`indexes_of_after_create_index_has_two`).

The [`IndexMeta`] are copied in when the snapshot is built, from the `IndexStore` of
`index.rs` refreshed against `storage` and kept to the indexes the transaction sees
(module documentation), so a snapshot keeps the answer it was built with. Two shapes
that rule decides:

- an index whose `DROP INDEX` is deferred to the `COMMIT` is out of a snapshot of the
  transaction that asked for the drop, and in the snapshot of another one, while
  `storage` still holds the index. A `ROLLBACK` puts it back, and a snapshot built
  afterwards carries the index again (`tests/snapshot.rs`,
  `a_dropped_index_leaves_the_snapshot_after_commit`,
  `a_rolled_back_drop_index_is_in_the_snapshot_again`);
- an index follows its table: a table out of the snapshot answers here with an empty
  slice, the indexes being read under the tables `TableStore::visible` gives
  (`tests/snapshot.rs`, `the_indexes_of_a_dropped_table_leave_with_it`).

```rust
fn indexes_of(self: &Self, table: ObjectId) -> &[IndexMeta]
```



### `snapshot::CatalogSnapshot::resolve_object`

*Function*

The object named by one to three parts, `None` when the name resolves to nothing.

`schema` is the schema the client wrote, `default_schema` the one of its session,
used when `schema` is `None`. There is no second try: an object of `dbo` is not found
under a session whose default schema is another one (`tests/snapshot.rs`,
`resolve_unqualified_uses_default_schema`). A session gets `dbo`.

The fourth part of a four-part name — the linked server — is no parameter here: the
binder answers it (`binder/catalog_view.rs`, which resolves a name whose `server` is
set to nothing).

Schema and object are compared under the collation of the database `db` names, which
folds the case of the characters CP1252 carries and leaves the others alone (module
documentation).

Two entries can match one written name — `t` and `t  `, `Été` and `été`, which
`table.rs` keeps apart and the collation reads as one name: the object of the
smallest [`ObjectId`] is the one answered, which is the one created first
(`tests/snapshot.rs`, `two_tables_the_collation_reads_as_one_name_resolve_to_the_smallest_id`).

A **system view** is looked up first, and from whichever database `db` names: the
entries of `views/` belong to no one database, so `sys.tables` resolves to the same
[`ObjectMeta`] read from `master` and from a user database, as SQL Server answers the
same `object_id` for both (module documentation; `tests/snapshot.rs`,
`a_system_view_is_visible_from_a_user_database`). The objects of the database are read
next, so a user table whose schema is not `sys` keeps its own identifier
(`tests/snapshot.rs`, `a_user_table_named_like_a_system_view_does_not_shadow_it`).

A user table it reaches, the storage table of a name it does not find that another
open transaction has created or dropped, and, for a view of [`TABLE_LISTING_VIEWS`],
the tables and pending names of the database `db` names, are kept for
[`CatalogSnapshot::take_resolved_tables`] (section "What a binding waits for").

```rust
fn resolve_object(self: &Self, db: &str, schema: Option<&str>, name: &str, default_schema: &str) -> Option<&ObjectMeta>
```



### `snapshot::CatalogSnapshot::take_resolved_tables`

*Function*

The storage tables the name resolutions made through this snapshot reached since the
last call, each once, in the order they were first reached; the record is emptied.

A user table [`CatalogSnapshot::resolve_object`] found counts with the storage table
of the version this snapshot holds; a name it did not find counts with the storage
table of each table of that name another open transaction has created or dropped
without committing. A view of [`TABLE_LISTING_VIEWS`] counts with each table of the
database it was read from and each name pending there; another system view and an
internal table of `master` do not count.
With `with_foreign_keys`, a table found also brings the tables its `FOREIGN KEY`
constraints reference and the tables whose `FOREIGN KEY` references it, the ones a
write of its rows checks (`tests/snapshot.rs`,
`the_resolved_tables_are_the_user_tables_a_name_reached`,
`a_name_another_transaction_creates_is_pending`).

```rust
fn take_resolved_tables(self: &Self, with_foreign_keys: bool) -> Vec<TableId>
```



### `snapshot::CatalogSnapshot::view_definition`

*Function*

The T-SQL text of the view of identifier `id`, `None` when `id` is not a view.

The text is the one the file of `views/` that describes the view wrote — a `SELECT`
over the internal table the view reads, which the binder expands in place of the name
(`tests/snapshot.rs`, `sys_tables_resolves_to_a_view_with_its_definition`).

`None` for a table, which carries no definition (`tests/snapshot.rs`,
`a_resolved_table_carries_its_columns`), and for an identifier this snapshot does not
hold (unit test `an_empty_snapshot_resolves_nothing`). The views of a snapshot are the
system views of `views/`; `CREATE VIEW` is not implemented yet.

```rust
fn view_definition(self: &Self, id: ObjectId) -> Option<&str>
```


## Module `views::dm_exec::live`

### `views::dm_exec::live::LiveConnection`

*Struct*

What [`CONNECTIONS_TABLE`] publishes about the connection of one session.

**Fields:**
- `client_net_address: String` - `client_net_address`.
- `client_tcp_port: i32` - `client_tcp_port`.
- `protocol_version: i32` - `protocol_version`: the TDS version the client announced.
- `encrypt_option: String` - `encrypt_option`: `TRUE` or `FALSE`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> LiveConnection`
- **PartialEq**
  - `fn eq(self: &Self, other: &LiveConnection) -> bool`



### `views::dm_exec::live::LiveSession`

*Struct*

What [`SESSIONS_TABLE`] publishes about one session.

**Fields:**
- `session_id: i16` - `session_id`: the SPID of the connection.
- `login_name: String` - `login_name`.
- `host_name: String` - `host_name`: the workstation the client named in its login.
- `program_name: String` - `program_name`: the application the client named in its login.
- `database_name: String` - The name of the current database, kept so that a caller can tell whether
- `database_id: i32` - `database_id`: the identifier of the current database.
- `login_time: vauban_types::DateTime` - `login_time`.
- `last_request_time: vauban_types::DateTime` - `last_request_time`: the start or the end of the latest request.
- `status: &'static str` - `status`: `running` while a request executes, `sleeping` between requests.
- `last_sql_text_len: i32` - `last_sql_text_len`: the length of the text of the latest batch or RPC.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> LiveSession`
- **PartialEq**
  - `fn eq(self: &Self, other: &LiveSession) -> bool`



### `views::dm_exec::live::LiveSessions`

*Struct*

The sessions currently connected, keyed by SPID.

Shared by the sessions of the engine through the [`Catalog`] they hold.

**Methods:**

- `fn register(self: &Self, session: LiveSession, connection: LiveConnection)` - Adds `session` and its `connection`, replacing an entry of the same SPID.
- `fn update<impl FnOnce(&mut LiveSession)>(self: &Self, spid: i16, change: impl Trait)` - Changes the entry of `spid` through `change`; does nothing when `spid` is not
- `fn get(self: &Self, spid: i16) -> Option<LiveSession>` - The entry of `spid`, `None` when it is not registered.
- `fn unregister(self: &Self, spid: i16)` - Removes the entry of `spid`.
- `fn clear(self: &Self)` - Removes every entry (`views::dm_exec::live::tests::clear_empties_the_map`).
- `fn len(self: &Self) -> usize` - The number of registered sessions.
- `fn is_empty(self: &Self) -> bool` - Whether no session is registered.

**Trait Implementations:**

- **Default**
  - `fn default() -> LiveSessions`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `views::sys_extra`

### `views::sys_extra::DatabaseFileFacts`

*Struct*

What `sys.database_files` publishes about one file: `file_id`, `type` (`0` data, `1` log) and
`is_read_only`.

**Fields:**
- `file_id: i32` - `file_id`: `1` for the data file, `2` for the log file.
- `file_type: u8` - `type`: `0` for `ROWS`, `1` for `LOG`.
- `is_read_only: bool` - `is_read_only`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &DatabaseFileFacts) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DatabaseFileFacts`



### `views::sys_extra::database_file_facts`

*Function*

The file of logical name `file` that `sys.database_files` publishes in `database`, `None`
for a database whose files it does not publish or a name it does not carry. Both names
compare under the default collation (integration test
`database_file_facts_are_those_of_the_published_rows`).

```rust
fn database_file_facts(database: &str, file: &str) -> Option<DatabaseFileFacts>
```


## Module `views::sys_principals`

### `views::sys_principals::server_principal_sid`

*Function*

The `sid` `sys.server_principals` publishes for the login or server role `name`, `None` for a
name it does not publish.

Read from the rows the bootstrap writes in [`PRINCIPALS_TABLE`] for the server kind, the
rows the view shows. The name compares under the default collation: `SA` and `sa ` name
`sa`, ` sa` names nothing (integration test `server_principal_sid_reads_the_published_rows`).

```rust
fn server_principal_sid(name: &str) -> Option<Vec<u8>>
```
