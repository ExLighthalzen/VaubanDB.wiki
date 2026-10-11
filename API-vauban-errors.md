# vauban-errors

Crate `vauban-errors`: the single error type sent to SQL Server clients, its
`Result` alias, the informational message type and the internal error type.

Every error that reaches a client is a [`SqlError`] carrying a number, a severity and a
state, as SQL Server does. Errors that are not meant to
reach a client as-is (bugs, I/O failures) are [`InternalError`]s, converted to a generic
`SqlError` at the boundary. Low-severity notices (`PRINT`, textual ENVCHANGE) are
[`InfoMessage`]s.

The error catalogue (number → default severity, message template) is
[`message_template`]. The named constructors (`SqlError::invalid_object_name("dbo.t")`,
…) live in `constructors`; they are the only way other crates turn a template into a
final message, through the crate-private substitution of `format`.

## Contents

- [`catalog`](#module-catalog)
- [`catalog::ErrorBehavior`](#methods-of-catalogerrorbehavior)
- [`catalog::ErrorDef`](#methods-of-catalogerrordef)
- [`info`](#module-info)
- [`internal`](#module-internal)
- [`sql_error`](#module-sql_error)
- [`sql_error::SqlError`](#methods-of-sql_errorsqlerror)

## Module `catalog`

### `catalog::BatchErrorScope`

*Enum*

What SQL Server stops after an error raised while executing a statement, in two
families: the statement, or more.

The two-way view of [`ErrorScope`] that the interpreter of the executor reads:
[`ErrorScope::Statement`] maps to `Statement`, the three wider scopes to `Batch`.

**Variants:**
- `Statement` - Only the failing statement stops; a following statement in the batch still runs.
- `Batch` - The failing statement and everything after it in the batch stop.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &BatchErrorScope) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> BatchErrorScope`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `catalog::ErrorBehavior`

*Struct*

What an error does to the code that raised it and to the open transaction.

The default comes from the severity ([`ErrorBehavior::of_severity`]); an entry of the
catalogue that behaves otherwise carries its own value in [`ErrorDef::exception`].
Severity and state do not separate the families: 8134 and 245 are both severity 16,
state 1, while 8134 stops its statement and 245 stops the batch
(`tests::run_time_errors_of_one_severity_differ_in_scope`).

**Fields:**
- `scope: ErrorScope` - What the error stops, with `SET XACT_ABORT OFF`.
- `phase: ErrorPhase` - When the error is raised. The session does not read it yet: it describes the
- `dooms_transaction: bool` - Whether the error, caught by `TRY…CATCH` inside a transaction, leaves that
- `xact_abort_widens: bool` - Whether `SET XACT_ABORT ON` widens the error to the batch, the callers included,
- `rolls_back_transaction: bool` - Whether the error rolls the open transaction back by itself, `SET XACT_ABORT OFF`

**Methods:**

- `fn of_severity(severity: u8) -> Self` - The behaviour of an error of `severity` whose entry leaves `exception` to `None`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ErrorBehavior) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ErrorBehavior`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `catalog::ErrorDef`

*Struct*

The definition of one error: number, default severity, message template and what the
error stops.

`template` keeps its specifiers unsubstituted. See the module documentation for what
the catalogue does and does not carry.

**Fields:**
- `number: u32` - Error number.
- `severity: u8` - Default severity, `0..=25`.
- `template: &'static str` - Message template in English, specifiers left as-is.
- `exception: Option<ErrorBehavior>` - What the error stops, when it differs from the default of its severity

**Methods:**

- `fn behavior(self: &Self) -> ErrorBehavior` - What this error stops, its phase and its effect on the transaction: the entry's
- `fn batch_scope(self: &Self) -> BatchErrorScope` - [`ErrorDef::behavior`] read as a [`BatchErrorScope`].

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ErrorDef) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ErrorDef`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `catalog::ErrorPhase`

*Enum*

When an error is raised.

**Variants:**
- `Compilation` - While the statement is compiled: parsed, or its names resolved, including a name
- `Execution` - While the statement runs.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ErrorPhase) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ErrorPhase`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `catalog::ErrorScope`

*Enum*

How far an error stops the code that raised it.

A procedure, a dynamic text (`EXEC('…')`, `sp_executesql`) and a batch run on its own
are each a level; a call runs one level below its caller.

**Variants:**
- `Statement` - The failing statement stops; the next statement of its level runs
- `Level` - The level of the failing statement stops; the caller of a procedure or of a dynamic
- `Batch` - The batch stops, with the procedures and dynamic texts it called
- `Connection` - The connection is closed.

**Methods:**

- `fn stops_the_caller(self: Self) -> bool` - Whether an error of this scope, raised inside a procedure or a dynamic text, stops

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ErrorScope) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ErrorScope`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `catalog::error_behavior`

*Function*

What an error of `number` stops, read from the catalogue without building the error.

A number the catalogue does not hold, such as the internal error 50000, stops the
batch (`tests::an_uncatalogued_number_stops_the_batch`).

```rust
fn error_behavior(number: u32) -> ErrorBehavior
```



### `catalog::message_template`

*Function*

Looks up the catalogue entry for `number`.

Returns `None` for numbers VaubanDB does not raise. Binary search: the catalogue is
sorted by number, which `tests::catalog_is_sorted_and_unique` enforces.

```rust
fn message_template(number: u32) -> Option<&'static ErrorDef>
```


## Methods of `catalog::ErrorBehavior`

### `catalog::ErrorBehavior::of_severity`

*Function*

The behaviour of an error of `severity` whose entry leaves `exception` to `None`.

- `0..=10`: an informational message; it stops nothing.
- `15`: a syntax error, found while the statement is compiled. It stops its level
  and leaves the transaction committable; in the reference behaviour,
  `SET XACT_ABORT ON` does not widen it (see [`ErrorBehavior::xact_abort_widens`]
  for what the session does today).
- `11..=14` and `16..=19`: a run-time error that stops the batch and dooms the
  transaction. This default is provisional for the compilation errors of these
  severities whose entry leaves `exception` to `None`: the binding errors characterised so far
  stop their level instead and carry their own exception
  (`tests::known_errors_carry_their_behaviour`).
- `20..`: a fatal error; it closes the connection.

`tests::default_behaviour_follows_the_severity` pins one severity of each band.

```rust
fn of_severity(severity: u8) -> Self
```


## Methods of `catalog::ErrorDef`

### `catalog::ErrorDef::behavior`

*Function*

What this error stops, its phase and its effect on the transaction: the entry's
[`ErrorDef::exception`], or the default of its severity.

```rust
fn behavior(self: &Self) -> ErrorBehavior
```


## Module `info`

### `info::InfoMessage`

*Struct*

A low-severity message sent to a client without failing the batch: `PRINT` output,
textual ENVCHANGE notices, `RAISERROR` with severity `<= 10`.

The module `tds` encodes it in the INFO token (`[MS-TDS]` 2.2.7.12), whose `Class`
field carries [`severity`](Self::severity).

**Fields:**
- `number: u32` - Message number (e.g. `0` for `PRINT`, `5701` for a database context change).
- `severity: u8` - Severity, `0..=10`. Anything above `10` is an error and must be a
- `state: u8` - State, `1..=255`.
- `message: String` - Final message text, in English, with all arguments already substituted.
- `line: u32` - Line that produced the message, 1-based; `0` when unknown. Inside a procedure, the
- `procedure: Option<String>` - Name of the procedure that sent the message, `None` outside a procedure, including

**Methods:**

- `fn null_eliminated() -> Self` - Message 8153, severity 10, state 1: an aggregate skipped at least one `NULL`.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &InfoMessage) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> InfoMessage`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `internal`

### `internal::InternalError`

*Enum*

An error internal to the engine: a bug, a storage corruption or an I/O failure.

These have no SQL Server equivalent and carry no error number. They are converted
into a generic [`SqlError`] at the session boundary (see the `From` impl below).

Not `Clone` nor `PartialEq`: [`std::io::Error`] supports neither.

**Variants:**
- `Io(std::io::Error)` - An I/O failure from the operating system (file, socket).
- `Corruption(String)` - On-disk or in-memory data that violates a storage invariant.
- `Bug(String)` - A programming error: a state the code assumed impossible.

**Trait Implementations:**

- **From**
  - `fn from(source: std::io::Error) -> Self`
- **Display**
  - `fn fmt(self: &Self, __formatter: & mut ::core::fmt::Formatter) -> ::core::fmt::Result`
- **Error**
  - `fn source(self: &Self) -> ::core::option::Option<&dyn ::thiserror::__private20::Error>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `sql_error`

### `sql_error::SqlError`

*Struct*

An error destined to a SQL Server client.

Carries the four attributes every SQL Server error has (number, severity, state,
message) plus the position information the client displays (line, procedure). The
module `tds` encodes these fields as-is in the ERROR token (`[MS-TDS]` 2.2.7.10);
this type formats nothing for the wire.

Fields are public on purpose: other crates build `SqlError`s by struct literal in
their tests.

**Fields:**
- `number: u32` - Error number (e.g. `2627` for a unique-key violation). Numbers below 50000 are
- `severity: u8` - Severity level, `0..=25`. Levels `0..=10` are informational and are normally
- `state: u8` - State, `1..=255`: distinguishes the code paths that raise the same number.
- `message: String` - Final message text, in English, with all arguments already substituted.
- `line: u32` - Line in the batch that raised the error, 1-based; `0` when unknown.
- `procedure: Option<String>` - Name of the stored procedure or trigger that raised the error, if any.

**Methods:**

- `fn incorrect_syntax_near(token: &str, line: u32) -> Self` - Error 102, severity 15, state 1: the parser met an
- `fn invalid_object_name(name: &str) -> Self` - Error 208, severity 16, state 1: a table, view or
- `fn parameters_supplied_to_non_function(name: &str) -> Self` - Error 215, severity 16, state 1: arguments were supplied to an object that is not
- `fn invalid_column_name(name: &str) -> Self` - Error 207, severity 16, state 1: a column referenced
- `fn cannot_insert_null(col: &str, table: &str, statement: &str) -> Self` - Error 515, severity 16, state 2: an `INSERT` or
- `fn unique_violation(constraint_kind: &str, constraint: &str, table: &str, key: &str) -> Self` - Error 2627, severity 14, state 1: an `INSERT` or
- `fn duplicate_key_index(table: &str, index: &str, key: &str) -> Self` - Error 2601, severity 14, state 1: an `INSERT` or
- `fn fk_violation(statement: &str, constraint_kind: &str, constraint: &str, db: &str, table: &str, column: Option<&str>) -> Self` - Error 547, severity 16, state 0: a DML statement
- `fn login_failed(user: &str) -> Self` - Error 18456, severity 14, state 1: authentication
- `fn database_not_found(name: &str) -> Self` - Error 911, severity 16, state 1: `USE <name>` names a
- `fn cannot_open_database(db: &str) -> Self` - Error 4060, severity 11, state 1: the database
- `fn procedure_not_found(name: &str) -> Self` - Error 2812, severity 16, state 62: `EXEC` or an RPC names a stored procedure that
- `fn procedure_expects_parameter(procedure: &str, parameter: &str) -> Self` - Error 201, severity 16, state 10: `EXEC` or an RPC calls `procedure` without the
- `fn too_many_arguments(procedure: &str) -> Self` - Error 8144, severity 16, state 2: the call gives more arguments than the procedure
- `fn not_a_parameter(parameter: &str, procedure: &str) -> Self` - Error 8145, severity 16, state 1: `parameter` is not a parameter of `procedure`.
- `fn no_parameter_but_arguments(procedure: &str) -> Self` - Error 8146, severity 16, state 1: a procedure that declares no parameter was called
- `fn positional_after_named(position: i64) -> Self` - Error 119, severity 15, state 1: a positional argument follows a named one, at
- `fn output_on_a_constant() -> Self` - Error 179, severity 15, state 1: `OUTPUT` was written on a constant.
- `fn procedure_expects_type(parameter: &str, ty: &str) -> Self` - Error 214, severity 16, state 2: `procedure` was passed `parameter`, whose type is not
- `fn parameter_not_supplied(query: &str, parameter: &str) -> Self` - Error 8178, severity 16, state 1: the parameter list of `sp_executesql` declares
- `fn prepared_statement_not_found(handle: i64) -> Self` - Error 8179, severity 16, state 4: `handle` names no prepared statement of this session.
- `fn statement_could_not_be_prepared() -> Self` - Error 8180, severity 16, state 1: the statement given to `sp_prepare` or
- `fn exec_procedure_name_not_character() -> Self` - Error 8199, severity 16, state 1 (`DECLARE @t int; EXEC @t;`): `EXECUTE` names a
- `fn object_missing_in_database(object: &str, database: &str) -> Self` - Error 15009, severity 16, state 1: `object` does not exist in `database`.
- `fn help_database_not_found(database: &str) -> Self` - Error 15010, severity 16, state 1: `sp_helpdb` names a database that does not exist.
- `fn conversion_failed(from: &str, value: &str, to: &str) -> Self` - Error 245, severity 16, state 1: an implicit or
- `fn error_converting_data_type(from: &str, to: &str) -> Self` - Error 8114, severity 16 (`SELECT CAST('abc' AS bigint);`): a conversion between two
- `fn conversion_failed_datetime() -> Self` - Error 241, severity 16, state 1: a character string
- `fn converting_datetime_from_binary() -> Self` - Error 210, severity 16, state 1: a binary value is out of range for a legacy date
- `fn arithmetic_overflow(from: &str, to: &str) -> Self` - Error 8115, severity 16, state 2: a value of type
- `fn divide_by_zero() -> Self` - Error 8134, severity 16, state 1: a division whose
- `fn unclosed_quotation_mark(text: &str, line: u32) -> Self` - Error 105, severity 15, state 1 (`SELECT 'abc;`): a character string literal is not
- `fn missing_end_comment_mark(line: u32) -> Self` - Error 113, severity 15, state 1 (`SELECT 1 /* oops`): a block comment is not closed
- `fn incorrect_syntax_near_keyword(keyword: &str, line: u32) -> Self` - Error 156, severity 15, state 1 (`SELECT FROM t;`): the parser met a reserved
- `fn with_after_unterminated_statement(line: u32) -> Self` - Error 319, severity 15, state 1 (`SELECT 1 AS x` then, on the next line, `WITH s AS
- `fn nested_too_deeply(line: u32) -> Self` - Error 191, severity 15, state 1 (`SELECT ((…1016 parentheses…1…));`): the batch
- `fn out_of_range_conversion(from: &str, to: &str) -> Self` - Error 242, severity 16, state 3
- `fn overflow_for_data_type(ty: &str, value: i64) -> Self` - Error 220, severity 16, state 2 (`SELECT CAST(300 AS tinyint);`): an integral value
- `fn overflow_for_type(ty: &str, value: f64) -> Self` - Error 232, severity 16, state 2 (`SELECT CAST(1e40 AS real);`): a floating-point
- `fn invalid_collation(name: &str) -> Self` - Error 448, severity 16, state 1 (`SELECT 'a' COLLATE Klingon_CI_AS;`): the collation
- `fn unresolved_collation(ty: &str, first: &str, second: &str, operator: &str) -> Self` - Error 457, severity 16, state 1 (`SELECT cs + ci FROM dbo.t;` over two columns of
- `fn collation_conflict(first: &str, second: &str, operation: &str) -> Self` - Error 468, severity 16, state 9 (`SELECT 1 FROM dbo.t WHERE cs = ci;` over two columns
- `fn conversion_failed_guid() -> Self` - Error 8169, severity 16, state 2 (`SELECT CAST('a' AS uniqueidentifier);`): a
- `fn unsupported_convert_style(style: i32, from: &str, to: &str) -> Self` - Error 9809, severity 16, state 1
- `fn string_or_binary_truncated() -> Self` - Error 8152, severity 16, state 17: a temporal value cannot fit the binary
- `fn string_or_binary_data_truncated(table: &str, column: &str, truncated_value: &str) -> Self` - Error 2628, severity 16, state 1: an `INSERT` or `UPDATE` assigns a value that
- `fn explicit_conversion_not_allowed(from: &str, to: &str) -> Self` - Error 529, severity 16, state 1
- `fn implicit_conversion_not_allowed(from: &str, to: &str) -> Self` - Error 257, severity 16, state 3
- `fn operand_type_clash(left: &str, right: &str) -> Self` - Error 206, severity 16, state 2 (`SELECT CAST(GETDATE() AS date) + 1;`): two
- `fn function_arg_count(name: &str, n: u8) -> Self` - Error 174, severity 15, state 1 (`SELECT LEN();`): a built-in function was called
- `fn function_arg_count_range(name: &str, min: u8, max: u8) -> Self` - Error 189, severity 15, state 1 (`SELECT ROUND(1);`): same as
- `fn invalid_argument_type(ty: &str, position: u8, function: &str) -> Self` - Error 8116, severity 16, state 1 (`SELECT LEN(CAST('1' AS xml));`): the argument at
- `fn invalid_length_parameter(function: &str) -> Self` - Error 536, severity 16: a length or a start position passed to a string function is
- `fn runtime_length_parameter(function: &str, unicode: bool) -> Self` - The run-time form of the length check, reached when the length is not a folded
- `fn datetime_overflow(ty: &str) -> Self` - Error 517, severity 16, for a `DATEADD` overflow at the bound of the final type: 1
- `fn smalldatetime_intermediate_overflow() -> Self` - Error 517, severity 16, state 1 on the intermediate overflow in
- `fn eomonth_overflow() -> Self` - Error 517, severity 16, state 1 on `SELECT EOMONTH('9999-12-31', 1);`
- `fn invalid_function_parameter(position: u8, function: &str) -> Self` - Error 1023, severity 15, state 1 on `SELECT DATEPART('year', GETDATE());`
- `fn datediff_datepart_not_supported(datepart: &str, start: &str, end: &str) -> Self` - Error 9806, severity 16, state 0 on `SELECT DATEDIFF(iso_week,
- `fn datediff_overflow() -> Self` - Error 535, severity 16, state 0
- `fn datepart_not_supported(datepart: &str, function: &str, ty: &str) -> Self` - Error 9810, severity 16 (`SELECT DATEADD(hour, 1, CAST('2020-01-01' AS date));`):
- `fn not_a_recognized_option(value: &str, option_kind: &str) -> Self` - Error 155, severity 15, state 1 (`SELECT DATEPART(bogus, GETDATE());`): a keyword
- `fn invalid_floating_point_operation() -> Self` - Error 3623, severity 16, state 1 (`SELECT LOG(-1);`): a mathematical function was
- `fn coalesce_all_null() -> Self` - Error 4127, severity 16, state 1 (`SELECT COALESCE(NULL, NULL);`): every argument of
- `fn cannot_construct_type(ty: &str) -> Self` - Error 289, severity 16, state 1 for `date` (`SELECT DATEFROMPARTS(2020,99,1);`),
- `fn not_a_recognized_name(name: &str, kind: &str) -> Self` - Error 195, severity 15, state 10 (`SELECT NO_SUCH_FN(1);`): a name used as a
- `fn invalid_operand_type(ty: &str, operator: &str) -> Self` - Error 8117, severity 16, state 1 (`SELECT ~CAST(1.5 AS float);`): an operator has no
- `fn break_without_while() -> Self` - Error 135, severity 15, state 1 (`BREAK;` outside a `WHILE`): a BREAK statement
- `fn goto_label_not_declared(label: &str) -> Self` - Error 133, severity 15, state 1 (`GOTO skipit;` in a batch whose labels do not
- `fn continue_without_while() -> Self` - Error 136, severity 15, state 1 (`CONTINUE;` outside a `WHILE`): a CONTINUE
- `fn non_boolean_expression(near: &str) -> Self` - Error 4145, severity 15, state 1 (`IF 1 SELECT 1;`): a place that requires a
- `fn return_with_value_outside_procedure() -> Self` - Error 178, severity 15, state 1 (`RETURN 1;` outside a procedure): a RETURN
- `fn cannot_find_data_type(position: u32, name: &str) -> Self` - Error 2715, severity 16, state 3 (`DECLARE @x foo;`): a declaration names a type
- `fn cannot_find_data_type_in_table(position: u32, name: &str) -> Self` - Error 2715, severity 16, state 6 (`CREATE TABLE t_unknown (a foo);`): the column
- `fn type_does_not_allow_length(position: u32, name: &str) -> Self` - Error 2716, severity 16 (`DECLARE @v sysname(10);`, state 3): a type with no
- `fn must_declare_scalar_variable(name: &str) -> Self` - Error 137, severity 15, state 2 (`SELECT @x;`): a batch **reads** a variable it
- `fn variable_already_declared(name: &str) -> Self` - Error 134, severity 15, state 1 (`DECLARE @x int; DECLARE @x int;`): a batch
- `fn must_declare_scalar_variable_assigned(name: &str) -> Self` - Error 137, severity 15, state 1 (`SELECT @x = 1;`): a batch **assigns** a variable
- `fn stack_limit_reached() -> Self` - Error 8631, severity 17, state 1 (`SELECT 1 + 1 + ... ;`, 20 000 terms): a flat
- `fn insufficient_result_space_money(to: &str) -> Self` - Error 237, severity 16 (`SELECT CAST(CAST(300000 AS money) AS smallmoney);`): a
- `fn number_out_of_numeric_range(text: &str) -> Self` - Error 1007, severity 15, state 1: a numeric literal needs more than the 38 digits
- `fn float_out_of_range(text: &str) -> Self` - Error 168, severity 15, state 1
- `fn invalid_money_value(text: &str) -> Self` - Error 151, severity 15, state 1
- `fn conversion_overflowed_int(from: &str, text: &str) -> Self` - Error 248, severity 16, state 1 (`SELECT CAST('99999999999' AS int);`): a value of
- `fn conversion_overflowed_small_int(from: &str, text: &str, column: &str) -> Self` - Error 244, severity 16: a value of type `from` is a well-formed integer but too
- `fn char_to_money_syntax() -> Self` - Error 235, severity 16, state 0 (`SELECT CAST('abc' AS money);`): a character value
- `fn arithmetic_overflow_to_numeric(from: &str) -> Self` - Error 8115, severity 16, towards `numeric`: a value of type `from` has an integer
- `fn collate_on_non_string(ty: &str) -> Self` - Error 447, severity 16, state 0
- `fn top_negative() -> Self` - Error 127, severity 15, state 1 (`SELECT TOP (-1) 1;`): a `TOP` or `FETCH` row
- `fn top_null() -> Self` - Error 1060, severity 15, state 1 (`SELECT TOP (NULL) 1;`): a `TOP` or `FETCH` row
- `fn select_star_without_from() -> Self` - Error 263, severity 16, state 1 (`SELECT *;`): a `SELECT *` has no `FROM` clause.
- `fn size_out_of_range(size: u32, kind: &str, name: &str, maximum: u32) -> Self` - Error 131, severity 15: the size given to a type or to a column exceeds what any
- `fn invalid_escape(escape: &str, predicate: &str) -> Self` - Error 506, severity 16, state 1
- `fn incompatible_types_for_operator(left: &str, right: &str, operator: &str) -> Self` - Error 402, severity 16, state 1 (`SELECT CAST(1 AS bit) + CAST(1 AS bit);`): an
- `fn insufficient_result_space_money_to(to: &str) -> Self` - Error 234, severity 16, state 2
- `fn insufficient_result_space_smallmoney_to(to: &str) -> Self` - Error 292, severity 16, state 2
- `fn insufficient_result_space_guid() -> Self` - Error 8170, severity 16, state 2
- `fn nullif_first_argument_null() -> Self` - Error 4151, severity 16, state 1 (`SELECT NULLIF(NULL, 1);`): the first argument of
- `fn arithmetic_overflow_from(from: &str, to: &str) -> Self` - Error 8115, severity 16, with the state SQL Server sends for the (`from`, `to`)
- `fn overflow_for_data_type_from(from: &str, ty: &str, value: i64) -> Self` - Error 220, severity 16, with the state SQL Server sends for the (`from`, `ty`)
- `fn overflow_for_type_from(from: &str, ty: &str, value: f64) -> Self` - Error 232, severity 16, with the state SQL Server sends for the (`from`, `ty`)
- `fn convert_specification_size_out_of_range(size: u32, name: &str, maximum: u32) -> Self` - Error 131, severity 16, state 1 (`SELECT CAST(1 AS nvarchar(5000));`): the size
- `fn scale_greater_than_precision() -> Self` - Error 192, severity 15, state 1 (`DECLARE @v decimal(5,6);`): a `decimal` or
- `fn invalid_length_or_precision(line: u32, specification: u32) -> Self` - Error 1001, severity 15, state 1 (`DECLARE @v varchar(0);`): a length or a
- `fn invalid_scale(line: u32, scale: u32) -> Self` - Error 1002, severity 15, state 1 (`DECLARE @v time(8);`): the scale of a
- `fn type_size_out_of_range(size: u32, name: &str, maximum: u32) -> Self` - Error 2717, severity 16, state 1 (`DECLARE @v decimal(39,2);`): the size given to
- `fn parameter_size_out_of_range(size: u32, name: &str, maximum: u32) -> Self` - Error 2717, severity 16, state 2 (`DECLARE @v nvarchar(5000);`): same ceiling as
- `fn precision_greater_than_maximum(position: u32, precision: u32, maximum: u32) -> Self` - Error 2750, severity 16, state 1 (`DECLARE @v float(54);`): the precision of a
- `fn not_a_defined_system_type(name: &str) -> Self` - Error 243, severity 16, state 1 (`SELECT CAST(1 AS foo);`): the target of a `CAST`
- `fn conversion_failed_smalldatetime() -> Self` - Error 295, severity 16, state 3
- `fn cannot_find_column_or_function(name: &str) -> Self` - Error 4121, severity 16, state 1 (`SELECT dbo.LEN(1);`): a call names a function
- `fn multi_part_identifier(name: &str) -> Self` - Error 4104, severity 16, state 1 (`SELECT t.c;`): a column is reached through a
- `fn top_with_ties_without_order_by() -> Self` - Error 1062, severity 15, state 1 (`SELECT TOP (1) WITH TIES 1 AS c;`): a
- `fn column_prefix_does_not_match(prefix: &str) -> Self` - Error 107, severity 15, state 1 (`SELECT t.*;`): a qualified wildcard names a
- `fn too_many_column_prefixes(name: &str) -> Self` - Error 117, severity 15, state 1 (`SELECT a.b.c.d.*;`): a column name carries more
- `fn invalid_style_number(style: i32, from: &str) -> Self` - Error 281, severity 16, state 1
- `fn input_does_not_follow_style(style: i32) -> Self` - Error 9807, severity 16, state 0
- `fn percent_out_of_range() -> Self` - Error 1031, severity 15, state 1 (`SELECT TOP (101) PERCENT 1;`): the percentage of
- `fn top_invalid_value() -> Self` - Error 1014, severity 15, state 1 (`SELECT TOP (NULL) PERCENT 1;`): a
- `fn invalid_escape_unicode(escape: &str, predicate: &str) -> Self` - Error 506, severity 16, state 2
- `fn database_already_exists(name: &str) -> Self` - Error 1801, severity 16, state 3 (`CREATE DATABASE master;`): `CREATE DATABASE`
- `fn object_already_exists(name: &str) -> Self` - Error 2714, severity 16, state 6 (`CREATE TABLE t (a int);` twice): a
- `fn duplicate_column_name(column: &str, table: &str) -> Self` - Error 2705, severity 16, state 3 (`CREATE TABLE t_dup (a int, a int);`): a
- `fn cannot_drop(action: &str, kind: &str, name: &str) -> Self` - Error 3701, severity 11 (`DROP TABLE nope;`): a `DROP` names an object that is not
- `fn cannot_drop_system_database(name: &str) -> Self` - Error 3708, severity 16, state 4 (`DROP DATABASE master;`): a `DROP DATABASE` names
- `fn statement_not_allowed_in_transaction(statement: &str) -> Self` - Error 226, severity 16, state 5 for `CREATE DATABASE`
- `fn drop_database_in_transaction() -> Self` - Error 574, severity 16, state 0 (`BEGIN TRANSACTION; DROP DATABASE d;`): a
- `fn ambiguous_column_name(name: &str) -> Self` - Error 209, severity 16, state 1 (`SELECT c FROM (SELECT 1 AS c) AS x CROSS JOIN
- `fn only_one_expression_in_subquery() -> Self` - Error 116, severity 16, state 1 (`SELECT 1 WHERE 1 = (SELECT a, b FROM dbo.t2);`):
- `fn assignment_mixed_with_data_retrieval() -> Self` - Error 141, severity 15, state 1 (`DECLARE @x int; SELECT @x = a, b FROM dbo.t2;`):
- `fn nested_aggregate() -> Self` - Error 130, severity 15, state 1 (`SELECT SUM(COUNT(*)) FROM dbo.t2;`): an
- `fn aggregate_in_group_by() -> Self` - Error 144, severity 15, state 1 (`SELECT a FROM dbo.t2 GROUP BY SUM(b);`): a
- `fn aggregate_in_where() -> Self` - Error 147, severity 15, state 1 (`SELECT a FROM dbo.t2 WHERE COUNT(*) > 1;`): a
- `fn order_by_item_not_in_distinct_select_list() -> Self` - Error 145, severity 15, state 1 (`SELECT DISTINCT a FROM dbo.t2 ORDER BY b;`): an
- `fn set_operator_column_count_mismatch() -> Self` - Error 205, severity 16, state 1
- `fn nesting_level_exceeded(limit: u32) -> Self` - Error 217, severity 16, state 1: a call would open a level past `limit`, the
- `fn transaction_count_after_execute(previous: i64, current: i64) -> Self` - Error 266, severity 16, state 2
- `fn subquery_returned_more_than_one_value() -> Self` - Error 512, severity 16, state 1 (`SELECT (SELECT a FROM dbo.tv);` over two rows): a
- `fn column_name_not_permitted(name: &str) -> Self` - Error 128, severity 15, state 1 (`CREATE TABLE dbo.t (a int, b int DEFAULT a);`): a
- `fn subquery_not_allowed_here() -> Self` - Error 1046, severity 15, state 1
- `fn conflicting_locking_hints() -> Self` - Error 1047, severity 15, state 1
- `fn nolock_not_allowed_on_target() -> Self` - Error 1065, severity 15, state 1 (`UPDATE dbo.lone WITH (NOLOCK) SET a = 1;`):
- `fn foreign_key_references_invalid_column(constraint: &str, column: &str, table: &str) -> Self` - Error 1769, severity 16, state 1
- `fn no_matching_key_in_referenced_table(referenced_table: &str, constraint: &str) -> Self` - Error 1776, severity 16, state 0
- `fn cannot_drop_referenced_object(name: &str) -> Self` - Error 3726, severity 16, state 1 (`DROP TABLE dbo.parent;` while another table
- `fn constraint_not_on_table(name: &str) -> Self` - Error 3728, severity 16, state 1 (`ALTER TABLE dbo.t DROP CONSTRAINT nosuch;`
- `fn snapshot_isolation_not_allowed(database: &str) -> Self` - Error 3952, severity 16, state 1 (`SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
- `fn cannot_truncate_referenced_table(name: &str) -> Self` - Error 4712, severity 16, state 1 (`TRUNCATE TABLE dbo.parent;` while another table
- `fn cannot_add_column_to_non_empty_table(column: &str, table: &str) -> Self` - Error 4901, severity 16, state 1 (`ALTER TABLE dbo.notempty ADD b int NOT NULL;`
- `fn cannot_find_object_to_alter_table(name: &str) -> Self` - Error 4902, severity 16, state 1 (`ALTER TABLE dbo.nosuch ADD c int NULL;` when
- `fn alter_table_drop_column_missing(column: &str, table: &str) -> Self` - Error 4924, severity 16, state 1 (`ALTER TABLE dbo.t DROP COLUMN nosuch;` when
- `fn object_depends_on_column(object_kind: &str, object: &str, column: &str) -> Self` - Error 5074, severity 16, state 1 (`ALTER TABLE dbo.ix_t DROP COLUMN b;` after
- `fn identity_insert_requires_column_list(table: &str) -> Self` - Error 8101, severity 16, state 1 (`INSERT INTO dbo.ident VALUES (5, 1);` on a table
- `fn cannot_update_identity_column(column: &str) -> Self` - Error 8102, severity 16, state 1 (`UPDATE dbo.ident SET id = 2;` where `id` is an
- `fn identity_insert_already_on(database: &str, schema: &str, table: &str, refused: &str) -> Self` - Error 8107, severity 16, state 1
- `fn identity_insert_table_has_no_identity(name: &str) -> Self` - Error 8106, severity 16, state 1 (`SET IDENTITY_INSERT dbo.plain ON` on a table
- `fn cannot_find_object_for_identity_insert(name: &str) -> Self` - Error 1088, severity 16, state 11 (`SET IDENTITY_INSERT dbo.nosuch ON` when the
- `fn cannot_update_computed_column(column: &str) -> Self` - Error 271, severity 16, state 1 (`UPDATE dbo.tc SET c = 1;` where `c` is a computed
- `fn column_invalid_in_having(table: &str, column: &str) -> Self` - Error 8121, severity 16, state 1
- `fn column_count_does_not_match_table() -> Self` - Error 213, severity 16, state 1 (`INSERT INTO dbo.t2 VALUES (1);` on a two-column
- `fn identity_insert_is_off(table: &str) -> Self` - Error 544, severity 16, state 1
- `fn more_columns_than_values() -> Self` - Error 109, severity 15, state 1 (`INSERT INTO dbo.t2 (a, b) VALUES (1);`): the
- `fn more_values_than_columns() -> Self` - Error 110, severity 15, state 1 (`INSERT INTO dbo.t2 (a) VALUES (1, 2);`): the
- `fn select_list_shorter_than_insert_list() -> Self` - Error 120, severity 15, state 1 (`INSERT INTO dbo.t2 (a, b) SELECT 1;`): the
- `fn select_list_longer_than_insert_list() -> Self` - Error 121, severity 15, state 1 (`INSERT INTO dbo.t2 (a) SELECT 1, 2;`): the select
- `fn column_specified_more_than_once(column: &str) -> Self` - Error 264, severity 16, state 1 (`INSERT INTO dbo.t2 (a, a) VALUES (1, 2);`): a
- `fn default_or_null_as_identity_value() -> Self` - Error 339, severity 16, state 1 (`INSERT INTO dbo.ident (id, v) VALUES (NULL, 1);`
- `fn table_value_constructor_rows_differ() -> Self` - Error 10709, severity 16, state 1 (`INSERT INTO dbo.t2 (a, b) VALUES (1, 2), (3);`):
- `fn deadlock_victim(process_id: i64, resource: &str) -> Self` - Error 1205, severity 13, state 51: this session was picked as the victim of a
- `fn lock_request_timeout_on_row() -> Self` - Error 1222, severity 16, state 51: a wait for a **row** lock hit `LOCK_TIMEOUT`.
- `fn lock_request_timeout_on_object() -> Self` - Error 1222, severity 16, state 56: a wait for an **object** lock hit
- `fn commit_without_begin() -> Self` - Error 3902, severity 16, state 1 (`COMMIT TRANSACTION;` outside any transaction):
- `fn rollback_without_begin() -> Self` - Error 3903, severity 16, state 1 (`ROLLBACK TRANSACTION;` outside any
- `fn failed_to_resume_transaction(descriptor: u64) -> Self` - Error 3971, severity 16, state 1: a batch carries a transaction descriptor the
- `fn invalid_transaction_descriptor() -> Self` - Error 3989, severity 16, state 1: a request arrived without the transaction
- `fn snapshot_update_conflict(table: &str, database: &str) -> Self` - Error 3960, severity 16, state 2: a snapshot transaction met a row another
- `fn column_invalid_in_select_list(table: &str, column: &str) -> Self` - Error 8120, severity 16, state 1 (`SELECT a, b FROM dbo.t2 GROUP BY a;`): a select
- `fn multiple_primary_keys(table: &str) -> Self` - Error 8110, severity 16, state 0: a `CREATE TABLE` declares two `PRIMARY KEY`
- `fn primary_key_on_nullable_column(table: &str) -> Self` - Error 8111, severity 16, state 1: a `PRIMARY KEY` names a column that is declared
- `fn multiple_clustered_index_constraints(table: &str) -> Self` - Error 8112, severity 16, state 0: one `CREATE TABLE` declares two clustered
- `fn more_than_one_clustered_index(table_name: &str, existing_index: &str) -> Self` - Error 1902, severity 16, state 3: a `CREATE CLUSTERED INDEX` meets a clustered
- `fn column_does_not_exist_in_target(column: &str) -> Self` - Error 1911, severity 16, state 1: an index or a key names a column the target does
- `fn index_name_already_exists(index: &str, table: &str) -> Self` - Error 1913, severity 16, state 1: a `CREATE INDEX` reuses a name the table already
- `fn duplicate_column_in_index(column: &str) -> Self` - Error 1909, severity 16, state 1: the **key** list of an index or of a key
- `fn duplicate_column_in_included_columns(column: &str) -> Self` - Error 1909, severity 16, state 2: the `INCLUDE` list of an index repeats a column
- `fn could_not_create_constraint_or_index() -> Self` - Error 1750, severity 16, state 0: the summary the server appends after the error
- `fn default_on_identity_column(table: &str, column: &str) -> Self` - Error 1754, severity 16, state 0 (`CREATE TABLE dbo.t (a int IDENTITY DEFAULT 1);`):
- `fn duplicate_name_in_this_context(name: &str) -> Self` - Error 8168, severity 16, state 0: one statement creates two constraints of the
- `fn duplicate_index_name_in_this_context(name: &str) -> Self` - Error 8168, severity 16, state 1: one `CREATE TABLE` creates two indexes of the
- `fn cannot_drop_constraint_index(index: &str, constraint_kind: &str) -> Self` - Error 3723, severity 16, state 4 or 5: a `DROP INDEX` names the index a key
- `fn cannot_create_index_on_view(view: &str) -> Self` - Error 1939, severity 16, state 1: a `CREATE INDEX` targets a view that is not
- `fn cannot_find_object_to_index(name: &str) -> Self` - Error 1088, severity 16, state 12: a `CREATE INDEX` names a table or a view that
- `fn invalid_identity_column_type(column: &str) -> Self` - Error 2749, severity 16, state 2: an `IDENTITY` column is declared with a type
- `fn identity_on_nullable_column(column: &str, table: &str) -> Self` - Error 8147, severity 16, state 1: an `IDENTITY` column is declared `NULL`.
- `fn multiple_column_defaults(column: &str, table: &str) -> Self` - Error 8148, severity 16, state 0
- `fn invalid_object_name_of_another_type(name: &str) -> Self` - Error 208, severity 16, state 3: a name resolves to an object that is not a table
- `fn collate_on_non_string_column(ty: &str) -> Self` - Error 447, severity 16, state 1: a `COLLATE` clause written in a column definition
- `fn must_declare_table_variable(name: &str) -> Self` - Error 1087, severity 15, state 2: a statement reads or writes a table variable
- `fn linked_server_not_found(server: &str) -> Self` - Error 7202, severity 11, state 2: the first part of a four-part name is not a
- `fn duplicate_correlation_name(name: &str) -> Self` - Error 1011, severity 16, state 1: two sources of one `FROM` clause carry the same
- `fn correlation_name_is_a_table_name(alias: &str, table: &str) -> Self` - Error 1012, severity 16, state 1: the alias of one source of a `FROM` clause is the
- `fn same_exposed_names(first: &str, second: &str) -> Self` - Error 1013, severity 16, state 1: two sources of one `FROM` clause expose the same
- `fn table_is_ambiguous(name: &str) -> Self` - Error 8154, severity 16, state 1: the target of an `UPDATE` or of a `DELETE`
- `fn no_column_name_in_derived_table(position: i64, name: &str) -> Self` - Error 8155, severity 16, state 2: a column of a derived table has no name.
- `fn object_or_column_name_missing() -> Self` - Error 1038, severity 15, state 4: a name or an alias is empty, or a delimiter is
- `fn identifier_too_long(start: &str, maximum: u32) -> Self` - Error 103, severity 15, state 4: an identifier is longer than the maximum.
- `fn number_too_long(start: &str, maximum: u32) -> Self` - Error 103, severity 15, state 5: a number literal is longer than the maximum.
- `fn money_literal_too_long(start: &str, maximum: u32) -> Self` - Error 103, severity 15, state 6: a money literal is longer than the maximum.
- `fn database_does_not_exist(name: &str) -> Self` - Error 2702, severity 16, state 2: a statement names a database that does not exist
- `fn cannot_find_object_to_truncate(name: &str) -> Self` - Error 4701, severity 16, state 1: a `TRUNCATE TABLE` names a table that does not
- `fn cannot_open_login_database(requested: &str, default_database: &str) -> Self` - Error 4063, severity 11, state 1: the login asked for a database it cannot open and
- `fn derived_table_more_columns_than_column_list(alias: &str) -> Self` - Error 8158, severity 16, state 1 (`SELECT 1 FROM (SELECT 1 AS c, 2 AS d) AS t(x);`):
- `fn derived_table_fewer_columns_than_column_list(alias: &str) -> Self` - Error 8159, severity 16, state 1 (`SELECT 1 FROM (SELECT 1 AS c) AS t(x, y);`):
- `fn new<impl Into<String>>(number: u32, severity: u8, state: u8, message: impl Trait) -> Self` - Builds an error with `line` set to `0` and no `procedure`.
- `fn with_line(self: Self, line: u32) -> Self` - Sets the 1-based line in the batch that raised the error.
- `fn with_procedure<impl Into<String>>(self: Self, name: impl Trait) -> Self` - Sets the name of the stored procedure or trigger that raised the error.
- `fn batch_scope(self: &Self) -> crate::BatchErrorScope` - What this error stops when it is raised during statement execution.

**Traits:** Error, Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SqlError`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **From**
  - `fn from(err: InternalError) -> Self`
- **PartialEq**
  - `fn eq(self: &Self, other: &SqlError) -> bool`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



### `sql_error::SqlResult`

*Type Alias*: `Result<T, SqlError>`

Result alias for every operation that can fail with a client-visible error.


## Methods of `sql_error::SqlError`

### `sql_error::SqlError::arithmetic_overflow`

*Function*

Error 8115, severity 16, state 2: a value of type
`from` does not fit in type `to`.

The template has two `%ls`, `from` then `to`.

```text
Converting expression to data type int overflowed.
```

```rust
fn arithmetic_overflow(from: &str, to: &str) -> Self
```



### `sql_error::SqlError::cannot_drop_referenced_object`

*Function*

Error 3726, severity 16, state 1 (`DROP TABLE dbo.parent;` while another table
references it): a `DROP` targets an object a `FOREIGN KEY` points at.

`name` is the object name as the server printed it, schema included
(`'dbo.parent'`). A `TRUNCATE` of the same table answers 4712 instead
([`SqlError::cannot_truncate_referenced_table`]).

```text
Object 'dbo.parent' is referenced by a FOREIGN KEY constraint and cannot be dropped.
```

```rust
fn cannot_drop_referenced_object(name: &str) -> Self
```



### `sql_error::SqlError::cannot_find_data_type`

*Function*

Error 2715, severity 16, state 3 (`DECLARE @x foo;`): a declaration names a type
that does not exist. `position` is the 1-based rank of the column, parameter or
variable in the statement.

This is the state of a scalar declaration and of a routine parameter
([`CANNOT_FIND_DATA_TYPE_2715_DECLARATION_STATE`]); the column list of a table
sends 6 and has [`SqlError::cannot_find_data_type_in_table`].

```text
Column, parameter or variable #1: unknown data type foo.
```

```rust
fn cannot_find_data_type(position: u32, name: &str) -> Self
```



### `sql_error::SqlError::cannot_find_data_type_in_table`

*Function*

Error 2715, severity 16, state 6 (`CREATE TABLE t_unknown (a foo);`): the column
list of a table names a type that does not exist. `position` is the 1-based rank of
the column in the list, and `name` the type name as written, its qualifier kept
(`CREATE TABLE t_unknown (a dbo.foo);` prints `dbo.foo`).

Same number and same sentence as [`SqlError::cannot_find_data_type`], another
state: see [`CANNOT_FIND_DATA_TYPE_2715_COLUMN_LIST_STATE`] for the shapes that
carry the 6 and those that carry the 3.

```text
Column, parameter or variable #1: unknown data type foo.
```

```rust
fn cannot_find_data_type_in_table(position: u32, name: &str) -> Self
```



### `sql_error::SqlError::cannot_find_object_to_index`

*Function*

Error 1088, severity 16, state 12: a `CREATE INDEX` names a table or a view that
does not exist. `name` is the qualified name the server prints.

The catalogue holds severity 15 and the token sent carries 16
([`CANNOT_FIND_OBJECT_1088_SEVERITY`]). The same sentence under another statement
carries another number: `TRUNCATE TABLE` answers 4701
([`SqlError::cannot_find_object_to_truncate`]) and `ALTER TABLE ... ADD` answers
4902.

```text
Object "dbo.nosuch" was not found: it does not exist or is not accessible.
```

```rust
fn cannot_find_object_to_index(name: &str) -> Self
```



### `sql_error::SqlError::cannot_find_object_to_truncate`

*Function*

Error 4701, severity 16, state 1: a `TRUNCATE TABLE` names a table that does not
exist.

`name` is the object part alone: `TRUNCATE TABLE dbo.nosuch;` prints `"nosuch"`
and `TRUNCATE TABLE s2.nosuch3;` prints `"nosuch3"`. The same sentence under a
`CREATE INDEX` is number 1088 ([`SqlError::cannot_find_object_to_index`]), which
prints the qualified name.

```text
Object "nosuch" was not found: it does not exist or is not accessible.
```

```rust
fn cannot_find_object_to_truncate(name: &str) -> Self
```



### `sql_error::SqlError::cannot_open_database`

*Function*

Error 4060, severity 11, state 1: the database
requested in the LOGIN7 packet cannot be opened (does not exist, offline, no
access). Emitted during connection, before any batch; for `USE` see
[`database_not_found`](Self::database_not_found).

```text
The database "nope" requested at login could not be opened; login refused.
```

```rust
fn cannot_open_database(db: &str) -> Self
```



### `sql_error::SqlError::cannot_truncate_referenced_table`

*Function*

Error 4712, severity 16, state 1 (`TRUNCATE TABLE dbo.parent;` while another table
references it): a `TRUNCATE` targets a table a `FOREIGN KEY` points at.

`name` is the table name as the server printed it, schema included
(`'dbo.parent'`). The `DROP` of the same table answers 3726
([`SqlError::cannot_drop_referenced_object`]).

```text
Table 'dbo.parent' is referenced by a FOREIGN KEY constraint and cannot be truncated.
```

```rust
fn cannot_truncate_referenced_table(name: &str) -> Self
```



### `sql_error::SqlError::collate_on_non_string`

*Function*

Error 447, severity 16, state 0
(`SELECT CAST(1 AS int) COLLATE Latin1_General_CI_AS;`): a `COLLATE` clause applies
to an expression that is not a character string. `ty` is the expression's type.

```text
COLLATE cannot apply to an expression of type int.
```

```rust
fn collate_on_non_string(ty: &str) -> Self
```



### `sql_error::SqlError::column_count_does_not_match_table`

*Function*

Error 213, severity 16, state 1 (`INSERT INTO dbo.t2 VALUES (1);` on a two-column
table): the values supplied to an `INSERT` do not match the table definition.

No argument.

```text
The supplied values do not match the columns of the table.
```

```rust
fn column_count_does_not_match_table() -> Self
```



### `sql_error::SqlError::column_invalid_in_having`

*Function*

Error 8121, severity 16, state 1
(`SELECT a FROM dbo.t2 GROUP BY a HAVING b > 1;`): a `HAVING` names a column that
is neither grouped nor aggregated.

The two `%.*ls` are the table then the column, and the template puts a dot between
them: `'dbo.t2'` and `'b'` print `'dbo.t2.b'`. The first argument is the base
table, schema included, not the alias written in the query:
`SELECT x.a FROM dbo.t2 AS x GROUP BY x.a HAVING x.b > 1;` prints `'dbo.t2.b'`
too. The same fault in the select list answers 8120
([`SqlError::column_invalid_in_select_list`]).

```text
Column 'dbo.t2.b' of the HAVING clause is neither aggregated nor part of GROUP BY.
```

```rust
fn column_invalid_in_having(table: &str, column: &str) -> Self
```



### `sql_error::SqlError::column_invalid_in_select_list`

*Function*

Error 8120, severity 16, state 1 (`SELECT a, b FROM dbo.t2 GROUP BY a;`): a select
list names a column that is neither grouped nor aggregated.

Same two arguments as [`SqlError::column_invalid_in_having`], table then column,
with the dot supplied by the template; the base table is what the server prints,
`SELECT x.a, x.b FROM dbo.t2 AS x GROUP BY x.a;` printing `'dbo.t2.b'` as well.

```text
Column 'dbo.t2.b' of the select list is neither aggregated nor part of GROUP BY.
```

```rust
fn column_invalid_in_select_list(table: &str, column: &str) -> Self
```



### `sql_error::SqlError::conversion_failed`

*Function*

Error 245, severity 16, state 1: an implicit or
explicit conversion of `value` (of type `from`) to type `to` failed.

Parameters follow the template order, `from`, `value`, `to`. For a conversion that
does not quote the value, see
[`error_converting_data_type`](Self::error_converting_data_type); for a date or
time target, [`conversion_failed_datetime`](Self::conversion_failed_datetime).

```text
The varchar value 'abc' could not be converted to data type int.
```

```rust
fn conversion_failed(from: &str, value: &str, to: &str) -> Self
```



### `sql_error::SqlError::conversion_failed_datetime`

*Function*

Error 241, severity 16, state 1: a character string
could not be converted to a date and/or time type.

```text
The character string could not be converted to a date or time.
```

```rust
fn conversion_failed_datetime() -> Self
```



### `sql_error::SqlError::conversion_failed_smalldatetime`

*Function*

Error 295, severity 16, state 3
(`SELECT CAST('not a date' AS smalldatetime);`): a character string towards
`smalldatetime` is not a date at all. No argument.

The `smalldatetime` twin of [`SqlError::conversion_failed_datetime`] (241, from a
`datetime` target). A string that *is* a date but falls outside the
`smalldatetime` range raises 242 state 3 instead
(`SELECT CAST('1899-01-01' AS smalldatetime);`,
[`SqlError::out_of_range_conversion`]).

A fraction of more than three digits takes the same road, and the target decides
the number: `SELECT CAST('2020-01-01 00:00:00.1234' AS smalldatetime);` raises 295
state 3 and the same string towards `datetime` raises 241 state 1.

```text
The character string could not be converted to smalldatetime.
```

```rust
fn conversion_failed_smalldatetime() -> Self
```



### `sql_error::SqlError::conversion_overflowed_small_int`

*Function*

Error 244, severity 16: a value of type `from` is a well-formed integer but too
large for `tinyint` or `smallint`. `text` is the value as SQL Server echoes it.

`column` is the internal name SQL Server prints for the target, `INT1` for
`tinyint` or `INT2` for `smallint`, and it drives the state: 1 for `INT1`
(`SELECT CAST('300' AS tinyint);`), 2 for `INT2`
(`SELECT CAST('99999' AS smallint);`).

```text
The varchar value '300' does not fit in an INT1 column; a wider integer type is needed.
```

```rust
fn conversion_overflowed_small_int(from: &str, text: &str, column: &str) -> Self
```



### `sql_error::SqlError::convert_specification_size_out_of_range`

*Function*

Error 131, severity 16, state 1 (`SELECT CAST(1 AS nvarchar(5000));`): the size
given to the target of a `CAST` or a `CONVERT` exceeds what any data type allows.

The `CAST` twin of [`SqlError::size_out_of_range`]: same template, and the `%S_MSG`
prints `convert specification` instead of `type`. Severity and state follow the
filling, 16 and 1 here against 15 and 3 there, where the catalogue holds 15.
`maximum` is the ceiling of the family, 4000 for
`nvarchar` and `nchar` (`SELECT CONVERT(nvarchar(5000), 1);` and
`SELECT CAST(1 AS nchar(5000));` print the same message).

```text
Size 5000 of the convert specification 'nvarchar' is larger than any data type allows (4000).
```

```rust
fn convert_specification_size_out_of_range(size: u32, name: &str, maximum: u32) -> Self
```



### `sql_error::SqlError::could_not_create_constraint_or_index`

*Function*

Error 1750, severity 16, state 0: the summary the server appends after the error
that made a constraint or an index impossible.

No argument. The catalogue holds severity 10 and the token sent carries 16: the
constructor overrides the catalogue ([`COULD_NOT_CREATE_CONSTRAINT_1750_SEVERITY`]).

```text
The constraint or index was not created; the previous errors say why.
```

```rust
fn could_not_create_constraint_or_index() -> Self
```



### `sql_error::SqlError::database_not_found`

*Function*

Error 911, severity 16, state 1: `USE <name>` names a
database that does not exist. For a database refused at login time, see
[`cannot_open_database`](Self::cannot_open_database).

```text
No database named 'nope' exists; check the spelling of the name.
```

```rust
fn database_not_found(name: &str) -> Self
```



### `sql_error::SqlError::drop_database_in_transaction`

*Function*

Error 574, severity 16, state 0 (`BEGIN TRANSACTION; DROP DATABASE d;`): a
`DROP DATABASE` was written inside a user transaction.

The single `%ls` is the statement name, which this constructor fills with
`DROP DATABASE`. The `%ls` does take other statements
(`BEGIN TRANSACTION; CREATE FULLTEXT CATALOG ft;` prints `CREATE FULLTEXT CATALOG`
at the same severity and the same state), and such a caller adds its own
constructor, the way 131 and 2717 have one per context.

574 is not a filling of 226: `CREATE DATABASE` inside a transaction answers 226
([`SqlError::statement_not_allowed_in_transaction`]) with another sentence. The
state is 0 ([`DROP_DATABASE_IN_TRANSACTION_574_STATE`]), and the number does not
move with the database named: a missing database, an existing one and `master`
each answer 574 rather than 3701 or 3708.

```text
DROP DATABASE is not allowed inside a user transaction.
```

```rust
fn drop_database_in_transaction() -> Self
```



### `sql_error::SqlError::duplicate_column_in_index`

*Function*

Error 1909, severity 16, state 1: the **key** list of an index or of a key
constraint names the same column twice.

The `%S_MSG` is filled with `index`, for a constraint as for an index; `column` is
the spelling of the last occurrence, `(a, A)` printing `'A'`. See
[`DUPLICATE_COLUMN_1909_KEY_LIST_STATE`].

```text
The index cannot repeat a column: 'a' is listed twice.
```

```rust
fn duplicate_column_in_index(column: &str) -> Self
```



### `sql_error::SqlError::duplicate_column_name`

*Function*

Error 2705, severity 16, state 3 (`CREATE TABLE t_dup (a int, a int);`): a
`CREATE TABLE` names the same column twice.

`column` is the name of the later copy, as written and delimiters removed
(`CREATE TABLE t_dup (a int, A int);` prints `'A'`), and `table` the table name
without its schema: `CREATE TABLE dbo.t_dup (a int, a int);` prints `'t_dup'`,
`CREATE TABLE [t dup] ...` prints `'t dup'`, `CREATE TABLE #t_dup ...` prints
`'#t_dup'` and `DECLARE @t TABLE (a int, a int);` prints `'@t'`.

When the same statement also names an unknown type, the first fault in the column
list wins: `CREATE TABLE t_both (a int, a foo);` answers 2705 state 3, while
`CREATE TABLE t_both (a foo, b int, b int);` answers 2715 state 6. The
`ALTER TABLE ... ADD` path sends state 4 and needs its own constructor
([`DUPLICATE_COLUMN_2705_CREATE_TABLE_STATE`]).

```text
Column 'a' of table 't_dup' is defined twice; column names have to be unique.
```

```rust
fn duplicate_column_name(column: &str, table: &str) -> Self
```



### `sql_error::SqlError::duplicate_index_name_in_this_context`

*Function*

Error 8168, severity 16, state 1: one `CREATE TABLE` creates two indexes of the
name `name`.

Same sentence and same argument as [`SqlError::duplicate_name_in_this_context`];
see [`DUPLICATE_NAME_8168_INDEX_STATE`].

```text
The name 'ix_t' is used more than once for a constraint, column, index or trigger here; names have to be unique.
```

```rust
fn duplicate_index_name_in_this_context(name: &str) -> Self
```



### `sql_error::SqlError::duplicate_name_in_this_context`

*Function*

Error 8168, severity 16, state 0: one statement creates two constraints of the
name `name` ([`DUPLICATE_NAME_8168_CONSTRAINT_STATE`]): a `CREATE TABLE` holding
two `CONSTRAINT c1` clauses, one `PRIMARY KEY` and one `UNIQUE`, a `CREATE TABLE`
holding two `CONSTRAINT c1 CHECK` clauses, or the `ALTER TABLE dbo.t ADD` of each
pair.

Two other shapes the sentence names answer otherwise: two indexes of one name
inside a `CREATE TABLE` send 8168 state 1
([`SqlError::duplicate_index_name_in_this_context`]), and two columns of one name
answer 2705 state 3 (`CREATE TABLE dbo.t (a int NULL, a int NULL);`,
`ALTER TABLE dbo.t ADD c int NULL, c int NULL;`, the number
[`SqlError::duplicate_column_name`] builds). A `CREATE INDEX` that reuses a name
already stored answers 1913 ([`SqlError::index_name_already_exists`]).

```text
The name 'c1' is used more than once for a constraint, column, index or trigger here; names have to be unique.
```

```rust
fn duplicate_name_in_this_context(name: &str) -> Self
```



### `sql_error::SqlError::error_converting_data_type`

*Function*

Error 8114, severity 16 (`SELECT CAST('abc' AS bigint);`): a conversion between two
data types failed without SQL Server quoting the value (typically parameters and
`numeric`/`decimal` sources).

The state follows the (source, target) pair of a conversion written in an
expression, [`CONVERTING_8114_STATES`]: 5, except towards `datetimeoffset`, which
sends 31 (`SELECT CAST('0001-01-01T01:59:59+02:00' AS datetimeoffset(7));`). The
pair does not settle it alone, the same pair bound to an `sp_executesql` parameter
sends 5, so this constructor is for the conversions `vauban-types` writes, which
are expressions.

`from` is the source type as the message prints it: on the expression path `char`
prints as `varchar` and `nchar` as `nvarchar`, with the state of the fixed-length
form, so the table carries the four narrow names. On the parameter path the
fixed-length name prints as written (`char`, `nchar`), at state 5.

```text
Data type varchar could not be converted to numeric.
```

```rust
fn error_converting_data_type(from: &str, to: &str) -> Self
```



### `sql_error::SqlError::function_arg_count`

*Function*

Error 174, severity 15, state 1 (`SELECT LEN();`): a built-in function was called
with the wrong number of arguments and accepts exactly `n`. SQL Server echoes the
name as the user wrote it, lower-cased by its own parser; `sysfn` passes the name it
wants printed.

```text
The function LEN takes exactly 1 argument(s).
```

```rust
fn function_arg_count(name: &str, n: u8) -> Self
```



### `sql_error::SqlError::identifier_too_long`

*Function*

Error 103, severity 15, state 4: an identifier is longer than the maximum.

`start` is what the message prints, the first `maximum` characters of the token
(the caller passes the truncated text), and `maximum` fills the `%d`, 128
([`IDENTIFIER_TOO_LONG_103_STATE`]). The `%S_MSG` is filled with `identifier`.

```text
The identifier beginning with 'bbbb...' exceeds the maximum length of 128.
```

```rust
fn identifier_too_long(start: &str, maximum: u32) -> Self
```



### `sql_error::SqlError::identity_insert_is_off`

*Function*

Error 544, severity 16, state 1
(`INSERT INTO dbo.ident (id, v) VALUES (1, 1);` with `IDENTITY_INSERT` off): an
explicit value reaches an identity column named in the column list.

`table` is the table name as the server prints it, unqualified (`'ident'`) where
8101 prints `'dbo.ident'` for the same table.

```text
An explicit value for the identity column of table 'ident' requires IDENTITY_INSERT ON.
```

```rust
fn identity_insert_is_off(table: &str) -> Self
```



### `sql_error::SqlError::identity_on_nullable_column`

*Function*

Error 8147, severity 16, state 1: an `IDENTITY` column is declared `NULL`.

`column` is the column name and `table` the qualified table, in the order of the
template (`CREATE TABLE dbo.t (a int IDENTITY(1,1) NULL);`, or
`bigint NULL IDENTITY(1,1)`).

```text
Column 'a' of table 'dbo.t' is nullable and cannot be an IDENTITY column.
```

```rust
fn identity_on_nullable_column(column: &str, table: &str) -> Self
```



### `sql_error::SqlError::index_name_already_exists`

*Function*

Error 1913, severity 16, state 1: a `CREATE INDEX` reuses a name the table already
carries. The `%S_MSG` is filled with `table`.

`CREATE INDEX ix ON dbo.t (b);` after the same index name was created on `(a)`,
and `CREATE INDEX pk ON dbo.t (b);` over a table whose `PRIMARY KEY` is named
`pk`: an index name taken by a constraint answers 1913 as well. Two constraints of
one name inside a single statement answer 8168 instead
([`SqlError::duplicate_name_in_this_context`]).

```text
An index or statistics named 'ix_t' exists already on table 'dbo.t'.
```

```rust
fn index_name_already_exists(index: &str, table: &str) -> Self
```



### `sql_error::SqlError::insufficient_result_space_money`

*Function*

Error 237, severity 16 (`SELECT CAST(CAST(300000 AS money) AS smallmoney);`): a
`money` value has no room in the target type. `to` is the target's name.

The state follows the target alone: 1 towards `int`, 2 towards `smallint`, 3
towards `tinyint` and `smallmoney` (table `RESULT_SPACE_237_STATES`). `money`
towards `decimal(3,0)` raises 8115 instead, and a target without a row takes the
default state, 1.

```text
A money value does not fit in the result type smallmoney.
```

```rust
fn insufficient_result_space_money(to: &str) -> Self
```



### `sql_error::SqlError::insufficient_result_space_money_to`

*Function*

Error 234, severity 16, state 2
(`DECLARE @m money = 922337203685477.58; SELECT CAST(@m AS varchar(3));`): a `money`
value has no room in the target **character** type. `to` is the target's name.

Same text as 237, another number: 237 is the numeric target
([`SqlError::insufficient_result_space_money`]), 234 the character one. The target
prints its variable-length name whatever the declared type: `varchar` for `char(3)`
as for `varchar(3)`, `nvarchar` for `nvarchar(3)`. The state is 2 for both.

```text
A money value does not fit in the result type varchar.
```

```rust
fn insufficient_result_space_money_to(to: &str) -> Self
```



### `sql_error::SqlError::invalid_column_name`

*Function*

Error 207, severity 16, state 1: a column referenced
by a statement does not exist in any table in scope.

```text
Unknown column name 'c'.
```

```rust
fn invalid_column_name(name: &str) -> Self
```



### `sql_error::SqlError::invalid_escape`

*Function*

Error 506, severity 16, state 1
(`SELECT 1 WHERE 'a' LIKE 'a' ESCAPE 'ab';`): an `ESCAPE` clause holds something
else than exactly one character, in a predicate whose three operands are
non-Unicode. `escape` is echoed between double quotes by the template, `predicate`
names the predicate, `LIKE`.

A predicate where the value, the pattern or the escape operand is Unicode sends
state 2 and has its own constructor ([`SqlError::invalid_escape_unicode`]), the way
137 has one per form: the caller chooses, it does not patch the state afterwards
([`ESCAPE_506_STATES`]).

An empty `ESCAPE ''` raises the same error, with an empty `escape`.

```text
The escape character "ab" of the LIKE predicate must be a single character.
```

```rust
fn invalid_escape(escape: &str, predicate: &str) -> Self
```



### `sql_error::SqlError::invalid_escape_unicode`

*Function*

Error 506, severity 16, state 2
(`SELECT 1 WHERE 'a' LIKE 'a' ESCAPE N'ab';`): the Unicode twin of
[`SqlError::invalid_escape`].

The state follows the **predicate**, not the operand the message quotes: one
Unicode operand among the value, the pattern and the escape is enough
([`ESCAPE_506_STATES`]). The message itself is the same text as the narrow form;
the state differs, which is why this is a second constructor rather than a flag.

```text
The escape character "ab" of the LIKE predicate must be a single character.
```

```rust
fn invalid_escape_unicode(escape: &str, predicate: &str) -> Self
```



### `sql_error::SqlError::invalid_length_or_precision`

*Function*

Error 1001, severity 15, state 1 (`DECLARE @v varchar(0);`): a length or a
precision is not a legal one, zero for instance (`float(0)` and `decimal(0,0)`
raise it too, as does `SELECT CAST(1 AS varchar(0));`).

The template opens with the batch line, which the message repeats and the error
carries: a `DECLARE @v varchar(0);` on the second line prints `Line 2:` and sets
[`SqlError::line`] to 2. `specification` is the offending number.

The catalogue holds severity 16 for the number and the server sends 15.

```text
Line 1: the length or precision 0 is not valid.
```

```rust
fn invalid_length_or_precision(line: u32, specification: u32) -> Self
```



### `sql_error::SqlError::invalid_object_name`

*Function*

Error 208, severity 16, state 1: a table, view or
other object referenced by a statement does not exist. `name` is the name as the
user wrote it (e.g. `dbo.t`).

```text
Unknown object name 'dbo.t'.
```

```rust
fn invalid_object_name(name: &str) -> Self
```



### `sql_error::SqlError::lock_request_timeout_on_object`

*Function*

Error 1222, severity 16, state 56: a wait for an **object** lock hit
`LOCK_TIMEOUT`.

No argument, and the same sentence as [`SqlError::lock_request_timeout_on_row`]:
see [`LOCK_TIMEOUT_1222_OBJECT_STATE`].

```text
The lock could not be acquired before the timeout.
```

```rust
fn lock_request_timeout_on_object() -> Self
```



### `sql_error::SqlError::lock_request_timeout_on_row`

*Function*

Error 1222, severity 16, state 51: a wait for a **row** lock hit `LOCK_TIMEOUT`.

No argument. See [`LOCK_TIMEOUT_1222_ROW_STATE`]; a wait on the object sends 56
and has its own constructor, [`SqlError::lock_request_timeout_on_object`].

```text
The lock could not be acquired before the timeout.
```

```rust
fn lock_request_timeout_on_row() -> Self
```



### `sql_error::SqlError::more_than_one_clustered_index`

*Function*

Error 1902, severity 16, state 3: a `CREATE CLUSTERED INDEX` meets a clustered
index the table already carries.

The `%S_MSG` is filled with `table`; `table_name` is the qualified table and
`existing_index` the index to drop first, the generated name when the existing
index is a constraint's: `CREATE CLUSTERED INDEX ix2 ON dbo.t (b);` after
`CREATE CLUSTERED INDEX ix1 ON dbo.t (a);` prints `'ix1'`, and the same statement
after a `PRIMARY KEY CLUSTERED` prints the generated `'PK__t__...'`.

```text
The table 'dbo.t' can have a single clustered index; drop 'ix_a' first.
```

```rust
fn more_than_one_clustered_index(table_name: &str, existing_index: &str) -> Self
```



### `sql_error::SqlError::more_values_than_columns`

*Function*

Error 110, severity 15, state 1 (`INSERT INTO dbo.t2 (a) VALUES (1, 2);`): the
column list of an `INSERT` names fewer columns than a `VALUES` row supplies.

No argument.

```text
The INSERT column list names fewer columns than the VALUES row supplies; the two counts have to match.
```

```rust
fn more_values_than_columns() -> Self
```



### `sql_error::SqlError::multi_part_identifier`

*Function*

Error 4104, severity 16, state 1 (`SELECT t.c;`): a column is reached through a
qualifier no source of the query answers to.

`name` is the **whole** multi-part name, its identifiers already unquoted and the
case as the user wrote it: the template holds a single `%.*ls` and the server puts
the full name in it, however many parts it has: `SELECT a.b.c.d;` prints
`"a.b.c.d"` and `SELECT [dbo].[t].[c];` prints `"dbo.t.c"`. The state stays 1
from two parts to four, and a qualifier that misses an existing source
(`SELECT x.y FROM (SELECT 1 AS c) AS z;`) sends 1 too.

An *unqualified* unknown column raises 207 instead
([`SqlError::invalid_column_name`]).

```text
The qualified name "t.c" matches nothing in scope.
```

```rust
fn multi_part_identifier(name: &str) -> Self
```



### `sql_error::SqlError::multiple_column_defaults`

*Function*

Error 8148, severity 16, state 0
(`CREATE TABLE dbo.t (a int DEFAULT 1 CONSTRAINT c DEFAULT 2);`): a column is given
two `DEFAULT` clauses.

The `%ls` and `%S_MSG` are filled `DEFAULT` and `constraint`. `column` is the column
name as written (`CREATE TABLE dbo.t ([A col] int DEFAULT 1 CONSTRAINT c DEFAULT 2);`
prints `'A col'`). `table` is the table as written, schema included when it was
written (`CREATE TABLE dbo.t …` prints `'dbo.t'`, `CREATE TABLE t …` prints `'t'`).

`CREATE TABLE dbo.t (a int DEFAULT 1 DEFAULT 2)`,
`CREATE TABLE dbo.t (a int DEFAULT 1 CONSTRAINT c DEFAULT 2)`,
`CREATE TABLE dbo.t (a int CONSTRAINT c DEFAULT 2 DEFAULT 1)` and
`CREATE TABLE dbo.t (a int CONSTRAINT c1 DEFAULT 1 CONSTRAINT c2 DEFAULT 2)` each
answer 8148. `CREATE TABLE dbo.t (a int CONSTRAINT da DEFAULT 1, b int CONSTRAINT db
DEFAULT 2)` does not: each column has one default
(`crates/vauban-catalog/tests/sys_constraints.rs`).

```text
A second DEFAULT constraint is refused for column 'a' of table 'dbo.t'.
```

```rust
fn multiple_column_defaults(column: &str, table: &str) -> Self
```



### `sql_error::SqlError::must_declare_scalar_variable`

*Function*

Error 137, severity 15, state 2 (`SELECT @x;`): a batch **reads** a variable it
never declared. The template's double quotes are part of the message.

The state follows the role the variable plays, not the number
(`SCALAR_VARIABLE_137_STATES` in this module): a read sends 2, and a statement that
assigns the variable sends 1 — see
[`SqlError::must_declare_scalar_variable_assigned`]. `SELECT @x = @y;` names `@y`
and takes *this* constructor, because `@y` is read there.

```text
The scalar variable "@x" is not declared.
```

```rust
fn must_declare_scalar_variable(name: &str) -> Self
```



### `sql_error::SqlError::must_declare_scalar_variable_assigned`

*Function*

Error 137, severity 15, state 1 (`SELECT @x = 1;`): a batch **assigns** a variable
it never declared. Same number, same text and same severity as
[`SqlError::must_declare_scalar_variable`], one state apart.

`SELECT @x = 1;`, `SET @x = 1;` and `SELECT @x = 1, @y = 2;` answer state 1, where
the same variable read (`SELECT @x;`) answers state 2.

```text
The scalar variable "@x" is not declared.
```

```rust
fn must_declare_scalar_variable_assigned(name: &str) -> Self
```



### `sql_error::SqlError::nested_too_deeply`

*Function*

Error 191, severity 15, state 1 (`SELECT ((…1016 parentheses…1…));`): the batch
nests one level deeper than the parser will descend. No argument.

```text
The statement is nested too deeply; split it into smaller queries.
```

## Which of the three numbers applies

Deep nesting has three answers and they are not interchangeable:

- 191, severity 15, state 1: a recursive shape one level past the limit the server
  counts for it. One number for many shapes, but no single limit: 1016
  parentheses, 1014 nested calls, 510 nested `BEGIN...END`, 169 scalar subqueries,
  101 nested derived tables, 84 nested `EXISTS` and 1016 prefix operators each
  answer 191 at that depth and parse one level below it. This constructor.
- 125, severity 15, state 4: the `CASE`, which has a limit of its own two orders of
  magnitude below the others: an eleventh nested `CASE` answers 125, a tenth
  succeeds. Not catalogued here.
- 8631, severity 17, state 1: a flat chain, which no nesting counter sees: a chain
  of 20 000 `+` answers 8631, a chain of 20 000 `OR` succeeds. It comes out of the
  binder, not the parse ([`SqlError::stack_limit_reached`]).

Do not read this constructor as covering the family: a caller that meets a `CASE`
or a flat chain sends a different number and a different severity.

## Why the state is fixed at 1

Neither the shape (the seven above) nor the path into the parser (a plain batch,
`EXEC('...')`, `EXEC sp_executesql N'...'`, a `CREATE PROCEDURE` body, a
`CREATE VIEW` body) moves the state: each combination sends 1
(`tests::nested_too_deeply_is_191_severity_15_state_1`).

```rust
fn nested_too_deeply(line: u32) -> Self
```



### `sql_error::SqlError::not_a_recognized_name`

*Function*

Error 195, severity 15, state 10 (`SELECT NO_SUCH_FN(1);`): a name used as a
function, a procedure or an object is unknown.

The template ends with `%S_MSG.`, filled with `built-in function name`, the
trailing `name` included. `kind` is therefore the kind alone (`built-in function`,
`function`, `object`); the constructor appends ` name`.

```text
'NO_SUCH_FN' is not a known built-in function name.
```

```rust
fn not_a_recognized_name(name: &str, kind: &str) -> Self
```



### `sql_error::SqlError::number_too_long`

*Function*

Error 103, severity 15, state 5: a number literal is longer than the maximum.

Same arguments as [`SqlError::identifier_too_long`], with `number` as the `%S_MSG`
([`NUMBER_TOO_LONG_103_STATE`]).

```text
The number beginning with '9999...' exceeds the maximum length of 128.
```

```rust
fn number_too_long(start: &str, maximum: u32) -> Self
```



### `sql_error::SqlError::out_of_range_conversion`

*Function*

Error 242, severity 16, state 3
(`SELECT CAST(CAST('9999-12-31' AS date) AS smalldatetime);`): the value is a valid
`from` but falls outside the range of `to`. Both names are SQL type names.

```text
Converting date to smalldatetime produced a value outside the target range.
```

```rust
fn out_of_range_conversion(from: &str, to: &str) -> Self
```



### `sql_error::SqlError::overflow_for_data_type`

*Function*

Error 220, severity 16, state 2 (`SELECT CAST(300 AS tinyint);`): an integral value
does not fit in `ty`. The template prints the value with `%ld`, in decimal.

```text
Value out of range for data type tinyint: 300.
```

```rust
fn overflow_for_data_type(ty: &str, value: i64) -> Self
```



### `sql_error::SqlError::overflow_for_type`

*Function*

Error 232, severity 16, state 2 (`SELECT CAST(1e40 AS real);`): a floating-point
value does not fit in `ty`. The template prints the value with `%f`, whose exact
form is documented on `format::Arg::Float`: six decimals, no exponent, at most 17
significant digits.

```text
Value out of range for type real: 10000000000000000000000000000000000000000.000000.
```

```rust
fn overflow_for_type(ty: &str, value: f64) -> Self
```



### `sql_error::SqlError::select_list_longer_than_insert_list`

*Function*

Error 121, severity 15, state 1 (`INSERT INTO dbo.t2 (a) SELECT 1, 2;`): the select
list of an `INSERT … SELECT` supplies more items than the column list names.

No argument.

```text
The select list of the INSERT supplies more items than its column list; the two counts have to match.
```

```rust
fn select_list_longer_than_insert_list() -> Self
```



### `sql_error::SqlError::size_out_of_range`

*Function*

Error 131, severity 15: the size given to a type or to a column exceeds what any
data type allows.

The arguments follow the template: `size` as written, `kind` for the `%S_MSG`,
`name`, and `maximum` for the ceiling (8000 for `varchar` and `varbinary`). Two
fillings of the `%S_MSG` share this severity, and the state tells them apart
(`size_out_of_range_state` in this module):

- `type`, state 3, `name` being the type's name (`DECLARE @v varchar(9000);`);
- `column`, state 2, `name` being the column's name
  (`CREATE TABLE #t(c varchar(9000));`, which prints `'c'`, not `'varchar'`).

The third filling, `convert specification`, raises severity 16 state 1 and has its
own constructor ([`SqlError::convert_specification_size_out_of_range`]).

```text
Size 9000 of the type 'varchar' is larger than any data type allows (8000).
Size 9000 of the column 'c' is larger than any data type allows (8000).
```

```rust
fn size_out_of_range(size: u32, kind: &str, name: &str, maximum: u32) -> Self
```



### `sql_error::SqlError::stack_limit_reached`

*Function*

Error 8631, severity 17, state 1 (`SELECT 1 + 1 + ... ;`, 20 000 terms): a flat
chain of operators, which no nesting counter sees, builds a tree deep enough to
exhaust the stack of the thread compiling it. No argument.

```text
Internal error: the server ran out of stack; the query is probably nested too deeply and needs simplifying.
```

Carries **no line**: SQL Server reports the line of the *statement*, not of the node
the descent gave up on, and the binder only knows it further up
(`vauban_binder::depth::at_statement`). Use [`SqlError::with_line`] there.

## Which of the three numbers applies

Deep expressions have three answers, not interchangeable, which differ in severity
as well as in number:

- 8631, severity 17, state 1: a flat chain. The text nests nothing, so neither the
  parser's counter nor the `CASE` counter sees it coming, and the server runs out
  of stack instead. This constructor.
- 191, severity 15, state 1: a shape the parse recurses through: parentheses,
  nested calls, scalar subqueries, `BEGIN...END`, derived tables, `EXISTS`, and
  also a flat chain of prefix operators, which is flat text but recursive parsing
  (20 000 `-` or 20 000 `NOT`). [`SqlError::nested_too_deeply`].
- 125, severity 15, state 4: the `CASE`, which has a limit of its own two orders
  of magnitude below the others. Not catalogued here.

## The limit follows the operator, not the length

At 20 000 terms, `+`, `-`, `*`, `%`, `&`, `|`, `^`, string `+`, a mixed `+`/`*`
text and `AND` answer 8631, while `OR` answers nothing, at 200 000 terms or over a
variable as well. A caller does not read "long chain" as "8631": the operator
decides.

## Why the state is fixed at 1

Neither the shape (the ten operators above, in a `SELECT` list, a `WHERE`, an
`ORDER BY`, a `DECLARE` initialiser, a `SET`, an `INSERT ... VALUES`, a `PRINT`, a
function argument or an `IF` condition) nor the path (a plain batch, `EXEC('...')`,
`EXEC sp_executesql N'...'`, a `CREATE PROCEDURE` body, a `CREATE VIEW` body, an
`sp_executesql` that itself `EXEC`s) moves the state
(`tests::stack_limit_reached_is_8631_severity_17_state_1`).

The axis that splits the state of 8114 into 31 and 5, a value bound by the caller
to a declared parameter, is unreachable here: T-SQL refuses an expression in that
position, be it two terms or twenty thousand: `EXEC sp_executesql N'SELECT @p;', N'@p int',
@p = 1 + 1;` answers 102.

```rust
fn stack_limit_reached() -> Self
```



### `sql_error::SqlError::statement_not_allowed_in_transaction`

*Function*

Error 226, severity 16, state 5 for `CREATE DATABASE`
(`BEGIN TRANSACTION; CREATE DATABASE d;`): a statement that cannot take part in a
user transaction was written inside one.

`statement` is the statement name in upper case, as the server prints it, and it
is also the key of the state table: `CREATE DATABASE` 5, `ALTER DATABASE` 6,
`ALTER DATABASE SCOPED CONFIGURATION` 7
([`NOT_ALLOWED_IN_TRANSACTION_226_STATES`]). `DROP DATABASE` is not one of them:
it answers 574, whose constructor is [`SqlError::drop_database_in_transaction`].

```text
CREATE DATABASE is not allowed inside a multi-statement transaction.
```

```rust
fn statement_not_allowed_in_transaction(statement: &str) -> Self
```



### `sql_error::SqlError::too_many_column_prefixes`

*Function*

Error 117, severity 15, state 1 (`SELECT a.b.c.d.*;`): a column name carries more
than the three prefixes SQL Server allows.

`name` is the whole name, its identifiers already unquoted and the trailing `*` left
out (`SELECT [a].[b].[c].[d].*;` prints `'a.b.c.d'`). The constructor supplies the
two other placeholders: the `%S_MSG`, `column` for this context, and the maximum,
[`MAX_NAME_PREFIXES`]. Two other fillings exist, `object` for
`SELECT * FROM a.b.c.d.e;` and `procedure` for `EXEC a.b.c.d.e;`, both severity 15
state 1; each gets its own constructor when a caller needs it, the way 131 and 2717
have one per context.

```text
The column name 'a.b.c.d' has too many prefixes; at most 3 are allowed.
```

```rust
fn too_many_column_prefixes(name: &str) -> Self
```



### `sql_error::SqlError::top_null`

*Function*

Error 1060, severity 15, state 1 (`SELECT TOP (NULL) 1;`): a `TOP` or `FETCH` row
count is `NULL` or is not an integer. No argument.

```text
The row count of TOP or FETCH has to be an integer.
```

```rust
fn top_null() -> Self
```



### `sql_error::SqlError::type_size_out_of_range`

*Function*

Error 2717, severity 16, state 1 (`DECLARE @v decimal(39,2);`): the size given to
a type exceeds that type's own maximum, `maximum` (38 for `decimal`), while
staying within what a data type may hold (error 131 is the other side).

`name` is the type's name, `%S_MSG` prints `type`, and the catalogue holds
severity 15 for the number where the server sends 16.
`SELECT CAST(1 AS decimal(39,2));` raises the same error, same state.

```text
Size 39 of the type 'decimal' is larger than the maximum (38).
```

```rust
fn type_size_out_of_range(size: u32, name: &str, maximum: u32) -> Self
```



### `sql_error::SqlError::unsupported_convert_style`

*Function*

Error 9809, severity 16, state 1
(`SELECT CONVERT(varbinary(10), CAST('abc' AS varchar(10)), 5);`): the `CONVERT`
style number means nothing for that pair of types.

```text
Style 5 is not defined for converting varchar to varbinary.
```

```rust
fn unsupported_convert_style(style: i32, from: &str, to: &str) -> Self
```



### `sql_error::SqlError::with_line`

*Function*

Sets the 1-based line in the batch that raised the error.

```rust
fn with_line(self: Self, line: u32) -> Self
```



### `sql_error::SqlError::with_procedure`

*Function*

Sets the name of the stored procedure or trigger that raised the error.

```rust
fn with_procedure<impl Into<String>>(self: Self, name: impl Trait) -> Self
```
