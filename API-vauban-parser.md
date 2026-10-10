# vauban-parser

Crate `vauban-parser`: T-SQL lexer and parser producing a complete,
position-annotated AST.

The lexer and the parser are written by hand, with no dependency other than
`vauban-errors`. The grammar follows [MS-TSQL] and the public T-SQL reference. The
crate knows nothing about tables, types or sessions: `SELECT * FROM nowhere` parses,
and it is the binder that rejects it.

The AST is designed for V2 and V3 from the start: variants marked `(V2)` or `(V3)` in
their documentation are declared but produced by no V1 grammar rule, so that `binder`,
`planner` and `executor` never face a breaking type change.

# File plan

| File(s) | Contents |
|---|---|
| `span.rs`, `token.rs`, `keyword.rs`, `lexer.rs` | Positions, tokens, keywords, the lexer |
| `ast/*` | The tree, its `Drop` |
| `display/*` | Re-serialisation of the tree |
| `parser/mod.rs` | `ParseOptions`, the cursor, the nesting guard |
| `parser/stmt.rs`, `parser/flow.rs` | Statement dispatch, flow of control |
| `parser/expr.rs`, `parser/datatype.rs` | Expressions, data types |
| `parser/query.rs`, `parser/from.rs` | Queries, table references |
| `parser/dml.rs`, `parser/ddl_db.rs`, `parser/ddl_table.rs` | DML, database and table DDL |
| `syntax_error.rs` | Errors 102, 105 and 156 |
| `tests/corpus/` | Batches of common client libraries and tools |

## Contents

