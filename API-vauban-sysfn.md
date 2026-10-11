# vauban-sysfn

Crate `vauban-sysfn`: registry of the T-SQL built-in functions.

The `binder` consults the registry to type a function call, the `executor` to evaluate
it. The foundation is the definition of a function ([`FunctionDef`]), the
case-insensitive global registry ([`register`], [`lookup`], [`all`]), and the
[`EvalContext`] contract through which a function reaches the session (clock,
`@@ROWCOUNT`, SPID, current database, catalogue lookups) without this crate depending
on it. Evaluation receives an [`EvalArgs`], which carries the argument values together
with their declared types and the result type of the call, because a `Value` alone says
nothing of its length, family or collation. The registry starts empty and is filled by
[`register_builtins`] and by the `compat` crate (`@@VERSION`, `SERVERPROPERTY`).

The functions of this crate live in `builtins`, one submodule per family, and are all
registered by [`register_builtins`], which a server calls once at start-up.
[`check_call`] is what the `binder` calls to type one call: it checks the number of
arguments, then asks the function for its result type. An unknown *name* is not this
crate's business: [`lookup`] answers `None` and the `binder` raises error 195.

Terminology (scalar vs aggregate, deterministic) follows Microsoft Learn,
"Built-in functions (Transact-SQL)".

## Contents

