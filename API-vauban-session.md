# vauban-session

Crate `vauban-session`: connection life cycle. The TCP acceptance loop, one tokio
task per connection, the login sequence, the per-session state and `SET` options, the
batch and RPC dispatch, the `ResultSink` that turns engine results into TDS tokens, and
the ATTENTION handling. This is the async/sync boundary of the engine: the engine
crates are synchronous and run on the blocking pool.

# File plan

| File(s) | Contents |
|---|---|
| `server.rs`, `auth.rs` | acceptance loop, connection task, authentication contract |
| `login.rs` | LOGIN7 handling and the login response |
| `state.rs`, `set_options.rs` | per-session state and `SET` options |
| `sink.rs` | `ResultSink` and its TDS implementation |
| `batch.rs`, `fake_engine.rs` | the program of a batch or of a called level, the `WAITFOR DELAY` fallback |
| `procedures.rs` | calls: system procedures, `EXEC('…')` and `sp_executesql`, each in a level of its own |
| `signature.rs` | arguments of a call bound to the parameters a procedure declares |
| `statements.rs` | span, fragment and line of one statement inside the text it sits in |
| `cancel.rs` | ATTENTION handling |
| `disconnect.rs` | connection teardown and ATTENTION cleanup |
| `eval_context.rs` | `EvalContext` of the session for `sysfn` |
| `txn_request.rs` | TRANSACTION_MANAGER requests |
| `txn_session.rs` | the session transaction: opening, holding across batches, closing, descriptor |

## Contents