- [`ast::ddl`](#module-astddl)
- [`ast::expr`](#module-astexpr)
- [`ast::proc`](#module-astproc)
- [`ast::query`](#module-astquery)
- [`ast::stmt`](#module-aststmt)
- [`parser`](#module-parser)
- [`parser::parameters`](#module-parserparameters)
- [`span`](#module-span)
- [`span::Span`](#methods-of-spanspan)

## Module `ast::ddl`

### `ast::ddl::AlterDatabaseStatement`

*Struct*

`ALTER DATABASE d SET …`.

**Fields:**
- `name: crate::ast::expr::Ident` - The database name.
- `options: Vec<DatabaseOption>` - The options, in the shape used by `CREATE DATABASE`.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> AlterDatabaseStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &AlterDatabaseStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::AlterTableAction`

*Enum*

What an `ALTER TABLE` does.

**Variants:**
- `AddColumns{ columns: Vec<ColumnDef>, with_check: Option<ConstraintCheck> }` - `[WITH CHECK|WITH NOCHECK] ADD c int NOT NULL, d int`.
- `AddConstraints{ constraints: Vec<TableConstraint>, with_check: Option<ConstraintCheck> }` - `[WITH CHECK|WITH NOCHECK] ADD CONSTRAINT … `.
- `AddDefaults{ defaults: Vec<DefaultConstraint>, with_check: Option<ConstraintCheck> }` - `[WITH CHECK|WITH NOCHECK] ADD [CONSTRAINT df] DEFAULT expr FOR c, …`.
- `DropColumns{ names: Vec<crate::ast::expr::Ident>, if_exists: bool }` - `DROP COLUMN [IF EXISTS] c, d`.
- `DropConstraints{ names: Vec<crate::ast::expr::Ident>, if_exists: bool }` - `DROP CONSTRAINT [IF EXISTS] pk_t`.
- `AlterColumn(Box<ColumnDef>)` - `ALTER COLUMN c int NOT NULL`.
- `Check{ constraints: Vec<crate::ast::expr::Ident>, enable: bool, with_check: bool }` - `[WITH CHECK|WITH NOCHECK] CHECK|NOCHECK CONSTRAINT ALL|c1, c2`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> AlterTableAction`
- **PartialEq**
  - `fn eq(self: &Self, other: &AlterTableAction) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::AlterTableStatement`

*Struct*

`ALTER TABLE t <action>`.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The table name.
- `action: AlterTableAction` - What is altered.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> AlterTableStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &AlterTableStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::Clustering`

*Enum*

Whether an index or a key is clustered.

**Variants:**
- `Clustered` - `CLUSTERED`
- `NonClustered` - `NONCLUSTERED`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Clustering`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &Clustering) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::ColumnConstraint`

*Struct*

A constraint written inside a column definition.

**Fields:**
- `name: Option<crate::ast::expr::Ident>` - The `CONSTRAINT name` prefix, when written.
- `kind: ColumnConstraintKind` - What the constraint is.
- `storage: IndexStorage` - The `WITH (…)` options and the `ON …` placement that may follow a `PRIMARY KEY`
- `span: crate::span::Span` - Position of the constraint.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnConstraint`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnConstraint) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::ColumnConstraintKind`

*Enum*

The kinds of column-level constraint.

**Variants:**
- `Null` - `NULL`, which states that the column accepts null values.
- `NotNull` - `NOT NULL`.
- `Default(crate::ast::expr::Expr)` - `DEFAULT expr`.
- `PrimaryKey{ clustering: Option<Clustering>, order: Option<SortDirection> }` - `PRIMARY KEY [CLUSTERED|NONCLUSTERED] [ASC|DESC]`, its storage clauses in
- `Unique{ clustering: Option<Clustering>, order: Option<SortDirection> }` - `UNIQUE [CLUSTERED|NONCLUSTERED] [ASC|DESC]`, its storage clauses in
- `ForeignKey(ForeignKeyRef)` - `REFERENCES t (c)` with its optional actions.
- `Check{ expr: crate::ast::expr::Expr, not_for_replication: bool }` - `CHECK (expr)`.
- `RowGuidCol` - (V2) `ROWGUIDCOL`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnConstraintKind`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnConstraintKind) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::ColumnDef`

*Struct*

One column of a table definition.

`identity` is a **field**, not an entry of `constraints`: where `IDENTITY` sat among
the written constraints is therefore lost when re-serialising, and
`id int PRIMARY KEY IDENTITY(1,1)` comes back as `id int IDENTITY(1, 1) PRIMARY KEY`.
The AST stays equal, so the `parse` → `Display` → `parse` loop holds; the deviation is
is deliberate.

**Fields:**
- `name: crate::ast::expr::Ident` - The column name.
- `ty: crate::ast::expr::DataType` - The declared type.
- `collation: Option<String>` - The `COLLATE` name, when written.
- `constraints: Vec<ColumnConstraint>` - The column-level constraints, in the order they were written.
- `identity: Option<Identity>` - The `IDENTITY` property, when written.
- `computed: Option<crate::ast::expr::Expr>` - (V2) The expression of a computed column, `AS (expr)`.
- `span: crate::span::Span` - Position of the whole definition.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnDef`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnDef) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::ConstraintCheck`

*Enum*

The `WITH CHECK` or `WITH NOCHECK` written between the table name and `ADD` in an
`ALTER TABLE`.

**Variants:**
- `Check` - `WITH CHECK`
- `NoCheck` - `WITH NOCHECK`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ConstraintCheck) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ConstraintCheck`



### `ast::ddl::CreateDatabaseStatement`

*Struct*

`CREATE DATABASE d [options]`.

**Fields:**
- `name: crate::ast::expr::Ident` - The database name.
- `options: Vec<DatabaseOption>` - The options, kept as text pairs: the contents of `ON (NAME = …, FILENAME = …)` is
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &CreateDatabaseStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateDatabaseStatement`



### `ast::ddl::CreateIndexStatement`

*Struct*

`CREATE [UNIQUE] [CLUSTERED] INDEX ix ON t (c) [WITH (…)] [ON …]`.

**Fields:**
- `name: crate::ast::expr::Ident` - The index name.
- `table: crate::ast::expr::ObjectName` - The table it is created on.
- `columns: Vec<IndexColumn>` - The key columns.
- `unique: bool` - True for `UNIQUE`.
- `clustering: Option<Clustering>` - `CLUSTERED` or `NONCLUSTERED`, when written.
- `include: Vec<crate::ast::expr::Ident>` - (V2) The `INCLUDE (…)` columns.
- `where_: Option<crate::ast::expr::Expr>` - (V2) The `WHERE` predicate of a filtered index.
- `storage: IndexStorage` - The `WITH (…)` options and the `ON …` placement.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateIndexStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateIndexStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::CreateTableStatement`

*Struct*

`CREATE TABLE t (…) [ON …] [TEXTIMAGE_ON filegroup]`.

The `WITH (…)` table options that may follow are read and thrown away: they are not
index options and no field holds them.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The table name.
- `definition: TableDefinition` - The columns and constraints.
- `placement: Option<StoragePlacement>` - The `ON <filegroup>` or `ON <partition scheme> (<column>)`, when written.
- `textimage_on: Option<crate::ast::expr::Ident>` - The `TEXTIMAGE_ON <filegroup>`, when written.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateTableStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateTableStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::DatabaseOption`

*Struct*

One database option, as a name and an optional value, both kept as text.

**Fields:**
- `name: String` - The option name, as written.
- `value: Option<String>` - The value, as written, absent for a flag-like option.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> DatabaseOption`
- **PartialEq**
  - `fn eq(self: &Self, other: &DatabaseOption) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::DefaultConstraint`

*Struct*

`[CONSTRAINT name] DEFAULT expr FOR column`, the named default SSMS scripts as
`ALTER TABLE t ADD CONSTRAINT df DEFAULT ((0)) FOR [c]`.

An `ALTER TABLE … ADD` produces it and nothing else does: inside the body of a
`CREATE TABLE` or of a `DECLARE @t TABLE`, SQL Server 2022 refuses the form (102
near 'for'), asserted in `tests/ddl_table.rs` `default_constraint_in_table_body_refused`.
Hence a struct of its own rather than a variant of [`TableConstraintKind`].

**Fields:**
- `name: Option<crate::ast::expr::Ident>` - The `CONSTRAINT name` prefix, when written.
- `expr: crate::ast::expr::Expr` - The default value.
- `column: crate::ast::expr::Ident` - The column the default applies to.
- `span: crate::span::Span` - Position of the constraint.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DefaultConstraint`
- **PartialEq**
  - `fn eq(self: &Self, other: &DefaultConstraint) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::DropIndexStatement`

*Struct*

`DROP INDEX [IF EXISTS] ix ON t [WITH (…)]`.

**Fields:**
- `name: crate::ast::expr::Ident` - The index name.
- `table: crate::ast::expr::ObjectName` - The table it belongs to.
- `if_exists: bool` - True for `IF EXISTS`.
- `options: Vec<IndexOption>` - The `WITH (…)` options (`ONLINE = OFF`), empty when the clause is absent.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> DropIndexStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &DropIndexStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::ForeignKeyRef`

*Struct*

What a `FOREIGN KEY` points at.

**Fields:**
- `table: crate::ast::expr::ObjectName` - The referenced table.
- `columns: Vec<crate::ast::expr::Ident>` - The referenced columns, empty when the primary key is implied.
- `on_delete: Option<RefAction>` - The `ON DELETE` action.
- `on_update: Option<RefAction>` - The `ON UPDATE` action.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ForeignKeyRef`
- **PartialEq**
  - `fn eq(self: &Self, other: &ForeignKeyRef) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::Identity`

*Struct*

The `IDENTITY(seed, increment)` property of a column.

Both parts are absent when the user wrote a bare `IDENTITY`.

**Fields:**
- `seed: Option<i64>` - The seed.
- `increment: Option<i64>` - The increment.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Identity`
- **PartialEq**
  - `fn eq(self: &Self, other: &Identity) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::IndexColumn`

*Struct*

One column of an index or of a table-level key.

**Fields:**
- `name: crate::ast::expr::Ident` - The column name.
- `desc: bool` - True for `DESC`.
- `explicit_direction: bool` - True when `ASC` or `DESC` was written, so that `Display` restores it.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> IndexColumn`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexColumn) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::IndexOption`

*Struct*

One `name = value` entry of the `WITH (…)` list of a key constraint, a `CREATE INDEX`
or a `DROP INDEX`: `PAD_INDEX = OFF`, `FILLFACTOR = 80`, `DATA_COMPRESSION = PAGE`.

The list is **open**: the name is any regular identifier, and nothing here
says whether SQL Server knows it or whether the value fits it. What the engine does
with an option belongs to the catalog.

**Fields:**
- `name: String` - The option name, as written, not delimited (`[PAD_INDEX] = OFF` is a syntax error,
- `value: IndexOptionValue` - The value.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> IndexOption`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexOption) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::IndexOptionValue`

*Enum*

The value of an [`IndexOption`].

**Variants:**
- `On` - `ON`
- `Off` - `OFF`
- `Integer(String)` - An unsigned integer literal, kept as its source text (`80`).
- `Word(String)` - A bare word that is neither `ON` nor `OFF` (`PAGE`, `NONE`, `ROW`).

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> IndexOptionValue`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexOptionValue) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::IndexStorage`

*Struct*

The physical storage clauses of a key constraint or an index: its `WITH (…)` options
and its `ON …` placement, in that order, each written at most once.

**Fields:**
- `options: Vec<IndexOption>` - The `WITH (…)` options, empty when the clause is absent.
- `placement: Option<StoragePlacement>` - The `ON …` placement, when written.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> IndexStorage`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexStorage) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Default**
  - `fn default() -> IndexStorage`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::RefAction`

*Enum*

The action of an `ON DELETE` or `ON UPDATE` clause.

**Variants:**
- `NoAction` - `NO ACTION`
- `Cascade` - `CASCADE`
- `SetNull` - `SET NULL`
- `SetDefault` - `SET DEFAULT`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &RefAction) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> RefAction`



### `ast::ddl::SortDirection`

*Enum*

The direction written next to a key column of a column-level constraint.

`None` in the constraint means nothing was written, so `Display` writes nothing.

**Variants:**
- `Asc` - `ASC`
- `Desc` - `DESC`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SortDirection`
- **PartialEq**
  - `fn eq(self: &Self, other: &SortDirection) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::StoragePlacement`

*Struct*

The `ON <filegroup>` or `ON <partition scheme> (<column>)` of a table, a key
constraint or an index.

The name is an ordinary identifier: `ON [PRIMARY]` and `ON "default"` are delimited
names, a string (`ON 'PRIMARY'`) is read as a delimited name too, and the bare
`ON PRIMARY` is a syntax error (156), as SQL Server answers it
(`tests/ddl_table.rs` `filegroup_name_as_string`).

**Fields:**
- `name: crate::ast::expr::Ident` - The filegroup or partition scheme.
- `partition_column: Option<crate::ast::expr::Ident>` - The partitioning column, when the name is a partition scheme: `ON ps (a)`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> StoragePlacement`
- **PartialEq**
  - `fn eq(self: &Self, other: &StoragePlacement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::TableConstraint`

*Struct*

A constraint written at table level.

**Fields:**
- `name: Option<crate::ast::expr::Ident>` - The `CONSTRAINT name` prefix, when written.
- `kind: TableConstraintKind` - What the constraint is.
- `storage: IndexStorage` - The `WITH (…)` options and the `ON …` placement that may follow a `PRIMARY KEY`
- `span: crate::span::Span` - Position of the constraint.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TableConstraint`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableConstraint) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::ddl::TableConstraintKind`

*Enum*

The kinds of table-level constraint.

**Variants:**
- `PrimaryKey{ columns: Vec<IndexColumn>, clustering: Option<Clustering> }` - `PRIMARY KEY [CLUSTERED|NONCLUSTERED] (c1, c2 DESC)`, its storage clauses in
- `Unique{ columns: Vec<IndexColumn>, clustering: Option<Clustering> }` - `UNIQUE [CLUSTERED|NONCLUSTERED] (c1, c2 DESC)`, its storage clauses in
- `ForeignKey{ columns: Vec<crate::ast::expr::Ident>, reference: ForeignKeyRef }` - `FOREIGN KEY (c) REFERENCES t (c)`.
- `Check{ expr: crate::ast::expr::Expr, not_for_replication: bool }` - `CHECK (expr)`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TableConstraintKind`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableConstraintKind) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::ddl::TableDefinition`

*Struct*

The body of a table: its columns and its table-level constraints.

**Fields:**
- `columns: Vec<ColumnDef>` - The columns, in the order they were written.
- `constraints: Vec<TableConstraint>` - The table-level constraints.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TableDefinition) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TableDefinition`


## Module `ast::expr`

### `ast::expr::BinaryOp`

*Enum*

A binary operator.

`+` always parses to [`BinaryOp::Add`], even between strings: deciding between
addition and concatenation needs types, hence the binder. [`BinaryOp::Concat`] is
declared for that later use and is never produced by the parser.

**Variants:**
- `Add` - `+`
- `Sub` - `-`
- `Mul` - `*`
- `Div` - `/`
- `Mod` - `%`
- `BitAnd` - `&`
- `BitOr` - `|`
- `BitXor` - `^`
- `Concat` - String concatenation, decided by the binder, never produced by the parser.
- `Eq` - `=`
- `Ne` - `<>` and `!=`, which the parser does not distinguish.
- `Lt` - `<`
- `Le` - `<=`
- `Gt` - `>`
- `Ge` - `>=`
- `NotLt` - `!<`
- `NotGt` - `!>`
- `And` - `AND`
- `Or` - `OR`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> BinaryOp`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &BinaryOp) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::CaseArm`

*Struct*

One `WHEN … THEN …` arm of a `CASE`.

**Fields:**
- `when: Expr` - The `WHEN` part: a value for a simple `CASE`, a predicate for a searched one.
- `then: Expr` - The `THEN` part.

**Traits:** Eq

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CaseArm`
- **PartialEq**
  - `fn eq(self: &Self, other: &CaseArm) -> bool`



### `ast::expr::ColumnRef`

*Struct*

A reference to a column, with the parts written to its left.

**Fields:**
- `qualifier: Option<ObjectName>` - The parts left of the column name: `db.dbo.t.c` has qualifier `db.dbo.t`.
- `name: Ident` - The column name itself.
- `span: crate::span::Span` - Position of the whole reference.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ColumnRef`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnRef) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::DataType`

*Struct*

A data type as written, name plus arguments.

The parser does not normalise and does not resolve: turning a `DataType` into the
engine type it denotes is the binder's job, with the `types` crate. Multi-word names
(`double precision`, `character varying`) are kept as one name with single spaces; the
case is kept as typed.

**Fields:**
- `name: String` - The type name, as written.
- `args: Vec<TypeArg>` - The parenthesised arguments, in order.
- `span: crate::span::Span` - Position of the whole type.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DataType`
- **PartialEq**
  - `fn eq(self: &Self, other: &DataType) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::Expr`

*Enum*

An expression.

Parentheses the user wrote are kept as [`Expr::Nested`] so that `Display` re-serialises
them without adding or removing any: the `parse` → `Display` → `parse` loop depends on
it. Recursive fields are boxed, which keeps the variants small enough for clippy.

**Variants:**
- `Literal(Literal, crate::span::Span)` - A literal value.
- `Column(ColumnRef)` - A column reference.
- `Variable{ name: String, span: crate::span::Span }` - A local variable `@x` or a global one `@@x`.
- `Binary{ op: BinaryOp, op_span: crate::span::Span, left: Box<Expr>, right: Box<Expr>, span: crate::span::Span }` - A binary operation.
- `Unary{ op: UnaryOp, expr: Box<Expr>, span: crate::span::Span }` - A unary operation.
- `Nested(Box<Expr>, crate::span::Span)` - Parentheses written by the user, kept as such.
- `Function{ name: ObjectName, args: Vec<Expr>, star: bool, distinct: bool, over: Option<Box<Over>>, span: crate::span::Span }` - A function call, from `abs(@x)` to `count(distinct c) over (…)`.
- `Case{ operand: Option<Box<Expr>>, arms: Vec<CaseArm>, else_: Option<Box<Expr>>, span: crate::span::Span }` - A `CASE`, simple when `operand` is set, searched otherwise.
- `Cast{ expr: Box<Expr>, ty: DataType, try_: bool, span: crate::span::Span }` - `CAST(e AS t)` or `TRY_CAST(e AS t)`.
- `Convert{ ty: DataType, expr: Box<Expr>, style: Option<Box<Expr>>, try_: bool, span: crate::span::Span }` - `CONVERT(t, e [, style])` or `TRY_CONVERT(…)`.
- `IsNull{ expr: Box<Expr>, negated: bool, span: crate::span::Span }` - `e IS NULL` or `e IS NOT NULL`.
- `In{ expr: Box<Expr>, list: InList, negated: bool, span: crate::span::Span }` - `e IN (…)` or `e NOT IN (…)`.
- `Like{ expr: Box<Expr>, pattern: Box<Expr>, escape: Option<Box<Expr>>, negated: bool, span: crate::span::Span }` - `e LIKE p [ESCAPE c]`.
- `Between{ expr: Box<Expr>, low: Box<Expr>, high: Box<Expr>, negated: bool, span: crate::span::Span }` - `e BETWEEN low AND high`.
- `Exists(Box<crate::ast::query::SelectStatement>, crate::span::Span)` - `EXISTS (SELECT …)`.
- `Subquery(Box<crate::ast::query::SelectStatement>, crate::span::Span)` - A scalar subquery `(SELECT …)`.
- `Quantified{ expr: Box<Expr>, op: BinaryOp, quantifier: Quantifier, subquery: Box<crate::ast::query::SelectStatement>, span: crate::span::Span }` - `e > ALL (SELECT …)`, `e = ANY (SELECT …)`.
- `Collate{ expr: Box<Expr>, collation: String, collation_span: crate::span::Span, span: crate::span::Span }` - `e COLLATE Latin1_General_CI_AS`.
- `Assign{ target: String, value: Box<Expr>, span: crate::span::Span }` - `SELECT @x = e`: an assignment used as a select item.
- `NextValueFor{ sequence: ObjectName, over: Option<Box<Over>>, span: crate::span::Span }` - (V3) `NEXT VALUE FOR seq [OVER (…)]`.
- `InvalidNiladic{ spelling: String, diagnostic_token: String, diagnostic_number: u16, diagnostic_span: crate::span::Span, opening_span: Option<crate::span::Span>, span: crate::span::Span }` - An invalid niladic spelling whose diagnostic is deferred until binding.
- `Placeholder(crate::span::Span)` - (V2) The `?` parameter placeholder of ODBC. Never produced in V1.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Expr`
- **PartialEq**
  - `fn eq(self: &Self, other: &Expr) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Drop**
  - `fn drop(self: & mut Self)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::expr::FrameBound`

*Enum*

(V2) One bound of a window frame.

**Variants:**
- `UnboundedPreceding` - `UNBOUNDED PRECEDING`
- `Preceding(Box<Expr>)` - `<n> PRECEDING`
- `CurrentRow` - `CURRENT ROW`
- `Following(Box<Expr>)` - `<n> FOLLOWING`
- `UnboundedFollowing` - `UNBOUNDED FOLLOWING`

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> FrameBound`
- **PartialEq**
  - `fn eq(self: &Self, other: &FrameBound) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::FrameUnits`

*Enum*

(V2) The unit a window frame counts in.

**Variants:**
- `Rows` - `ROWS`
- `Range` - `RANGE`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &FrameUnits) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> FrameUnits`



### `ast::expr::Ident`

*Struct*

One part of a name, as the user wrote it.

The case is **kept as typed**: comparing names without regard to case is the binder's
job, never the parser's.

**Fields:**
- `value: String` - The text, **without** delimiters, with `]]` and `""` already unescaped.
- `quoted: bool` - True when the user wrote `[x]` or `"x"`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Ident`
- **PartialEq**
  - `fn eq(self: &Self, other: &Ident) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::expr::InList`

*Enum*

The right-hand side of an `IN` predicate.

**Variants:**
- `Exprs(Vec<Expr>)` - `IN (1, 2, 3)`.
- `Subquery(Box<crate::ast::query::SelectStatement>)` - `IN (SELECT …)`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> InList`
- **PartialEq**
  - `fn eq(self: &Self, other: &InList) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::Literal`

*Enum*

A literal value, kept in the exact shape `types::parse_literal(kind, text)` expects.

The parser neither classifies nor evaluates: turning `Integer("3000000000")` into an
`int` or a `bigint`, and into a value, belongs to `types`; the mapping from
these variants to `types::LiteralKind` belongs to the binder. `Display`
restores what was removed here (the `$`, the `0x`, the doubled `'`, the `N`).

**Variants:**
- `Null` - `NULL`.
- `Default` - `DEFAULT`, in an `INSERT ... VALUES` row or an `UPDATE ... SET c = DEFAULT`.
- `Integer(String)` - An integer, as **source text** (`007` stays `007`).
- `Decimal(String)` - A fixed-point number, as **source text** (`1.50` stays `1.50`).
- `Float(String)` - A number with an exponent, as **source text** (`1E3` stays `1E3`).
- `Money(String)` - A money literal, as source text **without the `$`**: `$1.50` → `1.50`,
- `Str{ value: String, unicode: bool }` - A character string.
- `Binary(String)` - A binary literal, as source text **without the `0x` prefix**.

**Traits:** Eq

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> Literal`
- **PartialEq**
  - `fn eq(self: &Self, other: &Literal) -> bool`



### `ast::expr::ObjectName`

*Struct*

A possibly qualified object name, from `t` to `srv.db.dbo.t`.

**Fields:**
- `server: Option<Ident>` - Linked server part, the leftmost one.
- `database: Option<Ident>` - Database part.
- `schema: Option<Ident>` - Schema part.
- `name: Ident` - Object part, the only mandatory one.
- `span: crate::span::Span` - Position of the whole name.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ObjectName`
- **PartialEq**
  - `fn eq(self: &Self, other: &ObjectName) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::expr::Over`

*Struct*

(V2) The `OVER` clause of a window function.

**Fields:**
- `partition_by: Vec<Expr>` - `PARTITION BY` expressions, empty when the clause is absent.
- `order_by: Vec<crate::ast::query::OrderItem>` - `ORDER BY` items, empty when the clause is absent.
- `frame: Option<WindowFrame>` - `ROWS`/`RANGE` frame, when written.
- `span: crate::span::Span` - Position of the `OVER (…)` clause.

**Traits:** Eq

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> Over`
- **PartialEq**
  - `fn eq(self: &Self, other: &Over) -> bool`



### `ast::expr::Quantifier`

*Enum*

The quantifier of a comparison against a subquery.

**Variants:**
- `All` - `ALL`
- `Any` - `ANY`
- `Some` - `SOME`, a synonym of `ANY` that `Display` must keep as written.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &Quantifier) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> Quantifier`



### `ast::expr::TypeArg`

*Enum*

One argument of a data type.

**Variants:**
- `Number(i64)` - A number: the `10` and the `2` of `decimal(10, 2)`.
- `Max` - The `MAX` of `varchar(max)`.
- `Ident(String)` - A word, such as the collation-like arguments some types accept.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TypeArg`
- **PartialEq**
  - `fn eq(self: &Self, other: &TypeArg) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::expr::UnaryOp`

*Enum*

A unary operator.

**Variants:**
- `Plus` - `+`
- `Minus` - `-`
- `Not` - `NOT`
- `BitNot` - `~`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &UnaryOp) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> UnaryOp`



### `ast::expr::WindowFrame`

*Struct*

(V2) The frame of a window: `ROWS BETWEEN … AND …`.

**Fields:**
- `units: FrameUnits` - `ROWS` or `RANGE`.
- `start: FrameBound` - The lower bound, the only mandatory one.
- `end: Option<FrameBound>` - The upper bound, present only in the `BETWEEN … AND …` form.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> WindowFrame`
- **PartialEq**
  - `fn eq(self: &Self, other: &WindowFrame) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`


## Module `ast::proc`

### `ast::proc::CreateFunctionStatement`

*Struct*

(V2) `CREATE [OR ALTER] FUNCTION f (…) RETURNS … AS …`, scalar or table-valued.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The function name.
- `params: Vec<ProcParam>` - The parameters, in order.
- `returns: FunctionReturns` - What the function returns.
- `body: FunctionBody` - The body.
- `or_alter: bool` - True for `CREATE OR ALTER`.
- `with_options: Vec<String>` - The `WITH` options, kept as written.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateFunctionStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateFunctionStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::proc::CreateProcedureStatement`

*Struct*

(V2) `CREATE [OR ALTER] PROCEDURE p @a int AS …`.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The procedure name.
- `params: Vec<ProcParam>` - The parameters, in order.
- `body: Vec<crate::ast::stmt::Statement>` - The body.
- `or_alter: bool` - True for `CREATE OR ALTER`.
- `with_options: Vec<String>` - The `WITH` options, kept as written (`RECOMPILE`, `ENCRYPTION`, …).
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> CreateProcedureStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateProcedureStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::proc::CreateSequenceStatement`

*Struct*

(V3) `CREATE SEQUENCE s AS int START WITH 1 INCREMENT BY 1`.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The sequence name.
- `ty: Option<crate::ast::expr::DataType>` - The `AS <type>` clause, when written.
- `start_with: Option<i64>` - The `START WITH` value.
- `increment_by: Option<i64>` - The `INCREMENT BY` value.
- `min_value: Option<i64>` - The `MINVALUE`, absent for `NO MINVALUE` and when nothing was written.
- `max_value: Option<i64>` - The `MAXVALUE`, absent for `NO MAXVALUE` and when nothing was written.
- `cycle: bool` - True for `CYCLE`.
- `cache: SequenceCache` - The caching clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateSequenceStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateSequenceStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::proc::CreateTriggerStatement`

*Struct*

(V2) `CREATE [OR ALTER] TRIGGER tr ON t AFTER INSERT AS …`.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The trigger name.
- `table: crate::ast::expr::ObjectName` - The table or view it is attached to.
- `timing: TriggerTiming` - When it fires.
- `events: Vec<TriggerEvent>` - The events it fires on.
- `body: Vec<crate::ast::stmt::Statement>` - The body.
- `or_alter: bool` - True for `CREATE OR ALTER`.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> CreateTriggerStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateTriggerStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::proc::CreateViewStatement`

*Struct*

(V2) `CREATE [OR ALTER] VIEW v AS SELECT …`.

**Fields:**
- `name: crate::ast::expr::ObjectName` - The view name.
- `columns: Vec<crate::ast::expr::Ident>` - The optional column list.
- `query: Box<crate::ast::query::SelectStatement>` - The query.
- `or_alter: bool` - True for `CREATE OR ALTER`.
- `with_options: Vec<String>` - The `WITH` options, kept as written (`SCHEMABINDING`, …).
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CreateViewStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CreateViewStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::proc::FunctionBody`

*Enum*

(V2) The body of a function.

**Variants:**
- `Statements(Vec<crate::ast::stmt::Statement>)` - `BEGIN … END`, for scalar and multi-statement functions.
- `Query(Box<crate::ast::query::SelectStatement>)` - `RETURN (SELECT …)`, for an inline table-valued function.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> FunctionBody`
- **PartialEq**
  - `fn eq(self: &Self, other: &FunctionBody) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::proc::FunctionReturns`

*Enum*

(V2) What a function returns.

**Variants:**
- `Scalar(crate::ast::expr::DataType)` - A scalar value of the given type.
- `Table` - An inline table, `RETURNS TABLE`.
- `TableVariable{ name: String, definition: Box<crate::ast::ddl::TableDefinition> }` - A multi-statement table variable, `RETURNS @t TABLE (…)`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> FunctionReturns`
- **PartialEq**
  - `fn eq(self: &Self, other: &FunctionReturns) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::proc::MergeClause`

*Enum*

(V3) One `WHEN …` clause of a `MERGE`.

**Variants:**
- `MatchedUpdate{ condition: Option<crate::ast::expr::Expr>, assignments: Vec<crate::ast::stmt::Assignment> }` - `WHEN MATCHED [AND cond] THEN UPDATE SET …`.
- `MatchedDelete{ condition: Option<crate::ast::expr::Expr> }` - `WHEN MATCHED [AND cond] THEN DELETE`.
- `NotMatchedInsert{ condition: Option<crate::ast::expr::Expr>, columns: Vec<crate::ast::expr::Ident>, values: Option<Vec<crate::ast::expr::Expr>> }` - `WHEN NOT MATCHED [BY TARGET] [AND cond] THEN INSERT …`.
- `NotMatchedBySourceDelete{ condition: Option<crate::ast::expr::Expr> }` - `WHEN NOT MATCHED BY SOURCE [AND cond] THEN DELETE`.
- `NotMatchedBySourceUpdate{ condition: Option<crate::ast::expr::Expr>, assignments: Vec<crate::ast::stmt::Assignment> }` - `WHEN NOT MATCHED BY SOURCE [AND cond] THEN UPDATE SET …`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> MergeClause`
- **PartialEq**
  - `fn eq(self: &Self, other: &MergeClause) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::proc::MergeStatement`

*Struct*

(V3) `MERGE t USING s ON … WHEN …`.

**Fields:**
- `target: crate::ast::query::TableRef` - The table rows are merged into.
- `source: crate::ast::query::TableRef` - The source of the rows.
- `on: crate::ast::expr::Expr` - The join predicate.
- `clauses: Vec<MergeClause>` - The `WHEN …` clauses, in order.
- `output: Option<crate::ast::stmt::OutputClause>` - The `OUTPUT` clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> MergeStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &MergeStatement) -> bool`



### `ast::proc::ProcParam`

*Struct*

(V2) One parameter of a procedure or of a function.

**Fields:**
- `name: String` - The name, `@` included.
- `ty: crate::ast::expr::DataType` - The declared type.
- `default: Option<crate::ast::expr::Expr>` - The `= expr` default value.
- `output: bool` - True for `OUTPUT` (or `OUT`).
- `readonly: bool` - True for `READONLY`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ProcParam`
- **PartialEq**
  - `fn eq(self: &Self, other: &ProcParam) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::proc::SequenceCache`

*Enum*

(V3) The caching clause of a sequence.

**Variants:**
- `Unspecified` - Nothing written: the server default applies.
- `NoCache` - `NO CACHE`
- `Size(i64)` - `CACHE n`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SequenceCache) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SequenceCache`



### `ast::proc::TriggerEvent`

*Enum*

(V2) What a trigger fires on.

**Variants:**
- `Insert` - `INSERT`
- `Update` - `UPDATE`
- `Delete` - `DELETE`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TriggerEvent) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TriggerEvent`



### `ast::proc::TriggerTiming`

*Enum*

(V2) When a trigger fires.

**Variants:**
- `After` - `AFTER`
- `For` - `FOR`, a synonym of `AFTER` that `Display` must keep as written.
- `InsteadOf` - `INSTEAD OF`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TriggerTiming) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TriggerTiming`


## Module `ast::query`

### `ast::query::AliasStyle`

*Enum*

The three ways of writing an alias in a select list.

`SELECT c AS a`, `SELECT c a` and `SELECT a = c` mean the same thing and must
re-serialise to the form they were written in.

**Variants:**
- `As` - `expr AS alias`.
- `Bare` - `expr alias`, without `AS`.
- `Equals` - `alias = expr`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> AliasStyle`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &AliasStyle) -> bool`



### `ast::query::ApplyKind`

*Enum*

The kind of an `APPLY`.

**Variants:**
- `Cross` - `CROSS APPLY`
- `Outer` - `OUTER APPLY`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ApplyKind) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ApplyKind`



### `ast::query::CommonTableExpr`

*Struct*

(V2) One common table expression.

**Fields:**
- `name: crate::ast::expr::Ident` - The name it is referred to by.
- `columns: Vec<crate::ast::expr::Ident>` - The optional column list.
- `query: Box<SelectStatement>` - The query.
- `span: crate::span::Span` - Position of the whole expression.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> CommonTableExpr`
- **PartialEq**
  - `fn eq(self: &Self, other: &CommonTableExpr) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::query::ForClause`

*Enum*

(V4) The `FOR` clause of a `SELECT`. Declared with minimal payloads only.

**Variants:**
- `Json{ raw: bool, path: Option<String> }` - `FOR JSON AUTO|PATH`.
- `Xml{ raw: bool, path: Option<String> }` - `FOR XML RAW|AUTO|PATH`.
- `Browse` - `FOR BROWSE`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ForClause`
- **PartialEq**
  - `fn eq(self: &Self, other: &ForClause) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::JoinKind`

*Enum*

The kind of a join.

**Variants:**
- `Inner` - `INNER JOIN`
- `Left` - `LEFT [OUTER] JOIN`
- `Right` - `RIGHT [OUTER] JOIN`
- `Full` - `FULL [OUTER] JOIN`
- `Cross` - `CROSS JOIN`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> JoinKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &JoinKind) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::OffsetFetch`

*Struct*

(V3) `OFFSET n ROWS FETCH NEXT m ROWS ONLY`.

The two flags exist so that `OFFSET 1 ROW FETCH FIRST 1 ROW ONLY` re-serialises
unchanged.

**Fields:**
- `offset: crate::ast::expr::Expr` - The number of rows to skip.
- `fetch: Option<crate::ast::expr::Expr>` - The number of rows to return, absent when only `OFFSET` was written.
- `fetch_first: bool` - True when the user wrote `FETCH FIRST` instead of `FETCH NEXT`.
- `rows_singular: bool` - True when the user wrote `ROW` instead of `ROWS`.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &OffsetFetch) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> OffsetFetch`



### `ast::query::OrderItem`

*Struct*

One item of an `ORDER BY` clause.

**Fields:**
- `expr: crate::ast::expr::Expr` - The sort expression.
- `desc: bool` - True for `DESC`.
- `explicit_direction: bool` - True when `ASC` or `DESC` was written, so that `Display` restores it.
- `collate: Option<String>` - The `COLLATE` name, when written.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> OrderItem`
- **PartialEq**
  - `fn eq(self: &Self, other: &OrderItem) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::PivotSource`

