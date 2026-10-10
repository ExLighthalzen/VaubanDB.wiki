# vauban-compat

Crate `vauban-compat`: what clients expect beyond T-SQL.

The server functions `@@VERSION`, `SERVERPROPERTY` and `DATABASEPROPERTYEX`, and the
ODBC type-info procedure `sp_datatype_info_100`. The version constants
([`PRODUCT_VERSION`], [`VERSION_BANNER`]) are re-exported from `session`, because
`compat` depends on it; [`register_functions`] registers the server functions into the
`sysfn` registry, and [`system_procedures`] is the resolver a `session` engine is built
with.

## Contents

- [`vauban_compat`](#module-vauban_compat)
- [`describe_procs`](#module-describe_procs)
- [`procedures`](#module-procedures)
- [`sp_datatype_info`](#module-sp_datatype_info)

## Module `vauban_compat`

**vauban_compat**



### `register_functions`

*Function*

Registers the server functions of this crate (`@@VERSION`, `SERVERPROPERTY`,
`DATABASEPROPERTYEX`, `CONNECTIONPROPERTY`, `SESSIONPROPERTY`, …) in the `sysfn`
registry.

Idempotent: the registration happens once per process, later calls are no-ops. Meant
to be called at start-up, before any query is bound.

## Panics

When another crate already registered one of these names: a programming error
detected at initialisation, as `sysfn::register` documents.

```rust
fn register_functions()
```



### `system_procedures`

*Function*

The resolver of system procedures that [`vauban_session::Engine::with_system_procedures`]
takes: [`resolve_system_procedure`], shared behind an `Arc`.

```rust
fn system_procedures() -> std::sync::Arc<vauban_session::SystemProcedureResolver>
```


## Module `describe_procs`

### `describe_procs::describe_columns`

*Function*

The result-set metadata of `kind`, in column order.

```rust
fn describe_columns(kind: DescribeKind) -> Vec<crate::sp_datatype_info::ResultColumn>
```


## Module `procedures`

### `procedures::normalize_procedure_name`

*Function*

Normalises a procedure name: strips brackets, keeps the last name part, lowercases.

The parts this drops name a schema, a database and a server, and the resolution of a
procedure ignores them: `sp_tables`, `sys.sp_tables` and `d.sys.sp_tables` reach the same
entry (`tests/catalog_procs.rs`, `sys_prefix_normalises_for_sp_tables`,
`a_three_part_exec_of_sp_tables_reads_the_named_database`). What the database part
designates is decided by the caller, which runs the body it receives on that database
(`tests/catalog_procs.rs`, `a_three_part_rpc_name_reads_the_named_database`).

```rust
fn normalize_procedure_name(name: &str) -> String
```



### `procedures::resolve_system_procedure`

*Function*

Resolves a system procedure call into an action, an argument error, or `None` when the
name is unknown (the session answers 2812).

```rust
fn resolve_system_procedure(name: &str, args: &[ProcArg]) -> Option<vauban_errors::SqlResult<ProcAction>>
```


## Module `sp_datatype_info`

### `sp_datatype_info::ResultSetData`

*Struct*

The single result set returned by `sp_datatype_info_100`.

**Fields:**
- `columns: Vec<ResultColumn>` - Result metadata.
- `rows: Vec<Vec<vauban_types::Value>>` - Rows.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ResultSetData`
- **PartialEq**
  - `fn eq(self: &Self, other: &ResultSetData) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `sp_datatype_info::sp_datatype_info_100`

*Function*

Answers one ODBC data-type code with the rows SQL Server 2022 returns for it.

ODBC 18 sends `odbc_ver = 4`. The procedure answers the same shape for its default
version, so the argument is accepted and deliberately ignored.

```rust
fn sp_datatype_info_100(data_type: i32, _odbc_ver: i32) -> ResultSetData
```