- [`auth`](#module-auth)
- [`batch`](#module-batch)
- [`batch::Session`](#methods-of-batchsession)
- [`cancel`](#module-cancel)
- [`login`](#module-login)
- [`prepared`](#module-prepared)
- [`procedures`](#module-procedures)
- [`rpc`](#module-rpc)
- [`rpc::ProcParam`](#methods-of-rpcprocparam)
- [`server`](#module-server)
- [`server::Engine`](#methods-of-serverengine)
- [`server::Server`](#methods-of-serverserver)
- [`set_options`](#module-set_options)
- [`set_options::SetOptions`](#methods-of-set_optionssetoptions)
- [`signature`](#module-signature)
- [`sink`](#module-sink)
- [`state`](#module-state)

## Module `auth`

### `auth::Authenticator`

*Trait*

Checks a SQL login (user name and password from the LOGIN7, [MS-TDS] 2.2.6.4) and
returns the [`Principal`] the session runs as.

Implementations are shared by every connection through `ServerConfig::authenticator`,
hence `Send + Sync`. A refused login is a `SqlError` (18456); the caller turns it into
the error token and closes the connection.

The `state` of a refused login is the **server-side** detail (5: the login does not
exist, 8: the password is wrong). The server logs it and sends the client the generic
state (see `server.rs`): the detail does not reach the wire.

**Methods:**

- `authenticate`: Authenticates `user` with `password`.



### `auth::NoAuth`

*Struct*

The `--no-auth` mode: a login is accepted as given, empty password included, with the
`sysadmin` role. Meant for development.

**Unit Struct**

**Traits:** Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> NoAuth`
- **Clone**
  - `fn clone(self: &Self) -> NoAuth`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Authenticator**
  - `fn authenticate(self: &Self, user: &str, _password: &str) -> SqlResult<Principal>`



### `auth::Principal`

*Struct*

The identity a session runs as, once the login is accepted.

**Fields:**
- `login: String` - Login name as accepted (`sa` for the built-in administrator).
- `is_sysadmin: bool` - `true` when the login has the `sysadmin` role. `sa` and the `--no-auth` mode both

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &Principal) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Principal`



### `auth::SaPasswordAuthenticator`

*Struct*

The default authenticator: the single login `sa` with the password
given at start-up. The login name is compared without regard to case (SQL Server logins
follow the server collation, case-insensitive by default), the password byte for byte.

`Debug` is implemented by hand so that the password never reaches a log line.

**Tuple Struct**: `(String)`

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SaPasswordAuthenticator`
- **Authenticator**
  - `fn authenticate(self: &Self, user: &str, password: &str) -> SqlResult<Principal>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut std::fmt::Formatter) -> std::fmt::Result`


## Module `batch`

### `batch::Session`

*Struct*

The state and the execution of one connection after its login.

**Methods:**

- `fn run_nested(self: & mut Self, text: &str, params: &[NestedParam], sink: & mut dyn ResultSink) -> SqlResult<NestedOutcome>` - Runs `text` like the body of `sp_executesql` an RPC calls: a level of its own whose
- `fn new(engine: Arc<Engine>, state: SessionState) -> Self` - Wraps the state built at login with the shared engine.
- `fn state(self: &Self) -> &SessionState` - The state of the session (SPID, database, `SET` options…).
- `fn cancel_handle(self: &Self) -> CancelHandle` - A handle that cancels the running request (ATTENTION).
- `fn run_batch(self: & mut Self, text: &str, sink: & mut dyn ResultSink) -> SqlResult<()>` - Runs a SQL batch ([MS-TDS] 2.2.6.7): one DONE per statement, in order, `more` set on
- `fn run_rpc(self: & mut Self, rpc: &Rpc, sink: & mut dyn ResultSink) -> SqlResult<()>` - Runs an RPC ([MS-TDS] 2.2.6.6). Same contract as [`super::batch::Session::run_batch`].

**Trait Implementations:**

- **Drop**
  - `fn drop(self: & mut Self)` - Rolls back a transaction the connection left open and gives locks back through


## Methods of `batch::Session`

### `batch::Session::run_batch`

*Function*

Runs a SQL batch ([MS-TDS] 2.2.6.7): one DONE per statement, in order, `more` set on
every DONE but the last.

Contract: every error destined to the client goes through `sink.error(..)` and the
method returns `Ok(())`. An `Err(e)` is an **internal** error (channel closed,
cancelled request) and means the response is incomplete; the connection task
(`server.rs`) is what turns it into a DONE `ATTN` or drops the connection.

```rust
fn run_batch(self: & mut Self, text: &str, sink: & mut dyn ResultSink) -> SqlResult<()>
```


## Module `cancel`

### `cancel::CancelHandle`

*Struct*

A shared flag that asks the running request to stop. Cloning gives another handle on
the same flag.

**Methods:**

- `fn new() -> Self` - A handle whose request is not cancelled.
- `fn cancel(self: &Self)` - Asks the running request to stop at its next check.

**Trait Implementations:**

- **Default**
  - `fn default() -> CancelHandle`
- **Clone**
  - `fn clone(self: &Self) -> CancelHandle`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `login`

### `login::EDITION`

*Constant*: `&str`

`SERVERPROPERTY('Edition')` and the last line of [`VERSION_BANNER`].



### `login::PRODUCT_VERSION`

*Constant*: `&str`

Product version announced in LOGINACK, `@@VERSION` and `SERVERPROPERTY('ProductVersion')`:
the product version drivers expect.

Defined here (and not in `compat`, which depends on `session` and re-exports it), so
that the crate has a single definition of it.



### `login::PROGRAM_NAME`

*Constant*: `&str`

`ProgName` of LOGINACK ([MS-TDS] 2.2.7.14). Default product name.



### `login::VERSION_BANNER`

*Constant*: `&str`

Default text of `SELECT @@VERSION`. Four lines, the first ending with a space, the
last three starting with a tab. Product name, copyright and edition are VaubanDB:
an alternative, not a Microsoft product.
[`PRODUCT_VERSION`] stays the numeric surface the drivers read.



### `login::banner_with_edition`

*Function*

Rewrites the last line of [`VERSION_BANNER`] so that `@@VERSION` and
`SERVERPROPERTY('Edition')` stay in agreement when only the edition is overridden.

```rust
fn banner_with_edition(edition: &str) -> String
```


## Module `prepared`

### `prepared::PreparedStatements`

*Struct*

Per-session table of prepared handles. Handles start at 1 and are not reused.


## Module `procedures`

### `procedures::NestedOutcome`

*Struct*

What a called level leaves behind once its tokens are sent.

**Fields:**
- `outputs: Vec<(String, vauban_types::Value)>` - Final values of the `output` parameters, in declaration order.
- `return_status: i32` - `RETURN` status: the value of an explicit `RETURN`, `0` on a text that ran to its end
- `rowcount: i64` - `@@ROWCOUNT` once the text is done: what its last executed statement left, unchanged
- `failed: bool` - `true` when an error of the text, or of a text it called, reached the client.
- `had_result_set: bool` - `true` when the nested text emitted at least one result set.

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> NestedOutcome`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &NestedOutcome) -> bool`



### `procedures::NestedParam`

*Struct*

One parameter of a called level, declared before its text is bound.

**Fields:**
- `name: String` - Variable name, `@` included.
- `ty: vauban_types::TypeInfo` - Declared type sent in metadata and used for binding.
- `value: vauban_types::Value` - Initial value before the text runs.
- `output: bool` - When `true`, the final value is returned in [`NestedOutcome::outputs`].

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> NestedParam`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &NestedParam) -> bool`


## Module `rpc`

### `rpc::DescribeKind`

*Enum*

Which of the two descriptions a [`ProcAction::Describe`] asks for.

**Variants:**
- `FirstResultSet` - Columns of the first result set of the batch.
- `UndeclaredParameters` - Parameters the batch uses without declaring them.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &DescribeKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DescribeKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `rpc::ProcAction`

*Enum*

What the session should do after a system procedure has been resolved.

**Variants:**
- `ExecuteSql{ statement: String, params: Vec<ProcParam> }` - `sp_executesql`: run a statement with bound parameters.
- `Prepare{ statement: String, params: Vec<vauban_parser::ParameterDeclaration>, handle_arg: usize, execute_with: Option<Vec<ProcParam>> }` - `sp_prepare` or `sp_prepexec`: prepare a handle, optionally executing once.
- `Execute{ handle: i32, params: Vec<ProcParam> }` - `sp_execute`: run a prepared handle with new parameter values.
- `Unprepare{ handle: i32 }` - `sp_unprepare`: drop a prepared handle.
- `Template{ sql: String, params: Vec<ProcParam> }` - Catalog procedure template (T-SQL batch on the current database).
- `Static{ columns: Vec<StaticResultColumn>, rows: Vec<Vec<vauban_types::Value>> }` - Static result set, such as `sp_datatype_info_100`.
- `Describe{ statement: String, kind: DescribeKind, columns: Vec<StaticResultColumn> }` - A call that asks for the shape of a T-SQL batch instead of running it.
- `Refuse(vauban_errors::SqlError)` - Known procedure deliberately refused (for example cursor RPCs).

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ProcAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ProcAction`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `rpc::ProcArg`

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

- **PartialEq**
  - `fn eq(self: &Self, other: &ProcArg<'a>) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ProcArg<'a>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `rpc::ProcParam`

*Struct*

One bound parameter of dynamic SQL, ready for the session to execute.

**Fields:**
- `name: String` - Parameter name, `@` included.
- `ty: vauban_types::TypeInfo` - Declared type.
- `value: vauban_types::Value` - Bound value.
- `output: bool` - True when the declaration or the call marked the parameter `OUTPUT`.

**Methods:**

- `fn declared_type(ty: &DataType, position: u32) -> SqlResult<TypeInfo>` - The type a declared procedure parameter carries, nullable, or the 2715 or 2716 that
- `fn bound_value(value: &Value, from: &TypeInfo, declared: &TypeInfo) -> SqlResult<Value>` - `value`, an argument of type `from`, converted to the `declared` type of the

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ProcParam`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ProcParam) -> bool`



### `rpc::StaticResultColumn`

*Struct*

One column of a static procedure result set.

**Fields:**
- `name: String` - Column name sent in COLMETADATA.
- `ty: vauban_types::TypeInfo` - SQL type, nullability and collation sent in COLMETADATA.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> StaticResultColumn`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &StaticResultColumn) -> bool`



### `rpc::SystemProcedureResolver`

*Type Alias*: `dyn Fn`

Resolver of system procedures: maps a procedure name and its arguments to the action the
session runs, or `None` when the name is not a system procedure (error 2812).

`vauban-compat` provides one (`resolve_system_procedure`); the caller that builds the
[`crate::Engine`] hands it over with [`crate::Engine::with_system_procedures`], which keeps
`session` free of a dependency on `compat`.


## Methods of `rpc::ProcParam`

### `rpc::ProcParam::bound_value`

*Function*

`value`, an argument of type `from`, converted to the `declared` type of the
parameter it is bound to, the way the parameter receives it in the called text.

## Errors

The refusals [`bound_argument`] lists.

```rust
fn bound_value(value: &Value, from: &TypeInfo, declared: &TypeInfo) -> SqlResult<Value>
```


## Module `server`

### `server::ConnectionLimits`

*Struct*

Bounds on what one client may hold of the server before its login and after it.

**Fields:**
- `login_timeout: std::time::Duration` - Time a connection has, from its acceptance, to complete the PRELOGIN exchange, the
- `max_connections: usize` - Connections served at once. The one beyond is answered error 17809 at its LOGIN7
- `max_message_size: Option<usize>` - Largest client message after the login, in payload bytes; `None` keeps the 32 MiB

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ConnectionLimits`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> Self`
- **PartialEq**
  - `fn eq(self: &Self, other: &ConnectionLimits) -> bool`



### `server::DEFAULT_LOGIN_TIMEOUT`

*Constant*: `std::time::Duration`

Default of [`ConnectionLimits::login_timeout`].



### `server::DEFAULT_MAX_CONNECTIONS`

*Constant*: `usize`

Default of [`ConnectionLimits::max_connections`]: the largest value the
`user connections` server option accepts.



### `server::Engine`

*Struct*

What the sessions share: the storage engine, the transaction manager and the
catalogue.

`session` does not construct a storage: `cli` chooses `MemoryStorage` and
hands it over. The three fields are shared behind `Arc`s because a session keeps the
engine alive while it runs a statement (the binder takes a snapshot through them).

[`Engine::new`] builds the [`TransactionManager`] over the storage and runs
[`Catalog::bootstrap`], so that a fresh instance holds its system databases before the
first login. [`Engine::with_system_procedures`] builds it likewise and installs the
resolver of system procedures.

**Fields:**
- `storage: std::sync::Arc<dyn Storage>` - The storage engine behind every table.
- `txn: std::sync::Arc<vauban_txn::TransactionManager>` - The transaction manager a session begins its transactions with.
- `catalog: std::sync::Arc<vauban_catalog::Catalog>` - The metadata of the instance, bootstrapped by [`Engine::new`].

**Methods:**

- `fn new(storage: Arc<dyn Storage>) -> Self` - Builds the engine over the storage the caller chose: a [`TransactionManager`] on
- `fn with_system_procedures(storage: Arc<dyn Storage>, resolver: Arc<SystemProcedureResolver>) -> Self` - Builds the engine as [`Engine::new`] does, with `resolver` serving the system



### `server::REQUEST_THREAD_STACK_SIZE`

*Constant*: `usize`

Stack of each thread of the tokio runtime that serves a request.

`session` runs a batch on the blocking pool (`spawn_blocking`, [`run_request`]), where
the parse, the binding and the execution recurse over one tree on one thread. A stack
overflow in Rust aborts the **process**, so the depth guards of `parser`
(`MAX_NESTING_DEPTH`) and of `binder` (`MAX_BIND_DEPTH`) are set against the stack this
constant fixes: narrowing it without lowering those two guards moves the abort back
within reach.

`cli` hands this number to `Builder::thread_stack_size`; tokio applies it to its
workers and to its blocking pool alike.

The cost is address space first, resident memory second: a thread reserves its stack and
touches the pages it uses. The blocking pool of tokio is capped at 512 threads, so the
reservation it can reach is 512 x 16 MiB = 8 GiB of virtual size; 100 simultaneous
connections reserve 100 x 16 MiB = 1.6 GiB while their requests run.



### `server::Server`

*Struct*

The TCP front of the engine: accepts connections and runs one task per connection.

**Methods:**

- `fn new(engine: Arc<Engine>, cfg: ServerConfig) -> Self` - Builds a server with [`ConnectionLimits::default`]; nothing is bound until
- `fn with_limits(self: Self, limits: ConnectionLimits) -> Self` - Replaces the connection limits of the server.
- `fn serve(self: Self, listener: TcpListener, shutdown: CancellationToken) -> Result<(), InternalError>` - Accepts connections on `listener` until `shutdown` is cancelled, then stops



### `server::ServerConfig`

*Struct*

Per-server settings, shared by every connection.

**Fields:**
- `encrypt: vauban_tds::EncryptPolicy` - Encryption policy applied at PRELOGIN. `Copy`: passed by
- `tls: Option<std::sync::Arc<rustls::ServerConfig>>` - TLS configuration; required as soon as `encrypt` may lead to encryption.
- `authenticator: std::sync::Arc<dyn Authenticator>` - Checks SQL logins.
- `server_name: String` - Server name announced at login (`@@SERVERNAME`).
- `default_packet_size: u16` - Packet size granted when the client requests no size.
- `program_name: Option<String>` - LOGINACK `ProgName`. `None` uses [`crate::PROGRAM_NAME`].
- `version_banner: Option<String>` - `@@VERSION` text. `None` uses [`crate::VERSION_BANNER`].
- `edition: Option<String>` - `SERVERPROPERTY('Edition')`. `None` uses [`crate::EDITION`].


## Methods of `server::Engine`

### `server::Engine::new`

*Function*

Builds the engine over the storage the caller chose: a [`TransactionManager`] on
that storage, then [`Catalog::bootstrap`], which creates the system databases when
they are not there yet and finds them when they are.

The signature stays infallible so that `cli` keeps writing `Engine::new(storage)`.
Two engines may be built over one storage: the second bootstrap
creates nothing (unit test
`engine_new_is_idempotent_enough_for_two_engines_on_same_storage`).

## Panics

When the bootstrap fails — a storage error, or a transaction the manager refuses to
commit. An instance without a catalogue serves nothing, so this is a failure of
start-up, where a panic is allowed; the message carries the
[`InternalError`] the catalogue returned (unit test
`engine_new_panics_with_the_bootstrap_error_when_the_storage_refuses`).

```rust
fn new(storage: Arc<dyn Storage>) -> Self
```



### `server::Engine::with_system_procedures`

*Function*

Builds the engine as [`Engine::new`] does, with `resolver` serving the system
procedures a session calls by RPC or by `EXEC`.

The resolver belongs to this engine: two engines in one process may carry different
resolvers, and an engine built by [`Engine::new`] carries no resolver.

## Panics

As [`Engine::new`].

```rust
fn with_system_procedures(storage: Arc<dyn Storage>, resolver: Arc<SystemProcedureResolver>) -> Self
```


## Methods of `server::Server`

### `server::Server::serve`

*Function*

Accepts connections on `listener` until `shutdown` is cancelled, then stops
accepting, cancels every connection (child token), waits at most five seconds for
them to finish and returns `Ok(())`.

A failed `accept` is logged and retried after a short pause; a client error never
ends the loop.

```rust
fn serve(self: Self, listener: TcpListener, shutdown: CancellationToken) -> Result<(), InternalError>
```


## Module `set_options`

### `set_options::DateFormat`

*Enum*

Order of the day, month and year parts when a string is converted to a date.

**Variants:**
- `Mdy` - `mdy`, the default of `us_english`.
- `Dmy` - `dmy`.
- `Ymd` - `ymd`.
- `Ydm` - `ydm`.
- `Myd` - `myd`.
- `Dym` - `dym`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> DateFormat`
- **PartialEq**
  - `fn eq(self: &Self, other: &DateFormat) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DateFormat`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `set_options::SetOptions`

*Struct*

Options of a session settable with `SET`.

The defaults are those of a client connection: the ones the ODBC and OLE DB drivers set
when they connect, which the TDS login sequence mirrors.

## What each option does

Every field carries one of three mentions, and `tests/set_options_effects.rs`
(`every_option_is_documented`) fails when one has none:

- **Honoured**: the option changes what a client observes, and a test proves it;
- **No effect**: nothing the engine runs can reveal it (no lock, no cursor), so
  honouring it would be pretending;
- **Deliberate difference from SQL Server**: a client can tell the difference and the
  engine does not follow SQL Server.

Where an option is *read* decides whether a `SET` reaches the statements that follow it
in the **same batch**. Options read at execution (`to_binder`, `EvalContext`) do: `SET
NOCOUNT ON; SELECT 1;` clears `DONE_COUNT` on that very `SELECT` here as on SQL Server.
`QUOTED_IDENTIFIER` is read during parsing too: batch preparation simulates each `SET`
before reparsing the following statement (`parse_options`).

**Fields:**
- `ansi_nulls: bool` - `SET ANSI_NULLS`: comparisons with NULL follow ISO.
- `ansi_padding: bool` - `SET ANSI_PADDING`: trailing blanks and zeros are kept.
- `ansi_warnings: bool` - `SET ANSI_WARNINGS`: ISO warnings on NULL aggregation, overflow, division by zero.
- `ansi_null_dflt_on: bool` - `SET ANSI_NULL_DFLT_ON`: columns without `NULL`/`NOT NULL` are nullable.
- `arithabort: bool` - `SET ARITHABORT`: overflow and division by zero end the query.
- `arithignore: bool` - `SET ARITHIGNORE`: overflow and division by zero return no message.
- `concat_null_yields_null: bool` - `SET CONCAT_NULL_YIELDS_NULL`: `NULL + 'a'` is NULL.
- `quoted_identifier: bool` - `SET QUOTED_IDENTIFIER`: `"..."` delimits identifiers.
- `nocount: bool` - `SET NOCOUNT`: no "N rows affected" message, DONE without row count.
- `xact_abort: bool` - `SET XACT_ABORT`: a run-time error rolls back the transaction.
- `implicit_transactions: bool` - `SET IMPLICIT_TRANSACTIONS`: a transaction opens implicitly before some statements.
- `cursor_close_on_commit: bool` - `SET CURSOR_CLOSE_ON_COMMIT`: open cursors close at commit.
- `numeric_roundabort: bool` - `SET NUMERIC_ROUNDABORT`: loss of precision is an error.
- `textsize: i32` - `SET TEXTSIZE`: bytes returned for `text`, `ntext`, `varchar(max)`... columns.
- `lock_timeout: i32` - `SET LOCK_TIMEOUT`: milliseconds to wait for a lock, `-1` waits forever.
- `dateformat: DateFormat` - `SET DATEFORMAT`: order of the date parts when parsing strings.
- `datefirst: u8` - `SET DATEFIRST`: first day of the week, 1 = Monday ... 7 = Sunday.
- `language: String` - `SET LANGUAGE`: language of the messages and of the date parsing.
- `deadlock_priority: i8` - `SET DEADLOCK_PRIORITY`: `-10..=10`, `LOW` = -5, `NORMAL` = 0, `HIGH` = 5.

**Methods:**

- `fn parse_options(self: &Self) -> ParseOptions` - The options the **parser** depends on.
- `fn to_binder(self: &Self) -> BinderOptions` - The options **typing and evaluation** depend on.

**Traits:** Eq

**Trait Implementations:**

- **Default**
  - `fn default() -> Self`
- **Clone**
  - `fn clone(self: &Self) -> SetOptions`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SetOptions) -> bool`



### `set_options::begin_autocommit_txn`

*Function*

Opens a one-statement transaction on the session's database at its isolation level.

When the level is [`IsolationLevel::Snapshot`] and the database has not turned
`ALLOW_SNAPSHOT_ISOLATION` on, the transaction manager refuses `begin_in`; this opens
at the session level on the default database instead and leaves 3952 to
[`guard_snapshot_table_read`] on the first user-table read
(`tests/isolation_options.rs`, `snapshot_without_the_database_option`).

```rust
fn begin_autocommit_txn(state: &crate::state::SessionState, storage: &std::sync::Arc<dyn Storage>, txn: &vauban_txn::TransactionManager) -> vauban_errors::SqlResult<vauban_txn::TxnHandle>
```



### `set_options::lock_timeout_from_ms`

*Function*

The [`LockTimeout`] that matches a `SET LOCK_TIMEOUT` value.

```rust
fn lock_timeout_from_ms(ms: i32) -> vauban_txn::LockTimeout
```



### `set_options::sync_exec_session`

*Function*

Copies the session options the executor reads into `exec`.

```rust
fn sync_exec_session(state: &crate::state::SessionState, exec: & mut vauban_executor::ExecSession)
```


## Methods of `set_options::SetOptions`

### `set_options::SetOptions::parse_options`

*Function*

The options the **parser** depends on.

`QUOTED_IDENTIFIER` alone: it decides whether `"a"` is a delimited identifier or a
character string literal, which is a lexing question and nothing else.

During batch preparation, `session` advances a cloned option state after every `SET`
and reparses the following statement with this value. The live option is changed only
later, if execution reaches that `SET`.

```rust
fn parse_options(self: &Self) -> ParseOptions
```



### `set_options::SetOptions::to_binder`

*Function*

The options **typing and evaluation** depend on.

The five booleans of `binder::SessionOptions` are the only contract shared with
`binder` and `executor`, which know nothing of this crate. The values are always
those of the live connection: `binder::SessionOptions::default()` is a value for
the tests of that crate (it has `arithabort: true`), not a fallback for a session,
whose default is `arithabort: false`.

```rust
fn to_binder(self: &Self) -> BinderOptions
```


## Module `signature`

### `signature::CallForm`

*Enum*

What kind of call binds its arguments, which decides the errors it raises and their
order (module documentation).

**Generic Parameters:**
- 'q

**Variants:**
- `Procedure` - An `EXECUTE` of a procedure, or its RPC.
- `ParameterizedQuery(&'q str)` - The values `sp_executesql` binds to its declaration list; the text is the

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &CallForm<'q>) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> CallForm<'q>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `signature::ParamDefault`

*Enum*

The value a parameter takes when the call does not supply it.

**Generic Parameters:**
- 's

**Variants:**
- `Required` - No default: the call must supply the parameter.
- `Null` - `NULL`.
- `Int(i32)` - An `int`.
- `Bit(bool)` - A `bit`.
- `Text(&'s str)` - A character string.

**Traits:** Copy, Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ParamDefault<'s>) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ParamDefault<'s>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `signature::ProcSignature`

*Struct*

The parameters of a procedure, as a call binds its arguments to them.

**Generic Parameters:**
- 's

**Fields:**
- `procedure: &'s str` - Name of the procedure, as its errors name it.
- `params: &'s [SignatureParam<'s>]` - Parameters, in declaration order.

**Traits:** Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ProcSignature<'s>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `signature::SignatureParam`

*Struct*

One parameter of a [`ProcSignature`].

**Generic Parameters:**
- 's

**Fields:**
- `name: &'s str` - Name, `@` included, as the bound [`ProcParam`] and the errors carry it.
- `aliases: &'s [&'s str]` - Other names the parameter answers to.
- `ty: vauban_types::SqlType` - Declared type; the bound value is converted to it.
- `default: ParamDefault<'s>` - Value taken when the call does not supply the parameter.
- `output: bool` - Declared `OUTPUT`.
- `read_only: bool` - Declared `READONLY`. Binding does not read it; it travels with the signature for the

**Methods:**

- `fn new(name: &'s str, ty: SqlType) -> Self` - A parameter `name` of type `ty`, defaulting to `NULL`, neither `OUTPUT` nor
- `fn required(self: Self) -> Self` - The same parameter, without default.
- `fn with_default(self: Self, default: ParamDefault<'s>) -> Self` - The same parameter, with `default`.
- `fn with_aliases(self: Self, aliases: &'s [&'s str]) -> Self` - The same parameter, also answering to `aliases`.
- `fn output(self: Self) -> Self` - The same parameter, declared `OUTPUT`.
- `fn answers_to(self: &Self, name: &str) -> bool` - Whether an argument written `name =` fills this parameter, case aside.

**Traits:** Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SignatureParam<'s>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `signature::bind_arguments`

*Function*

Binds `args` to the parameters of `signature`, one [`ProcParam`] per parameter in
declaration order.

A supplied value is converted to the declared type ([`ProcParam::bound_value`]); an
unsupplied parameter takes its default. The bound parameter is `OUTPUT` when its
declaration is.

## Errors

The first error of the order the module documentation gives for `form`.

```rust
fn bind_arguments(signature: &ProcSignature, form: CallForm, args: &[crate::rpc::ProcArg]) -> vauban_errors::SqlResult<Vec<crate::rpc::ProcParam>>
```



### `signature::is_unicode_text`

*Function*

Whether a type carries Unicode text: `nchar` or `nvarchar`.

```rust
fn is_unicode_text(ty: &vauban_types::TypeInfo) -> bool
```


## Module `sink`

### `sink::ResultSink`

*Trait*

Where the results of a statement go: implemented for TDS here, and by the recording
sinks of the tests.

Rule of the DONE: `done(rowcount, more)` does not carry the error flag. A call to
`error()` since the last `done()` makes the TDS implementation emit
`DoneStatus::ERROR`; `cur_cmd` is the one [`ResultSink::next_cur_cmd`] named since the
last `done()`, else 0xC1 (SELECT) when `columns()` was emitted since then, 0 otherwise.

**Methods:**

- `columns`: A result set starts: the metadata of its columns ([MS-TDS] 2.2.7 COLMETADATA).
- `row`: One row of the current result set, one value per column ([MS-TDS] 2.2.7 ROW).
- `done`: A statement ends: `rowcount` when the count is meaningful, `more` when another
- `info`: An informational message ([MS-TDS] 2.2.7 INFO).
- `error`: An error destined to the client ([MS-TDS] 2.2.7 ERROR).
- `env_change`: A change of the session environment ([MS-TDS] 2.2.7 ENVCHANGE).
- `return_value`: The value of an OUTPUT parameter of an RPC ([MS-TDS] 2.2.7 RETURNVALUE).
- `return_status`: The return status of a stored procedure ([MS-TDS] 2.2.7 RETURNSTATUS).
- `done_in_proc`: A statement ends inside a nested batch or a procedure ([MS-TDS] 2.2.7 DONEINPROC).
- `done_proc`: The nested batch or procedure ends: DONEPROC after the last DONEINPROC
- `next_cur_cmd`: The `CurCmd` of the next `done` or `done_in_proc`, which closes a statement of that



### `sink::TdsSink`

*Struct*

The `ResultSink` of a TDS connection: turns every call into a `Token` and sends it to
the connection task through a bounded channel.

The sender is owned by the sink and dropped with it, so the receiver sees the end of
the channel exactly when the request is over: the connection task needs no other
signal.

**Methods:**

- `fn new(tx: mpsc::Sender<Token>) -> Self` - A sink for a SQL batch: `done()` emits `Token::Done`.

**Trait Implementations:**

- **ResultSink**
  - `fn columns(self: & mut Self, cols: &[ColumnMeta]) -> SqlResult<()>`
  - `fn row(self: & mut Self, row: &[Value]) -> SqlResult<()>`
  - `fn done(self: & mut Self, rowcount: Option<u64>, more: bool) -> SqlResult<()>`
  - `fn done_in_proc(self: & mut Self, rowcount: Option<u64>, more: bool) -> SqlResult<()>`
  - `fn done_proc(self: & mut Self, rowcount: Option<u64>) -> SqlResult<()>`
  - `fn info(self: & mut Self, msg: &InfoMessage) -> SqlResult<()>`
  - `fn next_cur_cmd(self: & mut Self, cur_cmd: u16) -> SqlResult<()>`
  - `fn error(self: & mut Self, err: &SqlError) -> SqlResult<()>`
  - `fn env_change(self: & mut Self, change: &EnvChange) -> SqlResult<()>`
  - `fn return_value(self: & mut Self, name: &str, ty: &TypeInfo, value: &Value) -> SqlResult<()>`
  - `fn return_status(self: & mut Self, status: i32) -> SqlResult<()>`


## Module `state`

### `state::IdentityInsertTable`

*Struct*

The table `SET IDENTITY_INSERT` opened on this session, in three parts stripped of the
`[...]` and `"..."` that the statement may have written around them, so that an `OFF`
spelled another way closes what an `ON` opened (`set_options.rs`,
`parse_identity_table`).

**Fields:**
- `database: String` - Current database when the option was opened, or the database part of the name.
- `schema: String` - Schema part of the name, or `dbo` when the statement omitted it.
- `name: String` - Object part of the name.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> IdentityInsertTable`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &IdentityInsertTable) -> bool`



### `state::SessionState`

*Struct*

Per-connection state, built by `server.rs` once the login is accepted:
`SessionState::new(spid)` then the fields of the LOGIN7.

Not held here yet: the batch variables.

**Fields:**
- `spid: i16` - `@@SPID`, also written in every packet header ([MS-TDS] 2.2.3.1.4).
- `database: String` - Current database.
- `login: String` - Login name as accepted by the `Authenticator`.
- `app_name: String` - `AppName` of the LOGIN7 ([MS-TDS] 2.2.6.4).
- `hostname: String` - `HostName` of the LOGIN7 ([MS-TDS] 2.2.6.4).
- `packet_size: u16` - Packet size negotiated at login, in force after the login response.
- `options: crate::set_options::SetOptions` - `SET` options of the session, at their client-connection defaults until a `SET`
- `isolation: vauban_txn::IsolationLevel` - `SET TRANSACTION ISOLATION LEVEL`, [`IsolationLevel::ReadCommitted`] by default.
- `rowcount: i64` - `@@ROWCOUNT`: rows produced or affected by the **previous** statement of the
- `last_error: u32` - `@@ERROR`: number of the error the last statement raised, `0` when it succeeded.
- `last_identity: Option<vauban_types::Decimal>` - `@@IDENTITY` and `SCOPE_IDENTITY()` without trigger nor procedure: the last identity
- `trancount: i32` - `@@TRANCOUNT`: how many `BEGIN TRANSACTION` are open. Kept in step with
- `transaction_descriptor: u64` - Opaque descriptor handed to the client for its current transaction, or `0` when
- `version_banner: String` - `@@VERSION` for this instance.
- `edition: String` - `SERVERPROPERTY('Edition')` for this instance.
- `server_name: String` - Name this instance answers to `@@SERVERNAME` and `SERVERPROPERTY('ServerName')`,
- `identity_insert: Option<IdentityInsertTable>` - Table whose identity column currently accepts an explicit value, or no table.
- `prepared: crate::prepared::PreparedStatements` - Handles allocated by `sp_prepare` / `sp_prepexec` on this connection.

**Methods:**

- `fn new(spid: i16) -> Self` - A fresh state for `spid`: database `master`, default `SET` options and isolation

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> SessionState`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SessionState) -> bool`