*Struct*

(V2) The operands of a `PIVOT`.

**Fields:**
- `source: TableRef` - The pivoted reference.
- `aggregate: crate::ast::expr::Expr` - The aggregate applied to each group.
- `value_column: crate::ast::expr::ColumnRef` - The column whose values become column names.
- `columns: Vec<crate::ast::expr::Ident>` - The values turned into columns.
- `alias: Option<crate::ast::expr::Ident>` - The alias of the result.
- `span: crate::span::Span` - Position of the whole clause.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> PivotSource`
- **PartialEq**
  - `fn eq(self: &Self, other: &PivotSource) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::QueryBody`

*Enum*

The body of a query: one specification, or two joined by a set operator.

**Variants:**
- `Select(Box<QuerySpec>)` - A single `SELECT … FROM …`.
- `SetOp{ op: SetOp, all: bool, left: Box<QueryBody>, right: Box<QueryBody>, span: crate::span::Span }` - `left UNION [ALL] right`, `EXCEPT`, `INTERSECT`.
- `Nested(Box<QueryBody>, crate::span::Span)` - Parentheses the user wrote around a query body, kept for `Display`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> QueryBody`
- **PartialEq**
  - `fn eq(self: &Self, other: &QueryBody) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Drop**
  - `fn drop(self: & mut Self)`



### `ast::query::QuerySpec`

*Struct*

One `SELECT` specification: the clauses from `SELECT` to `HAVING`.

**Fields:**
- `distinct: bool` - True for `SELECT DISTINCT`. `SELECT ALL` is the default and is not kept.
- `top: Option<Top>` - The `TOP` clause.
- `items: Vec<SelectItem>` - The select list, never empty.
- `into: Option<crate::ast::expr::ObjectName>` - The `INTO t` target.
- `from: Vec<TableRef>` - The `FROM` clause; empty for a `SELECT` without `FROM`.
- `where_: Option<crate::ast::expr::Expr>` - The `WHERE` predicate. Named with a trailing `_`: `where` is a Rust keyword.
- `group_by: Vec<crate::ast::expr::Expr>` - `GROUP BY` expressions, empty when the clause is absent.
- `having: Option<crate::ast::expr::Expr>` - The `HAVING` predicate.
- `span: crate::span::Span` - Position of the whole specification.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> QuerySpec`
- **PartialEq**
  - `fn eq(self: &Self, other: &QuerySpec) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::SelectItem`

