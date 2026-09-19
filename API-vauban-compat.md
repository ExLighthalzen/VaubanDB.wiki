# vauban-compat

Crate `vauban-compat`: what clients expect beyond T-SQL.

The server functions `@@VERSION`, `SERVERPROPERTY` and `DATABASEPROPERTYEX`, and the
ODBC type-info procedure `sp_datatype_info_100`. The version constants
([`PRODUCT_VERSION`], [`VERSION_BANNER`]) are re-exported from `session`, because
`compat` depends on it; [`register_functions`] registers the server functions into the
`sysfn` registry and the procedure dispatcher into `session`.

## Contents

- [`vauban_compat`](#module-vauban_compat)
- [`procedures`](#module-procedures)
- [`sp_datatype_info`](#module-sp_datatype_info)
- [`special_procs`](#module-special_procs)

## Module `vauban_compat`

**vauban_compat**



### `SystemProcResult`

*Struct*

Result of a compatibility procedure, before `session` turns it into TDS tokens.

**Fields:**
- `result_set: ResultSetData` - Metadata and rows of the single result set.
- `return_status: i32` - Stored-procedure return status.

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SystemProcResult) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SystemProcResult`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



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


## Module `procedures`

### `procedures::ProcAction`

*Enum*

What the session should do after a system procedure has been resolved.

**Variants:**
- `ExecuteSql{ statement: String, params: Vec<ProcParam> }` - `sp_executesql`: run a statement with bound parameters.
- `Prepare{ statement: String, params: Vec<vauban_parser::ParameterDeclaration>, handle_arg: usize, execute_with: Option<Vec<ProcParam>> }` - `sp_prepare` or `sp_prepexec`: prepare a handle, optionally executing once.
- `Execute{ handle: i32, params: Vec<ProcParam> }` - `sp_execute`: run a prepared handle with new parameter values.
- `Unprepare{ handle: i32 }` - `sp_unprepare`: drop a prepared handle.
- `Template{ sql: String, params: Vec<ProcParam> }` - Catalog procedure template (T-SQL batch on the current database).
- `Static{ columns: Vec<crate::sp_datatype_info::ResultColumn>, rows: Vec<Vec<vauban_types::Value>> }` - Static result set, such as `sp_datatype_info_100`.
- `Refuse(vauban_errors::SqlError)` - Known procedure deliberately refused (for example cursor RPCs).

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ProcAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ProcAction`



### `procedures::ProcParam`

*Struct*

One bound parameter of dynamic SQL, ready for the session to execute.

**Fields:**
- `name: String` - Parameter name, `@` included.
- `ty: vauban_types::TypeInfo` - Declared type.
- `value: vauban_types::Value` - Bound value.
- `output: bool` - True when the declaration or the call marked the parameter `OUTPUT`.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ProcParam`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ProcParam) -> bool`



### `procedures::normalize_procedure_name`

*Function*

Normalises a procedure name: strips brackets, keeps the last name part, lowercases.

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

### `sp_datatype_info::ResultColumn`

*Struct*

One result column, without any dependency on the TDS or session layers.

**Fields:**
- `name: String` - Column name, as SQL Server names it.
- `ty: vauban_types::TypeInfo` - SQL type, length, nullability and collation.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ResultColumn) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ResultColumn`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `sp_datatype_info::ResultSetData`

*Struct*

The single result set returned by `sp_datatype_info_100`.

**Fields:**
- `columns: Vec<ResultColumn>` - Result metadata.
- `rows: Vec<Vec<vauban_types::Value>>` - Rows.

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ResultSetData) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ResultSetData`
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


## Module `special_procs`

### `special_procs::ProcArg`

*Struct*

One argument of a system procedure call, as the session received it.

**Generic Parameters:**
- 'a

**Fields:**
- `name: Option<&'a str>` - Parameter name when the call used `@name = value`.
- `ty: &'a vauban_types::TypeInfo` - Declared type of the argument.
- `value: &'a vauban_types::Value` - Argument value.
- `output: bool` - True when the RPC marked the parameter as output.
- `default: bool` - True when the RPC marked the parameter as default.

**Traits:** Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ProcArg<'a>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ProcArg<'a>) -> bool`