- [`builtins`](#module-builtins)
- [`builtins::args`](#module-builtinsargs)
- [`builtins::datetime_clock`](#module-builtinsdatetime_clock)
- [`context`](#module-context)
- [`registry`](#module-registry)

## Module `builtins`

### `builtins::register_builtins`

*Function*

Registers every built-in function of T-SQL in the global registry.

Idempotent: the work happens on the first call, later calls do nothing. Registering a
name twice panics ([`crate::register`]), which is why this is the only place built-ins
are registered.

It does **not** register the functions of `vauban-compat` (`@@VERSION`,
`SERVERPROPERTY`): that crate registers its own, and a second registration of the same
name would panic.

```rust
fn register_builtins()
```


## Module `builtins::args`

### `builtins::args::check_call`

*Function*

Types one call of `def` on arguments of types `args`, or says why it is invalid.

This is the entry point the `binder` uses to type a function call: it checks the arity
first, then delegates the result type to `def.return_type`, which is also where the
per-function type constraints live (error 8116, see `invalid_argument_type`). The
unknown-function case never reaches here: `lookup` returning `None` is the `binder`'s
error 195.

## Errors

- 174 (severity 15) when the function takes an exact number of arguments and did not
  get it, and when a variadic function got fewer than its minimum;
- 189 (severity 15) when the function takes a range of arguments and did not get one
  in it;
- whatever `def.return_type` raises, typically 8116, for an argument type the function
  does not accept.

**Case of the name.** The message names the function in lower case regardless of the
case the user typed: `SELECT LEN();` and `SELECT len();` raise the same 174 naming `len`.
`check_call` therefore lower-cases `def.name`, which registrations spell in upper case
(`check_call_rejects_wrong_exact_arity`).

```rust
fn check_call(def: &crate::registry::FunctionDef, args: &[vauban_types::TypeInfo]) -> vauban_errors::SqlResult<vauban_types::TypeInfo>
```


## Module `builtins::datetime_clock`

### `builtins::datetime_clock::DatePart`

*Enum*

A component of a date or of a time of day, as the first argument of `DATEPART` and
`DATENAME` names it.

The list is closed: SQL Server accepts these fifteen components and nothing else. Near
misses such as `dayofweek`, `doy`, `isoweek`, `iso_wk`, `mon`, `sec`, `min`, `h`,
`yyy`, `milliseconds`, `weeks`, `qtr`, `mcsec`, `nsec` and `epoch` are 155
(`parse_datepart_accepts_every_spelling`).

**Variants:**
- `Year` - `year`, `yy`, `yyyy`.
- `Quarter` - `quarter`, `qq`, `q`.
- `Month` - `month`, `mm`, `m`.
- `DayOfYear` - `dayofyear`, `dy`, `y`.
- `Day` - `day`, `dd`, `d`.
- `Week` - `week`, `wk`, `ww`: week 1 is the week holding 1 January, cut by `SET DATEFIRST`.
- `IsoWeek` - `iso_week`, `isowk`, `isoww`: ISO 8601 week, independent of `SET DATEFIRST`.
- `Weekday` - `weekday`, `dw`, `w`: day of the week numbered from `SET DATEFIRST`.
- `Hour` - `hour`, `hh`.
- `Minute` - `minute`, `mi`, `n`.
- `Second` - `second`, `ss`, `s`.
- `Millisecond` - `millisecond`, `ms`.
- `Microsecond` - `microsecond`, `mcs`.
- `Nanosecond` - `nanosecond`, `ns`.
- `TzOffset` - `tzoffset`, `tz`: offset from UTC, in minutes.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &DatePart) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DatePart`



### `builtins::datetime_clock::parse_datepart`

*Function*

Resolves a `datepart` keyword, whatever its case; `None` when it is not one.

`binder` is the intended caller: SQL Server refuses an unknown keyword while binding,
before a row exists, and only `binder` sees the keyword at that moment (`eval` gets it
as a value, `return_type` does not get it at all). The `eval` of this file calls it
again as a safety net (`datepart_eval` is private, so the link is spelled out rather
than made).

```rust
fn parse_datepart(name: &str) -> Option<DatePart>
```


## Module `context`

### `context::EvalContext`

*Trait*

Session-dependent information a built-in function may need while evaluating.

Implemented by the session and by [`StaticContext`] for tests. The methods
are read-only: a function never mutates the session through this trait.

**Methods:**

- `now_local`: Current date and time in the server's local time zone (`GETDATE()`, `SYSDATETIME()`).
- `now_utc`: Current date and time in UTC (`GETUTCDATE()`, `SYSUTCDATETIME()`).
- `rowcount`: Number of rows affected by the last statement (`@@ROWCOUNT`).
- `last_identity`: Last identity value inserted in the session (`@@IDENTITY`, `SCOPE_IDENTITY()`),
- `spid`: Session identifier (`@@SPID`).
- `current_database`: Name of the current database (`DB_NAME()`).
- `server_name`: Name of the server instance (`@@SERVERNAME`, `SERVERPROPERTY('ServerName')`).
- `object_id`: Resolves an object name to its `object_id` through the catalogue (`OBJECT_ID`),
- `object_id_when_stable`: What `OBJECT_ID` answers for `name`: [`EvalContext::object_id`] once the context has
- `object_name`: Resolves an `object_id` to its name through the catalogue (`OBJECT_NAME`),
- `variable`: Value of a session variable such as `@@ERROR` or `@@TRANCOUNT`, `None` when the
- `xact_state`: Transaction state of the session (`XACT_STATE()`), a `smallint`.
- `lock_timeout`: Lock timeout of the session in milliseconds (`@@LOCK_TIMEOUT`), as `SET LOCK_TIMEOUT`
- `trancount`: Number of open transactions in the session (`@@TRANCOUNT`).
- `host_name`: Name of the client workstation (`HOST_NAME()`), `None` when the client did not send
- `app_name`: Name of the client application (`APP_NAME()`), `None` when the client did not send
- `login_name`: Login name of the connection (`SUSER_SNAME()`), `None` outside a session.
- `user_name`: Database user name of the connection (`USER_NAME()`), `None` outside a session.
- `database_id`: Identifier of a database by name, or of the current database when `name` is `None`
- `database_name`: Name of a database from its identifier (`DB_NAME(id)`), `None` when no database has
- `schema_name`: Name of a schema from its identifier (`SCHEMA_NAME(id)`), `None` when no schema has
- `schema_id`: Identifier of a schema by name, or of the session's default schema when `name` is
- `scope_identity`: Last identity value generated in the current scope (`SCOPE_IDENTITY()`), `None`
- `ident_current`: Last identity value generated for a table, whatever the session or scope
- `datefirst`: First day of the week, `1` (Monday) to `7` (Sunday), as `SET DATEFIRST` left it.
- `language`: Language of the session, as `SET LANGUAGE` left it, used by `DATENAME` and by date
- `version_banner`: Text of `@@VERSION`. `None` lets `compat` fall back to the default banner.
- `edition`: `SERVERPROPERTY('Edition')`. `None` lets `compat` fall back to the default edition.
- `session_property`: Value of `SESSIONPROPERTY(name)`: `1` or `0` for a known option, `None` for an
- `local_net_address`: Local network address of the server endpoint
- `local_tcp_port`: TCP port of the local server endpoint (`CONNECTIONPROPERTY('local_tcp_port')`),
- `client_net_address`: Client network address (`CONNECTIONPROPERTY('client_net_address')`), when the
- `server_principal_sid`: The security identifier the server publishes for the login or server role `name`
- `database_file`: The file of the current database whose logical name is `name` (`FILEPROPERTY`): its
- `service_name`: The name of the service the server runs as (`@@SERVICENAME`), `None` by default and



### `context::StaticContext`

*Struct*

An [`EvalContext`] made of fixed values, without any session.

`now_local` and `now_utc` both return `now`; `last_identity`, `object_id`, `object_name`
and `variable` return `None`, and every method left out of the fields below keeps the
default of the trait. The `Default` value is 0001-01-01 00:00:00, SPID 0, empty database
and server names, `rowcount` 0, no host, application, login or user name, `datefirst` 7,
and the three transaction values of a session outside a transaction: `xact_state` 0,
`lock_timeout` -1, `trancount` 0.

**Fields:**
- `now: vauban_types::DateTime2` - Value returned by both `now_local` and `now_utc`.
- `spid: i16` - Value returned by `spid`.
- `database: String` - Value returned by `current_database`.
- `server_name: String` - Value returned by `server_name`.
- `rowcount: i64` - Value returned by `rowcount`.
- `host_name: Option<String>` - Value returned by `host_name`.
- `app_name: Option<String>` - Value returned by `app_name`.
- `login_name: Option<String>` - Value returned by `login_name`.
- `user_name: Option<String>` - Value returned by `user_name`.
- `datefirst: u8` - Value returned by `datefirst`; `7` in the `Default` value.
- `xact_state: i16` - Value returned by `xact_state`; `0` in the `Default` value.
- `lock_timeout: i32` - Value returned by `lock_timeout`; `-1` in the `Default` value.
- `trancount: i32` - Value returned by `trancount`; `0` in the `Default` value.
- `version_banner: Option<String>` - Value returned by `version_banner`; `None` in the `Default` value.
- `edition: Option<String>` - Value returned by `edition`; `None` in the `Default` value.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **EvalContext**
  - `fn now_local(self: &Self) -> DateTime2`
  - `fn now_utc(self: &Self) -> DateTime2`
  - `fn rowcount(self: &Self) -> i64`
  - `fn last_identity(self: &Self) -> Option<Decimal>`
  - `fn spid(self: &Self) -> i16`
  - `fn current_database(self: &Self) -> &str`
  - `fn server_name(self: &Self) -> &str`
  - `fn object_id(self: &Self, _name: &str) -> Option<i32>`
  - `fn object_name(self: &Self, _id: i32) -> Option<String>`
  - `fn variable(self: &Self, _name: &str) -> Option<Value>`
  - `fn host_name(self: &Self) -> Option<&str>`
  - `fn app_name(self: &Self) -> Option<&str>`
  - `fn login_name(self: &Self) -> Option<&str>`
  - `fn user_name(self: &Self) -> Option<&str>`
  - `fn datefirst(self: &Self) -> u8`
  - `fn xact_state(self: &Self) -> i16`
  - `fn lock_timeout(self: &Self) -> i32`
  - `fn trancount(self: &Self) -> i32`
  - `fn version_banner(self: &Self) -> Option<&str>`
  - `fn edition(self: &Self) -> Option<&str>`
  - `fn session_property(self: &Self, name: &str) -> Option<i32>`
- **Default**
  - `fn default() -> Self` - 0001-01-01 00:00:00, SPID 0, empty database and server names, `rowcount` 0, no
- **PartialEq**
  - `fn eq(self: &Self, other: &StaticContext) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> StaticContext`


## Module `registry`

### `registry::AggregateFactory`

*Type Alias*: `fn(...)`

Builds the accumulator of an aggregate from the type of its aggregated argument.

A plain function pointer, so that a [`FunctionDef`] stays `Copy` and usable in `const`.
One [`AggregateState`] is built per group.



### `registry::AggregateState`

*Trait*

Accumulator of an aggregate over the rows of one group.

Built by an [`AggregateFactory`], fed one value per row by `step`, then consumed by
`finish`.

**Methods:**

- `step`: Feeds one row's value to the accumulator.
- `finish`: Produces the aggregate result once every row of the group has been fed.
- `null_eliminated`: `true` when the accumulator ignored at least one `NULL` value, which makes the



### `registry::Arity`

*Enum*

Number of arguments a function accepts.

**Variants:**
- `Exact(u8)` - Exactly `n` arguments (`LEN(s)`: `Exact(1)`).
- `Range(u8, u8)` - Between `min` and `max` arguments, both included (`ROUND(x, n[, f])`: `Range(2, 3)`).
- `Variadic(u8)` - At least `min` arguments, no upper bound (`COALESCE(a, b, ...)`: `Variadic(2)`).

**Methods:**

- `fn accepts(self: &Self, n: usize) -> bool` - Returns `true` when a call with `n` arguments matches this arity.

**Traits:** Copy, Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Arity`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &Arity) -> bool`



### `registry::EvalArgs`

*Struct*

Arguments of one call, as the `executor` knows them at evaluation time.

The three fields describe the same call: `values[i]` is the already computed value of
the `i`-th argument and `types[i]` its declared type, in the order written in the
query. `values.len() == types.len()` is a **precondition of the caller**, not an error
case: an `eval` may read both slices up to the arity it declared without checking their
lengths. `result` is exactly the [`TypeInfo`] `check_call` returned for this same call,
so a function can trim or pad its result to the type the call was bound to.

The types travel with the values because a [`Value`] does not carry them:
`Value::String` says nothing about the declared length, the collation, or the
`varchar`/`nvarchar` family, which `DATALENGTH`, the truncation of `ISNULL` and
collation-aware searching all need. A structure rather than three parameters, so that a
later field costs nothing to the functions that ignore it.

**Generic Parameters:**
- 'a

**Fields:**
- `values: &'a [vauban_types::Value]` - Value of each argument, in call order.
- `types: &'a [vauban_types::TypeInfo]` - Declared type of each argument: same length and same order as `values`.
- `result: &'a vauban_types::TypeInfo` - Result type of the call, as `check_call` computed it from `types`.

**Traits:** Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Clone**
  - `fn clone(self: &Self) -> EvalArgs<'a>`



### `registry::FunctionDef`

*Struct*

A built-in function as the `binder` and the `executor` see it.

`return_type` and `eval` are plain function pointers, not closures, so that definitions
can live in `static` items. The registry hands out `&'static FunctionDef`.

**Fields:**
- `name: &'static str` - Name as written in T-SQL, `@@` prefix included for `@@VERSION`-style functions.
- `kind: FunctionKind` - Scalar or aggregate.
- `deterministic: bool` - `true` when the same arguments always produce the same result (Microsoft Learn,
- `arity: Arity` - Accepted number of arguments.
- `return_type: fn(...)` - Computes the result type from the argument types, at bind time.
- `eval: fn(...)` - Evaluates the function on one call's arguments, at execution time.
- `aggregate: Option<AggregateFactory>` - Accumulator factory, `Some` exactly when `kind` is [`FunctionKind::Aggregate`].

**Traits:** Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> FunctionDef`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `registry::FunctionKind`

*Enum*

Whether a function computes one value per row or one value per group.

**Variants:**
- `Scalar` - Scalar function: one result per evaluation (`LEN`, `GETDATE`, `@@SPID`).
- `Aggregate` - Aggregate function: one result per group of rows (`COUNT`, `SUM`, `MAX`).

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &FunctionKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> FunctionKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `registry::all`

*Function*

Every registered built-in function, sorted by name. For catalogue views and tests.

```rust
fn all() -> Vec<&'static FunctionDef>
```



### `registry::lookup`

*Function*

Finds a built-in function by name, ASCII case-insensitively.

Accepts ordinary names (`serverproperty`) and `@@`-prefixed ones (`@@version`). Does no
schema resolution: `dbo.fn` is not this crate's problem.

```rust
fn lookup(name: &str) -> Option<&'static FunctionDef>
```



### `registry::register`

*Function*

Registers a built-in function in the global registry.

Meant to be called at start-up, by `register_builtins` and by `compat`
(`@@VERSION`, `SERVERPROPERTY`). Takes ownership of `def` and keeps it for the life of
the process.

## Panics

When a function with the same name (any case) is already registered: this is a
programming error detected at initialisation.

```rust
fn register(def: FunctionDef)
```