*Enum*

One item of a select list.

**Variants:**
- `Wildcard(crate::span::Span)` - `*`
- `QualifiedWildcard(crate::ast::expr::ObjectName)` - `t.*`, `dbo.t.*`.
- `Expr{ expr: crate::ast::expr::Expr, alias: Option<crate::ast::expr::Ident>, alias_style: AliasStyle }` - An expression, with the alias the user wrote, if any.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SelectItem`
- **PartialEq**
  - `fn eq(self: &Self, other: &SelectItem) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::SelectStatement`

*Struct*

A complete `SELECT` statement, with the clauses that wrap its body.

**Fields:**
- `with: Option<With>` - (V2) The `WITH` clause of common table expressions.
- `body: QueryBody` - The query itself, one specification or a tree of set operators.
- `order_by: Vec<OrderItem>` - `ORDER BY` items, empty when the clause is absent.
- `offset_fetch: Option<OffsetFetch>` - (V3) `OFFSET … FETCH …`, which T-SQL only allows after an `ORDER BY`.
- `for_clause: Option<ForClause>` - (V4) The `FOR XML`/`FOR JSON` clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SelectStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &SelectStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::SetOp`

*Enum*

A set operator.

**Variants:**
- `Union` - `UNION`
- `Except` - `EXCEPT`
- `Intersect` - `INTERSECT`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SetOp`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetOp) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::TableHint`

