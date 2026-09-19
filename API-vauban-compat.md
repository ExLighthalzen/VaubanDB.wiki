# vauban-compat

Crate `vauban-compat`: what clients expect beyond T-SQL.

The server functions `@@VERSION`, `SERVERPROPERTY` and `DATABASEPROPERTYEX`, and the
ODBC type-info procedure `sp_datatype_info_100`. The version constants
([`PRODUCT_VERSION`], [`VERSION_BANNER`]) are re-exported from `session`, because
`compat` depends on it; [`register_functions`] registers the server functions into the
`sysfn` registry and the procedure dispatcher into `session`.

## Contents

- [`vauban_compat`](#module-vauban_compat)
- [`sp_datatype_info`](#module-sp_datatype_info)

## Module `vauban_compat`

**vauban_compat**



### `SystemProcResult`

*Struct*

Result of a compatibility procedure, before `session` turns it into TDS tokens.

**Fields:**
- `result_set: ResultSetData` - Metadata and rows of the single result set.
- `return_status: i32` - Stored-procedure return status.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SystemProcResult`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SystemProcResult) -> bool`



### `call_system_procedure`

*Function*

Looks up and executes the system procedure named by an RPC.

Names are ASCII case-insensitive; brackets and the optional `sys.` prefix are ignored.
Unknown names return `None`, allowing `session` to preserve error 2812.

```rust
fn call_system_procedure(name: &str, params: &[(Option<&str>, &vauban_types::Value)]) -> Option<SystemProcResult>
```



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


## Module `sp_datatype_info`

### `sp_datatype_info::ResultColumn`

*Struct*

One result column, without any dependency on the TDS or session layers.

**Fields:**
- `name: String` - Column name, as SQL Server names it.
- `ty: vauban_types::TypeInfo` - SQL type, length, nullability and collation.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ResultColumn`
- **PartialEq**
  - `fn eq(self: &Self, other: &ResultColumn) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `sp_datatype_info::ResultSetData`

*Struct*

The single result set returned by `sp_datatype_info_100`.

**Fields:**
- `columns: Vec<ResultColumn>` - Result metadata.
- `rows: Vec<Vec<vauban_types::Value>>` - Rows.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ResultSetData) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ResultSetData`



### `sp_datatype_info::sp_datatype_info_100`

*Function*

Answers one ODBC data-type code with the rows SQL Server 2022 returns for it.

ODBC 18 sends `odbc_ver = 4`. The procedure answers the same shape for its default
version, so the argument is accepted and deliberately ignored.

```rust
fn sp_datatype_info_100(data_type: i32, _odbc_ver: i32) -> ResultSetData
```