*Struct*

One hint of a table hint list: accepted, kept, never interpreted.

Only a hint list position produces one: `WITH (…)`, or the deprecated `(…)` written
after the alias. Parentheses glued to a name are arguments.

**Fields:**
- `name: String` - The hint name, as written (`NOLOCK`, `INDEX`, …).
- `args: Vec<String>` - The parenthesised arguments, as written.
- `span: crate::span::Span` - Position of the hint.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TableHint`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableHint) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::TableRef`

*Enum*

A table reference in a `FROM` clause.

## Telling a hint from an argument

A name given parentheses is **always** a [`TableRef::Function`], and hints only ever
reach [`TableRef::Table`]. The two cases are therefore told apart by the variant alone,
with nothing to re-derive:

| written | parsed as |
|---|---|
| `FROM t` | `Table { hints: [] }` |
| `FROM t WITH (NOLOCK)` | `Table { hints: [NOLOCK] }` |
| `FROM t AS z (NOLOCK)` | `Table { hints: [NOLOCK] }` |
| `FROM t (NOLOCK)` | `Function { args: [NOLOCK] }` |
| `FROM f(1)` | `Function { args: [1] }` |

This is what SQL Server does, whose parser reads an expression list and leaves the
decision to name resolution; see the header of `parser::from` for what SQL Server answers.

**Variants:**
- `Table{ name: crate::ast::expr::ObjectName, alias: Option<crate::ast::expr::Ident>, hints: Vec<TableHint>, span: crate::span::Span }` - A named table, view or synonym.
- `Derived{ query: Box<SelectStatement>, alias: Option<crate::ast::expr::Ident>, columns: Vec<crate::ast::expr::Ident>, span: crate::span::Span }` - A derived table `(SELECT …) AS d (c1, c2)`.
- `Values{ rows: Vec<Vec<crate::ast::expr::Expr>>, alias: Option<crate::ast::expr::Ident>, columns: Vec<crate::ast::expr::Ident>, span: crate::span::Span }` - A table value constructor written where a derived table stands:
- `Join{ left: Box<TableRef>, right: Box<TableRef>, kind: JoinKind, on: Option<crate::ast::expr::Expr>, span: crate::span::Span }` - A join between two references.
- `Variable{ name: String, alias: Option<crate::ast::expr::Ident>, span: crate::span::Span }` - (V2) A table variable, `FROM @t`.
- `Apply{ left: Box<TableRef>, right: Box<TableRef>, kind: ApplyKind, span: crate::span::Span }` - (V2) `CROSS APPLY` / `OUTER APPLY`.
- `Function{ name: crate::ast::expr::ObjectName, args: Vec<crate::ast::expr::Expr>, alias: Option<crate::ast::expr::Ident>, span: crate::span::Span }` - A name given parentheses: `f(1)`, but also `t (NOLOCK)` and `t ()`.
- `Pivot(Box<PivotSource>)` - (V2) `PIVOT (…)`, boxed to keep this enumeration small.
- `Unpivot(Box<UnpivotSource>)` - (V2) `UNPIVOT (…)`, boxed likewise.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TableRef) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Drop**
  - `fn drop(self: & mut Self)`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> TableRef`



### `ast::query::Top`

*Struct*

A `TOP` clause.

**Fields:**
- `expr: crate::ast::expr::Expr` - The number of rows or the percentage.
- `percent: bool` - True for `TOP (n) PERCENT`.
- `with_ties: bool` - True for `WITH TIES`.
- `parenthesized: bool` - True when the user parenthesised the value, which `Display` restores.
- `span: crate::span::Span` - Position of the whole clause.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> Top`
- **PartialEq**
  - `fn eq(self: &Self, other: &Top) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::query::UnpivotSource`

*Struct*

(V2) The operands of an `UNPIVOT`.

**Fields:**
- `source: TableRef` - The unpivoted reference.
- `value_column: crate::ast::expr::Ident` - The column receiving the values.
- `name_column: crate::ast::expr::Ident` - The column receiving the former column names.
- `columns: Vec<crate::ast::expr::Ident>` - The columns turned into rows.
- `alias: Option<crate::ast::expr::Ident>` - The alias of the result.
- `span: crate::span::Span` - Position of the whole clause.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> UnpivotSource`
- **PartialEq**
  - `fn eq(self: &Self, other: &UnpivotSource) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::query::With`

*Struct*

(V2) The `WITH` clause introducing common table expressions.

**Fields:**
- `recursive_allowed: bool` - T-SQL never writes `WITH RECURSIVE`; the flag exists for the binder, which decides
- `ctes: Vec<CommonTableExpr>` - The expressions, in the order they were written.
- `span: crate::span::Span` - Position of the whole clause.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> With`
- **PartialEq**
  - `fn eq(self: &Self, other: &With) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `ast::stmt`

### `ast::stmt::AssignOp`

*Enum*

The operator of an assignment.

**Variants:**
- `Set` - `=`
- `AddAssign` - `+=`
- `SubAssign` - `-=`
- `MulAssign` - `*=`
- `DivAssign` - `/=`
- `ModAssign` - `%=`
- `BitAndAssign` - `&=`
- `BitOrAssign` - `|=`
- `BitXorAssign` - `^=`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> AssignOp`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &AssignOp) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::AssignTarget`

*Enum*

What an assignment writes to.

**Variants:**
- `Column(crate::ast::expr::ColumnRef)` - A column.
- `Variable(String)` - A variable, `@` included.
- `VariableAndColumn{ variable: String, column: crate::ast::expr::ColumnRef }` - An UPDATE item assigning a column and then its value to a variable.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> AssignTarget`
- **PartialEq**
  - `fn eq(self: &Self, other: &AssignTarget) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::Assignment`

*Struct*

One assignment of a `SET` list.

**Fields:**
- `target: AssignTarget` - What is assigned.
- `op: AssignOp` - The assignment operator.
- `value: crate::ast::expr::Expr` - The assigned expression.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Assignment`
- **PartialEq**
  - `fn eq(self: &Self, other: &Assignment) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::Batch`

*Struct*

A parsed batch: the statements of one client request, in order.

**Fields:**
- `statements: Vec<Statement>` - The statements, in the order they were written.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Batch`
- **PartialEq**
  - `fn eq(self: &Self, other: &Batch) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::CursorAction`

*Enum*

(V2) Which cursor statement a [`CursorStatement`] carries.

**Variants:**
- `Declare` - `DECLARE c CURSOR FOR …`
- `Open` - `OPEN c`
- `Fetch` - `FETCH NEXT FROM c INTO …`
- `Close` - `CLOSE c`
- `Deallocate` - `DEALLOCATE c`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &CursorAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> CursorAction`



### `ast::stmt::CursorStatement`

*Struct*

(V2) One of the cursor statements, all carried by one structure.

**Fields:**
- `action: CursorAction` - Which statement it is.
- `name: String` - The cursor name, `@` included for a cursor variable.
- `query: Option<Box<crate::ast::query::SelectStatement>>` - The query of a `DECLARE … CURSOR FOR`.
- `into: Vec<String>` - The `INTO @a, @b` variables of a `FETCH`.
- `options: Vec<String>` - The declaration options, kept as written (`LOCAL`, `FAST_FORWARD`, …).
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> CursorStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &CursorStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::DeclareItem`

*Enum*

One item of a `DECLARE`.

**Variants:**
- `Variable{ name: String, ty: crate::ast::expr::DataType, default: Option<Box<crate::ast::expr::Expr>> }` - A scalar variable, with its optional initial value.
- `TableVariable{ name: String, definition: Box<crate::ast::ddl::TableDefinition> }` - (V2) A table variable, `DECLARE @t TABLE (…)`.
- `Cursor{ name: String }` - (V2) A cursor variable, `DECLARE @c CURSOR`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DeclareItem`
- **PartialEq**
  - `fn eq(self: &Self, other: &DeclareItem) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::DeclareStatement`

*Struct*

`DECLARE @x int = 1, @t TABLE (…)`.

**Fields:**
- `items: Vec<DeclareItem>` - The declared items, in order.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DeclareStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &DeclareStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::DeleteStatement`

*Struct*

`DELETE FROM t WHERE …`.

**Fields:**
- `target: crate::ast::query::TableRef` - The table rows are deleted from.
- `top: Option<crate::ast::query::Top>` - The `TOP` clause.
- `from: Vec<crate::ast::query::TableRef>` - The second `FROM` clause, empty when absent.
- `where_: Option<crate::ast::expr::Expr>` - The `WHERE` predicate.
- `output: Option<OutputClause>` - (V2) The `OUTPUT` clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> DeleteStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &DeleteStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::ExecuteArg`

*Struct*

One argument of an `EXECUTE`.

**Fields:**
- `name: Option<String>` - The parameter name, `@` included, for a named argument.
- `value: crate::ast::expr::Expr` - The value.
- `output: bool` - True when `OUTPUT` (or `OUT`) followed the value.

**Traits:** Eq

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ExecuteArg`
- **PartialEq**
  - `fn eq(self: &Self, other: &ExecuteArg) -> bool`



### `ast::stmt::ExecuteStatement`

*Struct*

`EXECUTE p @a = 1 OUTPUT` and `EXECUTE ('…')`.

**Fields:**
- `target: ExecuteTarget` - What is executed.
- `args: Vec<ExecuteArg>` - The arguments, in order.
- `return_into: Option<String>` - The `@rc = EXECUTE …` variable receiving the return status.
- `implicit: bool` - True when the user wrote no `EXEC`: a bare `p 1, 2` batch.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> ExecuteStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &ExecuteStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::ExecuteTarget`

*Enum*

What an `EXECUTE` runs.

**Variants:**
- `Procedure(crate::ast::expr::ObjectName)` - A stored procedure, by name.
- `Variable(String)` - A procedure named by a variable, `EXEC @p`.
- `Literal(Box<crate::ast::expr::Expr>)` - A string of T-SQL, `EXEC ('SELECT 1')`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ExecuteTarget`
- **PartialEq**
  - `fn eq(self: &Self, other: &ExecuteTarget) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::GrantAction`

*Enum*

(V2) Which permission statement a [`GrantStatement`] carries.

**Variants:**
- `Grant` - `GRANT`
- `Deny` - `DENY`
- `Revoke` - `REVOKE`

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &GrantAction) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> GrantAction`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::GrantStatement`

*Struct*

(V2) `GRANT`, `DENY` and `REVOKE`, all carried by one structure.

**Fields:**
- `action: GrantAction` - Which statement it is.
- `permissions: Vec<String>` - The permissions, as written (`SELECT`, `EXECUTE`, …).
- `on: Option<crate::ast::expr::ObjectName>` - The securable the permissions apply to, when written.
- `principals: Vec<crate::ast::expr::Ident>` - The principals the permissions are granted to.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> GrantStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &GrantStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::InsertSource`

*Enum*

Where the rows of an `INSERT` come from.

**Variants:**
- `Values(Vec<Vec<crate::ast::expr::Expr>>)` - `VALUES (…), (…)`: one inner vector per row.
- `Query(Box<crate::ast::query::SelectStatement>)` - `INSERT … SELECT …`.
- `DefaultValues` - `DEFAULT VALUES`.
- `Execute(Box<ExecuteStatement>)` - (V2) `INSERT … EXECUTE p`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> InsertSource`
- **PartialEq**
  - `fn eq(self: &Self, other: &InsertSource) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::InsertStatement`

*Struct*

`INSERT INTO t (c) VALUES (…)`.

**Fields:**
- `target: crate::ast::query::TableRef` - The target: a named table with its hints ([`TableRef::Table`]), a table variable
- `columns: Vec<crate::ast::expr::Ident>` - The column list, empty when the user wrote none.
- `source: InsertSource` - Where the rows come from.
- `top: Option<crate::ast::query::Top>` - The `TOP` clause.
- `output: Option<OutputClause>` - (V2) The `OUTPUT` clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> InsertStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &InsertStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::OutputClause`

*Struct*

(V2) `OUTPUT inserted.c INTO t (c)`.

**Fields:**
- `items: Vec<crate::ast::query::SelectItem>` - The returned items.
- `into: Option<crate::ast::query::TableRef>` - The `INTO` target, when written: a [`TableRef::Table`] without alias nor hints,
- `into_columns: Vec<crate::ast::expr::Ident>` - The column list of the `INTO` target.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> OutputClause`
- **PartialEq**
  - `fn eq(self: &Self, other: &OutputClause) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::RaiseErrorStatement`

*Struct*

(V2) `RAISERROR (message, severity, state, args…) WITH NOWAIT`.

**Fields:**
- `message: crate::ast::expr::Expr` - The message, a string, a number or a variable.
- `severity: crate::ast::expr::Expr` - The severity.
- `state: crate::ast::expr::Expr` - The state.
- `args: Vec<crate::ast::expr::Expr>` - The substitution arguments.
- `options: Vec<String>` - The `WITH` options, kept as written (`LOG`, `NOWAIT`, `SETERROR`).
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> RaiseErrorStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &RaiseErrorStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::SetOptionStatement`

*Struct*

`SET NOCOUNT ON`, `SET LOCK_TIMEOUT 5000`,
`SET TRANSACTION ISOLATION LEVEL READ COMMITTED`.

**Fields:**
- `options: Vec<(String, SetOptionValue)>` - The options set by this statement, each with its value.
- `table: Option<crate::ast::expr::ObjectName>` - The table of `SET IDENTITY_INSERT <table> {ON|OFF}`, as parsed, its delimiters
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SetOptionStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetOptionStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::SetOptionValue`

*Enum*

The value given to a session option.

**Variants:**
- `On` - `ON`
- `Off` - `OFF`
- `Value(crate::ast::expr::Expr)` - A value, as in `SET LOCK_TIMEOUT 5000`.
- `Word(String)` - A word, as the `READ COMMITTED` of an isolation level, kept as written.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SetOptionValue`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetOptionValue) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::SetStatement`

*Struct*

`SET @x = expr`: the assignment of a variable, not a session option.

**Fields:**
- `target: AssignTarget` - The assigned variable.
- `op: AssignOp` - The assignment operator.
- `value: SetValue` - The assigned value.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SetStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::SetValue`

*Enum*

The right-hand side of a `SET @x = …`.

**Variants:**
- `Expr(crate::ast::expr::Expr)` - An expression.
- `Query(Box<crate::ast::query::SelectStatement>)` - A parenthesised query, `SET @x = (SELECT …)`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> SetValue`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetValue) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::Statement`

*Enum*

A T-SQL statement.

Variants marked (V2) or (V3) are declared but produced by no V1 grammar rule: they
exist so that `binder`, `planner` and `executor` never have to change type when the
grammar catches up. Payloads of more than three fields live in a named structure boxed
into the variant, which keeps the enumeration small.

**Variants:**
- `Select(Box<crate::ast::query::SelectStatement>)` - `SELECT …`.
- `Insert(Box<InsertStatement>)` - `INSERT …`.
- `Update(Box<UpdateStatement>)` - `UPDATE …`.
- `Delete(Box<DeleteStatement>)` - `DELETE …`.
- `Merge(Box<crate::ast::proc::MergeStatement>)` - (V3) `MERGE …`.
- `Truncate{ table: crate::ast::expr::ObjectName, span: crate::span::Span }` - `TRUNCATE TABLE t`.
- `CreateDatabase(Box<crate::ast::ddl::CreateDatabaseStatement>)` - `CREATE DATABASE d`.
- `AlterDatabase(Box<crate::ast::ddl::AlterDatabaseStatement>)` - `ALTER DATABASE d …`.
- `DropDatabase{ names: Vec<crate::ast::expr::Ident>, if_exists: bool, span: crate::span::Span }` - `DROP DATABASE [IF EXISTS] d1, d2`.
- `Use{ database: crate::ast::expr::Ident, span: crate::span::Span }` - `USE d`.
- `CreateTable(Box<crate::ast::ddl::CreateTableStatement>)` - `CREATE TABLE t (…)`.
- `AlterTable(Box<crate::ast::ddl::AlterTableStatement>)` - `ALTER TABLE t …`.
- `DropTable{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - `DROP TABLE [IF EXISTS] t1, t2`.
- `CreateIndex(Box<crate::ast::ddl::CreateIndexStatement>)` - `CREATE INDEX ix ON t (c)`.
- `DropIndex(Box<crate::ast::ddl::DropIndexStatement>)` - `DROP INDEX ix ON t`.
- `CreateProcedure(Box<crate::ast::proc::CreateProcedureStatement>)` - (V2) `CREATE [OR ALTER] PROCEDURE p …`.
- `CreateFunction(Box<crate::ast::proc::CreateFunctionStatement>)` - (V2) `CREATE [OR ALTER] FUNCTION f …`.
- `CreateView(Box<crate::ast::proc::CreateViewStatement>)` - (V2) `CREATE [OR ALTER] VIEW v …`.
- `CreateTrigger(Box<crate::ast::proc::CreateTriggerStatement>)` - (V2) `CREATE [OR ALTER] TRIGGER tr …`.
- `CreateSequence(Box<crate::ast::proc::CreateSequenceStatement>)` - (V3) `CREATE SEQUENCE s …`.
- `DropProcedure{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - (V2) `DROP PROCEDURE [IF EXISTS] p1, p2`.
- `DropFunction{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - (V2) `DROP FUNCTION [IF EXISTS] f1, f2`.
- `DropView{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - (V2) `DROP VIEW [IF EXISTS] v1, v2`.
- `DropTrigger{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - (V2) `DROP TRIGGER [IF EXISTS] tr1, tr2`.
- `DropSequence{ names: Vec<crate::ast::expr::ObjectName>, if_exists: bool, span: crate::span::Span }` - (V3) `DROP SEQUENCE [IF EXISTS] s1, s2`.
- `Declare(Box<DeclareStatement>)` - `DECLARE @x int = 1, @y varchar(10)`.
- `Set(Box<SetStatement>)` - `SET @x = 1`, the assignment of a variable.
- `SetOption(Box<SetOptionStatement>)` - `SET NOCOUNT ON`, the session option: a different statement from [`Statement::Set`].
- `If{ condition: crate::ast::expr::Expr, then_branch: Box<Statement>, else_branch: Option<Box<Statement>>, span: crate::span::Span }` - `IF cond stmt [ELSE stmt]`.
- `While{ condition: crate::ast::expr::Expr, body: Box<Statement>, span: crate::span::Span }` - `WHILE cond stmt`.
- `Block{ statements: Vec<Statement>, span: crate::span::Span }` - `BEGIN … END`.
- `Break(crate::span::Span)` - `BREAK`.
- `Continue(crate::span::Span)` - `CONTINUE`.
- `Return{ value: Option<crate::ast::expr::Expr>, span: crate::span::Span }` - `RETURN [expr]`.
- `Print{ expr: crate::ast::expr::Expr, span: crate::span::Span }` - `PRINT expr`.
- `Execute(Box<ExecuteStatement>)` - `EXECUTE p @a = 1` and `EXECUTE ('…')`.
- `BeginTransaction{ name: Option<crate::ast::expr::Ident>, mark: Option<String>, span: crate::span::Span }` - `BEGIN TRANSACTION [name] [WITH MARK '…']`.
- `Commit{ name: Option<crate::ast::expr::Ident>, span: crate::span::Span }` - `COMMIT TRANSACTION [name]`.
- `Rollback{ name: Option<crate::ast::expr::Ident>, span: crate::span::Span }` - `ROLLBACK TRANSACTION [name]`.
- `Save{ name: crate::ast::expr::Ident, span: crate::span::Span }` - `SAVE TRANSACTION name`.
- `Waitfor(Box<WaitforStatement>)` - (V2) `WAITFOR DELAY '…'`.
- `TryCatch{ try_block: Vec<Statement>, catch_block: Vec<Statement>, span: crate::span::Span }` - (V2) `BEGIN TRY … END TRY BEGIN CATCH … END CATCH`.
- `Throw{ number: Option<Box<crate::ast::expr::Expr>>, message: Option<Box<crate::ast::expr::Expr>>, state: Option<Box<crate::ast::expr::Expr>>, span: crate::span::Span }` - (V3) `THROW [number, message, state]`. The three parts are boxed to keep this
- `RaiseError(Box<RaiseErrorStatement>)` - (V2) `RAISERROR (…)`.
- `Goto{ label: crate::ast::expr::Ident, span: crate::span::Span }` - `GOTO label`. The jump itself belongs to the session, not to this crate.
- `Label{ name: crate::ast::expr::Ident, span: crate::span::Span }` - `label:`, the target of a `GOTO`.
- `Cursor(Box<CursorStatement>)` - (V2) The cursor statements, `DECLARE CURSOR` through `DEALLOCATE`.
- `Grant(Box<GrantStatement>)` - (V2) `GRANT`, `DENY` and `REVOKE`.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> Statement`
- **PartialEq**
  - `fn eq(self: &Self, other: &Statement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `ast::stmt::UpdateStatement`

*Struct*

`UPDATE t SET c = 1 FROM … WHERE …`.

**Fields:**
- `target: crate::ast::query::TableRef` - The updated table or alias.
- `top: Option<crate::ast::query::Top>` - The `TOP` clause.
- `assignments: Vec<Assignment>` - The `SET` list, never empty.
- `from: Vec<crate::ast::query::TableRef>` - The `FROM` clause, empty when absent.
- `where_: Option<crate::ast::expr::Expr>` - The `WHERE` predicate.
- `output: Option<OutputClause>` - (V2) The `OUTPUT` clause.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> UpdateStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &UpdateStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ast::stmt::WaitforKind`

*Enum*

(V2) What a `WAITFOR` waits for.

**Variants:**
- `Delay` - `DELAY`: a duration.
- `Time` - `TIME`: an instant.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &WaitforKind) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> WaitforKind`



### `ast::stmt::WaitforStatement`

*Struct*

(V2) `WAITFOR DELAY '00:00:01'` or `WAITFOR TIME '23:00'`.

**Fields:**
- `kind: WaitforKind` - `DELAY` or `TIME`.
- `value: crate::ast::expr::Expr` - The delay or the time.
- `span: crate::span::Span` - Position of the whole statement.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> WaitforStatement`
- **PartialEq**
  - `fn eq(self: &Self, other: &WaitforStatement) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `parser`

### `parser::ParseOptions`

*Struct*

The session settings that change how a batch is parsed.

**Fields:**
- `quoted_identifier: bool` - The `QUOTED_IDENTIFIER` session option. When true, `"x"` is a delimited

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ParseOptions`
- **PartialEq**
  - `fn eq(self: &Self, other: &ParseOptions) -> bool`
- **Default**
  - `fn default() -> Self`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `parser::parse_batch`

*Function*

Parses the text of one batch into its statements.

The text is a whole batch: the `GO` separator is a client-side word and never reaches
the server. Errors are client-visible `SqlError`s (102, 105, 156).

## How a batch is cut into statements

The `;` is a **separator**, not a terminator: it may be left out (`SELECT 1 SELECT 2`
is two statements), written after the last statement, or written several times in a
row (an empty statement is ignored). A text that is empty, blank or nothing but a
comment yields a `Batch` with no statement at all.

## Errors

The first syntax error stops everything: SQL Server never compiles a batch partly,
the message it sends is a single one and the `DONE` token carries `ERROR`. There is
no error recovery and no list of errors.

```rust
fn parse_batch(text: &str, opts: &ParseOptions) -> vauban_errors::SqlResult<crate::ast::stmt::Batch>
```


## Module `parser::parameters`

### `parser::parameters::ParameterDeclaration`

*Struct*

One parameter declared in the `@params` string of `sp_executesql`.

**Fields:**
- `name: String` - The parameter name, `@` included.
- `ty: crate::ast::expr::DataType` - The declared data type.
- `output: bool` - True for `OUTPUT` (or `OUT`).
- `span: crate::span::Span` - Position of the whole declaration.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ParameterDeclaration`
- **PartialEq**
  - `fn eq(self: &Self, other: &ParameterDeclaration) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `parser::parameters::parse_parameter_declarations`

*Function*

Reads a parameter declaration string (`@params`) as a list of [`ParameterDeclaration`].

The grammar is:

```text
parameter_list ::= /* empty */ | parameter { ',' parameter }
parameter       ::= '@' name [ AS ] type [ OUT | OUTPUT ] [ '=' expr ] [ READONLY ]
```

A type is read by [`parse_data_type`], which handles `int`, `nvarchar(50)`,
`nvarchar(max)`, `decimal(10,2)`, `varbinary(16)`, `datetime2(3)`, etc.

SQL Server accepts default values (`= expr`) and `READONLY` in the parameter string,
but raises semantic errors later (134 for duplicate name, 346 for READONLY on
a non-table-valued parameter, 2715 for an unknown type). This parser accepts them
syntactically.

## Errors

- Syntax error 102 / 156 on a name without `@`, a missing type, or a trailing comma.

```rust
fn parse_parameter_declarations(text: &str, opts: &crate::parser::ParseOptions) -> vauban_errors::SqlResult<Vec<ParameterDeclaration>>
```


## Module `span`

### `span::Span`

*Struct*

The position of a construct in the text of the batch it was parsed from.

`line` and `column` are **1-based**, as SQL Server numbers them (this is what
`SqlError::line` carries). `offset` and `len` are **byte** counts inside the batch
text, while `column` counts **characters**, so that `N'é'` does not shift the column.

## Equality is always true

[`PartialEq`] is implemented by hand and `eq` returns **`true` for any pair of
spans**. Comparing two AST values is therefore purely structural: the `parse` →
`Display` → `parse` loop tests of the whole module compare trees whose positions
necessarily differ. Use [`Span::same_position`] to compare positions for real.

Consequence: neither `Span` nor any AST node derives `Hash`, because
`a == b` no longer implies `hash(a) == hash(b)`.

**Fields:**
- `line: u32` - 1-based line of the first character, in the batch text.
- `column: u32` - 1-based column of the first character, counted in characters.
- `offset: u32` - Byte offset of the first character, from the start of the batch text.
- `len: u32` - Length in bytes.

**Methods:**

- `fn same_position(self: &Self, other: &Self) -> bool` - Compares the four fields, which [`PartialEq`] deliberately does not do.

**Traits:** Copy, Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Span`
- **PartialEq**
  - `fn eq(self: &Self, _other: &Self) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `span::Span`

### `span::Span::same_position`

*Function*

Compares the four fields, which [`PartialEq`] deliberately does not do.

```rust
fn same_position(self: &Self, other: &Self) -> bool
```
