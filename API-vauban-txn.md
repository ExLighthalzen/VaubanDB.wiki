# vauban-txn

Crate `vauban-txn`: transactions — identifiers, isolation levels, MVCC snapshots, write
locks, conflict detection, savepoints.

# Life cycle

The public types and the shape of the API are what `catalog`, `binder`, `executor` and
`session` name in their signatures. The life cycle of a transaction runs over the
`vauban_storage::Storage` contract:

- [`TransactionManager::begin`] hands out [`TxnId`](vauban_storage::TxnId)s from `1`, one
  more at each call up to the bound documented on that method, and keeps the list of open
  transactions returned by [`TransactionManager::active_sessions`];
- [`TransactionManager::commit`] and [`TransactionManager::rollback`] call `storage` and
  then close the transaction, in that order;
- [`TransactionManager::statement_snapshot`] builds the
  [`Snapshot`](vauban_storage::Snapshot) a statement reads through, and
  [`TransactionManager::snapshot_horizon`] the identifier `Storage::vacuum` takes.

Savepoints and deferred DDL sit on top of it (`tests/txn_actions.rs`):

- [`TransactionManager::savepoint`] and [`TransactionManager::rollback_to`] wrap
  `Storage::savepoint` / `Storage::rollback_to`;
- [`TransactionManager::register_on_commit`] defers a [`CommitAction`] — a `DROP` the
  caller does not apply yet — to the commit, in registration order;
- [`TransactionManager::register_on_rollback`] keeps the [`RollbackAction`] that
  compensates a `CREATE` already applied to `storage`, run in reverse order at rollback;
- `rollback_to` runs the compensations registered after the savepoint and forgets the
  registrations made after it.

The **versioning** engine is carried by `storage`: a transaction sees its own writes
before it commits and not those of another open one (`tests/txn_basic.rs`).

# The lock manager

[`LockManager`] is the **locking** engine, the part that carries no SQL meaning: the seven
[`LockMode`]s and their compatibility matrix, [`LockResource::Row`] and
[`LockResource::Table`], a FIFO queue per resource, conversion of a mode already held, and
a wait bounded by [`LockTimeout`] or cut short by a [`LockWait`] token (`tests/lock.rs`).
[`TransactionManager::lock_row`] takes an `X` on the row and `commit` / `rollback` give the
locks back (`tests/lock.rs`, `commit_releases_locks`, `rollback_releases_locks`).

What that manager does **not** decide is filled in around it: the numbers 1222 and 1205
and the wait-for graph (`deadlock.rs`), the two database options and the `SNAPSHOT`
conflict (`snapshot_modes.rs`), the table hints and escalation (`table_lock.rs`), and
what the `sys.dm_tran_*` views will read (`info.rs`): [`TxnInfo`] with its [`TxnState`]
from [`TransactionManager::active_sessions`], and [`LockInfo`] with its [`LockStatus`]
from [`TransactionManager::active_locks`], holders and waiters copied under one guard of
the lock table (`tests/info.rs`). No view, row or column is built here: that belongs to
the catalog. Table hints are served by [`TransactionManager::table_lock`]
(`table_lock.rs`, `tests/table_lock.rs`).

# The two database options

`READ_COMMITTED_SNAPSHOT` and `ALLOW_SNAPSHOT_ISOLATION` are pushed per database by
[`TransactionManager::set_versioning_options`] and read back by
[`TransactionManager::versioning_options`]; both are off until pushed.
[`TransactionManager::begin_in`] opens a transaction on a database and refuses
`SNAPSHOT` where the second option is off, and [`TransactionManager::versioning_mode`]
says which engine serves the reads of a transaction ([`VersioningMode`]). Under
[`VersioningMode::StatementSnapshot`] a `READ COMMITTED` read takes no shared lock and
comes back [`ReadAccess::Versioned`]; under [`VersioningMode::TxnSnapshot`] the
[`Snapshot`](vauban_storage::Snapshot) is pinned by the first
[`TransactionManager::statement_snapshot`] call and
[`TransactionManager::check_write_conflict`] answers [`WriteDecision::Conflict`] on a
row changed since (`tests/snapshot_modes.rs`). The tables of what SQL Server does and of
the mode per level and option are in `snapshot_modes.rs`.

The levels are a **policy** over that manager, in `isolation.rs`:
[`TransactionManager::read_lock`] takes the mode a level and a [`LockIntent`] ask for and
answers [`ReadAccess`], [`TransactionManager::end_row_read`] gives back what a
`READ COMMITTED` read took, [`TransactionManager::write_lock`] takes the `X` of a write,
and [`TransactionManager::effective_level`] says which level a read is served at
(`tests/isolation.rs`).

The **schema** modes are at work in `schema_lock.rs`:
[`TransactionManager::schema_stability_lock`] takes the `Sch-S` of a statement that reads
the shape of a table and [`TransactionManager::schema_modify_lock`] the `Sch-M` of one
that changes it, both on [`LockResource::Table`] and both held until the transaction
commits or rolls back, whichever level it was opened at (`tests/schema_lock.rs`,
`nolock_still_takes_sch_s`, `commit_releases_the_schema_lock`). Which statement calls
which is the table in the documentation of that module; placing the calls belongs to the
executor.

# File map

| File | Content |
|---|---|
| `ids.rs` | [`IsolationLevel`], [`LockTimeout`], [`WriteDecision`] |
| `handle.rs` | [`TxnHandle`] |
| `manager.rs` | [`TransactionManager`]: life cycle, snapshots and horizon; savepoints, registrations and deferred actions; the [`LockManager`] behind `lock_row` and the release at commit |
| `actions.rs` | [`CommitAction`], [`RollbackAction`] and the log that holds them by savepoint |
| `lock.rs` | [`LockManager`], [`LockMode`], [`LockResource`], [`LockOutcome`], [`LockWait`] |
| `deadlock.rs` | wait-for graph, victim, 1222 and 1205 |
| `isolation.rs` | [`LockIntent`], [`ReadAccess`], and the four methods that decide which mode a read takes and when it is released |
| `snapshot_modes.rs` | [`VersioningOptions`], [`VersioningMode`], [`TransactionManager::begin_in`] and the mode a read is served at under the two database options |
| `table_lock.rs` | [`TableLockDecision`], [`TransactionManager::table_lock`], [`TransactionManager::end_table_lock`] |
| `schema_lock.rs` | [`TransactionManager::schema_stability_lock`] and [`TransactionManager::schema_modify_lock`], and the table of who takes which |
| `info.rs` | [`TxnInfo`], [`TxnState`], [`LockInfo`], [`LockStatus`], `Display` of [`LockMode`] and [`LockStatus`], [`LockResource::resource_kind`], [`TransactionManager::active_locks`] |

Visibility is served by two engines: MVCC snapshots for what a statement reads, and locks
for what a transaction holds against others.

## Contents

- [`actions`](#module-actions)
- [`handle`](#module-handle)
- [`ids`](#module-ids)
- [`info`](#module-info)
- [`isolation`](#module-isolation)
- [`lock`](#module-lock)
- [`lock::LockManager`](#methods-of-locklockmanager)
- [`lock::LockResource`](#methods-of-locklockresource)
- [`lock::LockWait`](#methods-of-locklockwait)
- [`manager`](#module-manager)
- [`manager::TransactionManager`](#methods-of-managertransactionmanager)
- [`schema_lock`](#module-schema_lock)
- [`snapshot_modes`](#module-snapshot_modes)
- [`table_lock`](#module-table_lock)

## Module `actions`

### `actions::CommitAction`

*Enum*

An action a transaction defers to its `COMMIT`, so that the object it names stays readable
until then.

Registered with
[`TransactionManager::register_on_commit`](crate::TransactionManager::register_on_commit)
in place of the `storage.drop_*` call, which the manager makes at commit time
(`tests/txn_actions.rs`, `drop_deferred_until_commit`). A transaction that rolls back does
not run them, so the object stays (`tests/txn_actions.rs`,
`a_rolled_back_deferred_drop_keeps_the_table`).

The three variants are the three droppable objects of [`Storage`].
[`CommitAction::DropDatabase`] serves the bootstrap and the unit tests: `DROP DATABASE`
inside a user transaction is refused by the executor with error 226, so the catalogue
registers no database action in that case.

**Variants:**
- `DropTable(vauban_storage::TableId)` - Call [`Storage::drop_table`] for this table.
- `DropIndex(vauban_storage::IndexId)` - Call [`Storage::drop_index`] for this index.
- `DropDatabase(vauban_storage::DbId)` - Call [`Storage::drop_database`] for this database.

**Traits:** Copy, Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &CommitAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> CommitAction`



### `actions::RollbackAction`

*Enum*

An action that compensates, at `ROLLBACK`, an object created immediately in `storage`.

Registered with
[`TransactionManager::register_on_rollback`](crate::TransactionManager::register_on_rollback)
right after the `storage.create_*` that it undoes. The manager runs it when the
transaction rolls back, wholly or down to a savepoint taken before the registration
(`tests/txn_actions.rs`, `create_compensated_on_rollback`,
`savepoint_undoes_later_creates`). A transaction that commits does not run them
(`tests/txn_actions.rs`, `a_committed_compensation_leaves_the_table`).

Same three variants as [`CommitAction`], for the same objects; the two enumerations are
kept apart so that a caller cannot register a deferred drop where a compensation was
meant.

**Variants:**
- `DropTable(vauban_storage::TableId)` - Call [`Storage::drop_table`] to undo a `create_table`.
- `DropIndex(vauban_storage::IndexId)` - Call [`Storage::drop_index`] to undo a `create_index`.
- `DropDatabase(vauban_storage::DbId)` - Call [`Storage::drop_database`] to undo a `create_database`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &RollbackAction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> RollbackAction`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`


## Module `handle`

### `handle::TxnHandle`

*Struct*

An open transaction, as seen by the caller.

Handed out by [`TransactionManager::begin`](crate::TransactionManager::begin), the only
way to mint a new one — the derived `Clone` copies an existing handle, it does not open a
transaction. `id` and `isolation` are public because the executor and `session` read
them.

The handle carries no state of its own: [`TransactionManager`](crate::TransactionManager)
holds the counter, the list of open transactions and the storage, and the handle names the
transaction it belongs to, and the savepoint stack lives in the manager too. The type
stays `#[non_exhaustive]` so that a later field, public or `pub(crate)`, does not break a
caller.

A handle outlives the transaction it names: after
[`TransactionManager::commit`](crate::TransactionManager::commit) the manager no longer
holds the transaction open, and a second `commit` of the same handle — or of a clone of it
— fails with an internal bug (`tests/txn_basic.rs`, `commit_twice_is_a_bug`).

**Fields:**
- `id: vauban_storage::TxnId` - Identifier of the transaction, assigned by
- `isolation: crate::IsolationLevel` - Isolation level asked for when the transaction started.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TxnHandle`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TxnHandle) -> bool`


## Module `ids`

### `ids::IsolationLevel`

*Enum*

The isolation level of a transaction, as named by `SET TRANSACTION ISOLATION LEVEL`.

The five variants are the five levels of the T-SQL statement. The behaviour attached to
each level — shared locks held or released, snapshot taken per statement or per
transaction — is decided by the read policy of `isolation.rs`.

## What the snapshot serves

`TransactionManager::begin` accepts the five variants and keeps the one it was given on
the handle. The snapshot served is that of [`IsolationLevel::ReadCommitted`]: a fresh one
per statement, for the five of them alike (`tests/txn_basic.rs`,
`the_five_levels_are_served_as_read_committed`). What tells them apart is the lock policy
— no shared lock for `ReadUncommitted`, shared locks held to the end for `RepeatableRead`
and `Serializable` (`tests/isolation.rs`) — and, once the database options are served, a
snapshot pinned at `begin` for `Snapshot`.

**Variants:**
- `ReadUncommitted` - `READ UNCOMMITTED`: no shared lock, dirty reads allowed.
- `ReadCommitted` - `READ COMMITTED`: the default level of a SQL Server session.
- `RepeatableRead` - `REPEATABLE READ`: shared locks held until the end of the transaction.
- `Serializable` - `SERIALIZABLE`: `REPEATABLE READ` plus the range locks that forbid phantom rows.
- `Snapshot` - `SNAPSHOT`: one snapshot taken when the transaction starts; needs the database option

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &IsolationLevel) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> IsolationLevel`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `ids::LockTimeout`

*Enum*

How long a writer waits for a row lock before giving up, the value of `SET LOCK_TIMEOUT`.

`Millis(0)` and [`LockTimeout::NoWait`] are kept apart because they come from two
different places: the session setting `SET LOCK_TIMEOUT` and the `NOWAIT` table hint.
What each of them reports is decided by the lock manager.

The default value is [`LockTimeout::Infinite`], the `SET LOCK_TIMEOUT -1` a session starts
with.

**Variants:**
- `Infinite` - Wait forever, the default of a session (`SET LOCK_TIMEOUT -1`).
- `Millis(u32)` - Wait at most this many milliseconds, then fail.
- `NoWait` - Do not wait, from the `NOWAIT` table hint.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> LockTimeout`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockTimeout) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockTimeout`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ids::WriteDecision`

*Enum*

What a writer must do with a row, once the manager has checked it for conflicts.

**Variants:**
- `Proceed` - The row may be written as it was read.
- `Reread(vauban_storage::RowId)` - The row changed since it was read: read this [`RowId`] again, then decide again.
- `Conflict` - The write cannot proceed under this isolation level.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &WriteDecision) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> WriteDecision`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`


## Module `info`

### `info::LockInfo`

*Struct*

One line of the lock table: a lock held, or a request waiting for one, as published by
[`TransactionManager::active_locks`].

**Fields:**
- `txn: vauban_storage::TxnId` - The transaction that holds the lock or asked for it.
- `resource: crate::LockResource` - What the lock is on; [`LockResource::resource_kind`] names its kind.
- `mode: crate::LockMode` - The mode held, or the mode asked for. For a conversion, the mode the transaction
- `status: LockStatus` - Held, waiting, or waiting to convert a mode already held.
- `waiting_ms: u64` - Milliseconds spent in the queue so far; `0` for a lock held.

**Traits:** Copy, Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &LockInfo) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockInfo`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `info::LockStatus`

*Enum*

The status of one [`LockInfo`].

**Variants:**
- `Grant` - The lock is held.
- `Wait` - The request waits in the queue of the resource.
- `Convert` - The request waits to convert a mode the transaction already holds on the resource

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - `GRANT`, `WAIT` or `CONVERT`, upper case.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockStatus) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockStatus`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `info::TxnInfo`

*Struct*

One open transaction, as published by [`TransactionManager::active_sessions`].

Separate from [`TxnHandle`](crate::TxnHandle): a handle lets its owner act on the
transaction, a `TxnInfo` describes it without giving that power. `#[non_exhaustive]` so
that a later field does not break a caller that builds none.

**Fields:**
- `id: vauban_storage::TxnId` - Identifier of the transaction.
- `isolation: crate::IsolationLevel` - Isolation level asked for when the transaction started.
- `state: TxnState` - Whether the transaction runs or sits in the queue of a lock.
- `began_at: std::time::SystemTime` - When [`TransactionManager::begin`] opened the transaction, on the wall clock.
- `locks_held: u32` - How many locks the transaction holds at the instant of the call: the lines of
- `deadlock_priority: i16` - Its `DEADLOCK_PRIORITY`, `-10..=10`; `0` when

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TxnInfo) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TxnInfo`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `info::TxnState`

*Enum*

What a transaction is doing at the instant [`TransactionManager::active_sessions`] looked.

A transaction that is committing does not appear here as a state of its own: `commit`
holds the list of open transactions while it runs, and a caller of `active_sessions`
sees the transaction either open or gone (`tests/txn_basic.rs`,
`a_refused_storage_commit_keeps_the_transaction_open`).

**Variants:**
- `Active` - Running, in no lock queue.
- `Waiting{ on: crate::LockResource }` - Parked in the queue of one resource, holder or not of a weaker mode on it

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TxnState) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TxnState`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`


## Module `isolation`

### `isolation::LockIntent`

*Struct*

What the plan asked for on one table, as the executor hands it to the manager.

The type lives in `txn` and not in `binder`: `vauban-txn` does not depend on
`vauban-binder`, and the executor translates the `LockHints` the binder attached to a
table reference into this structure. Nothing here parses a hint or names one in SQL.

[`LockIntent::default`] carries no hint: `level` is `None`, so the level of the
transaction decides, the seven flags are `false` and `timeout` is
[`LockTimeout::Infinite`]. The fields are public and the
structure is built by its literal, so a caller that sets one field writes
`LockIntent { updlock: true, ..LockIntent::default() }`.

**Fields:**
- `level: Option<crate::IsolationLevel>` - The level named by a `NOLOCK` / `READUNCOMMITTED`, `READCOMMITTED`,
- `holdlock: bool` - `HOLDLOCK`: read as the `SERIALIZABLE` hint when [`LockIntent::level`] is `None`.
- `updlock: bool` - `UPDLOCK`: take a `U` in place of the `S`, held to the end of the transaction.
- `xlock: bool` - `XLOCK`: take an `X` in place of the `S`, held to the end of the transaction.
- `readpast: bool` - `READPAST`: a row lock that cannot be had at once gives [`ReadAccess::Skip`].
- `nowait: bool` - `NOWAIT`: do not wait for a lock ([`LockTimeout::NoWait`]), which `deadlock.rs`
- `tablock: bool` - `TABLOCK`: carried here without effect.
- `tablockx: bool` - `TABLOCKX`: carried here without effect.
- `timeout: crate::LockTimeout` - How long a lock of this statement waits when `NOWAIT` is not asked for: the

**Traits:** Eq, Copy

**Trait Implementations:**

- **Default**
  - `fn default() -> LockIntent`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockIntent) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockIntent`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `isolation::ReadAccess`

*Enum*

What the caller may do with the row it asked to read.

**Variants:**
- `Locked` - The row is locked for this read: read the version the snapshot shows.
- `Dirty` - No lock was taken: read the latest version, committed or not. Reading it is the
- `Skip` - The row is locked by another transaction and `READPAST` asked to leave it out: the
- `Versioned` - No lock was taken and none was waited for: read the version the snapshot of the

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &ReadAccess) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ReadAccess`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `lock`

### `lock::LockManager`

*Struct*

The lock manager of one server: modes, resources, compatibility, fair queue, conversion
and wait.

Shared between threads behind an [`Arc`]; each method takes `&self`. See the module
documentation for the rules it applies.

**Methods:**

- `fn new() -> Self` - A manager holding nothing.
- `fn lock(self: &Self, txn: TxnId, resource: LockResource, mode: LockMode, timeout: LockTimeout, wait: &LockWait) -> SqlResult<()>` - Takes `mode` on `resource` for `txn`, waiting as `timeout` allows.
- `fn try_acquire(self: &Self, txn: TxnId, resource: LockResource, mode: LockMode, timeout: LockTimeout, wait: &LockWait) -> LockOutcome` - Takes `mode` on `resource` for `txn` and reports how it ended, without turning the
- `fn unlock(self: &Self, txn: TxnId, resource: LockResource) -> SqlResult<()>` - Gives back what `txn` holds on `resource` and hands it to the candidates it was
- `fn release_all(self: &Self, txn: TxnId)` - Gives back the locks of `txn` and wakes the candidates it was blocking.
- `fn held(self: &Self, txn: TxnId) -> Vec<(LockResource, LockMode)>` - What `txn` holds right now, resource by resource in a stable order.
- `fn waiters(self: &Self) -> Vec<(TxnId, LockResource, LockMode)>` - Who is waiting, for what, in what mode: resource by resource in a stable order,

**Trait Implementations:**

- **Default**
  - `fn default() -> LockManager`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `lock::LockMode`

*Enum*

A lock mode of SQL Server.

`SIX`, the range modes and the bulk-update mode of SQL Server are not modelled (module
documentation above).

**Variants:**
- `S` - Shared: read the resource.
- `X` - Exclusive: change the resource.
- `U` - Update: read with the intention of changing, so that two readers do not both
- `IS` - Intent shared: a shared lock is held, or will be, lower down.
- `IX` - Intent exclusive: an exclusive lock is held, or will be, lower down.
- `SchS` - Schema stability: the schema of the object must not change while it is read.
- `SchM` - Schema modification: the schema of the object is being changed.

**Methods:**

- `fn short_name(self: Self) -> &'static str` - The short name of the mode: `S`, `X`, `U`, `IS`, `IX`, `Sch-S`, `Sch-M`, with the
- `fn covers(self: Self, other: LockMode) -> bool` - `true` when holding `self` already gives what `other` asks for.
- `fn is_data(self: Self) -> bool` - `true` when this mode is one of `IS`, `S`, `U`, `IX`, `X`.
- `fn join(self: Self, other: LockMode) -> LockMode` - The weakest mode that covers both, inside one family.
- `fn compatible_with(self: Self, held: LockMode) -> bool` - `true` when a transaction may hold `self` while **another** transaction holds

**Traits:** Eq, Copy

**Trait Implementations:**

- **Ord**
  - `fn cmp(self: &Self, other: &LockMode) -> $crate::cmp::Ordering`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &LockMode) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockMode) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockMode`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `lock::LockOutcome`

*Enum*

How a [`LockManager::try_acquire`] ended.

**Variants:**
- `Granted` - The lock is held by the transaction that asked for it.
- `TimedOut` - The wait reached the end of its [`LockTimeout`] — what `deadlock.rs` turns into 1222.
- `Deadlock{ victim: vauban_storage::TxnId }` - The wait was refused because it would close a cycle — what `deadlock.rs` turns into
- `Cancelled` - The wait was interrupted by the cancellation token of the caller ([`LockWait`]).

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &LockOutcome) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockOutcome`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `lock::LockResource`

*Enum*

What a lock is taken on: one row, or one whole table.

The two are **unrelated** resources for this file: locking `Row(t, 1)` leaves
`Table(t)` free (`tests/lock.rs`, `row_and_table_are_distinct_resources`). The intent
lock a row lock implies on its table is not derived here.

**Variants:**
- `Row(vauban_storage::TableId, vauban_storage::RowId)` - One row of one table.
- `Table(vauban_storage::TableId)` - One whole table.

**Methods:**

- `fn resource_kind(self: Self) -> &'static str` - The kind of resource, as the `resource_type` of a lock names it: `ROW` for

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &LockResource) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &LockResource) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LockResource`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Ord**
  - `fn cmp(self: &Self, other: &LockResource) -> $crate::cmp::Ordering`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `lock::LockWait`

*Struct*

The cancellation token a caller hands to a wait, so that another thread may cut it
short.

[`LockWait::none`] is the token of a caller that does not cancel — what
[`crate::TransactionManager::lock_row`] passes, since its signature has no parameter
for one. A session clones the flag it already raises on ATTENTION into
[`LockWait::from_flag`]; the cancellation token of the execution context is what should
replace this type when it exists.

**Methods:**

- `fn none() -> Self` - A token nothing has cancelled yet.
- `fn from_flag(cancelled: Arc<AtomicBool>) -> Self` - A token over a flag the caller already owns, shared with it.
- `fn cancel(self: &Self)` - Asks the wait started with this token to give up at its next slice.
- `fn is_cancelled(self: &Self) -> bool` - `true` once [`LockWait::cancel`] was called on this token or a clone of it.

**Trait Implementations:**

- **Default**
  - `fn default() -> LockWait`
- **Clone**
  - `fn clone(self: &Self) -> LockWait`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `lock::LockManager`

### `lock::LockManager::held`

*Function*

What `txn` holds right now, resource by resource in a stable order.

A transaction holding two modes of two families on one resource appears twice, once
per mode. Read by the table hints and the `sys.dm_tran_*` views.

```rust
fn held(self: &Self, txn: TxnId) -> Vec<(LockResource, LockMode)>
```



### `lock::LockManager::lock`

*Function*

Takes `mode` on `resource` for `txn`, waiting as `timeout` allows.

Calls [`LockManager::try_acquire`] and turns an outcome other than
[`LockOutcome::Granted`] into the error of `deadlock::to_error` — the
numbers 1222 and 1205.

## Errors

The error of `deadlock::to_error` when the lock was not granted: the timeout ran
out, the wait was cancelled, or a cycle was found.

```rust
fn lock(self: &Self, txn: TxnId, resource: LockResource, mode: LockMode, timeout: LockTimeout, wait: &LockWait) -> SqlResult<()>
```



### `lock::LockManager::try_acquire`

*Function*

Takes `mode` on `resource` for `txn` and reports how it ended, without turning the
refusal into an error. The probe of `tests/lock.rs` and of `deadlock.rs`.

- a mode the transaction already covers here returns [`LockOutcome::Granted`] at
  once, queue untouched (`tests/lock.rs`, `reentrant_lock_is_free`);
- a stronger mode is a conversion, placed ahead of the plain candidates;
- otherwise the request joins the back of the FIFO queue of the resource and is
  granted when it reaches the front and the holders allow it.

[`LockTimeout::NoWait`] never parks the thread (`tests/lock.rs`,
`nowait_returns_at_once`); [`LockTimeout::Millis`] parks it until the deadline
(`tests/lock.rs`, `millis_times_out`); [`LockTimeout::Infinite`] parks it until the
lock is granted or `wait` is cancelled.

```rust
fn try_acquire(self: &Self, txn: TxnId, resource: LockResource, mode: LockMode, timeout: LockTimeout, wait: &LockWait) -> LockOutcome
```



### `lock::LockManager::unlock`

*Function*

Gives back what `txn` holds on `resource` and hands it to the candidates it was
blocking.

Both families go: a transaction that held `IX` and `Sch-S` on the same resource
holds neither afterwards. A queued request of `txn` on this resource — a conversion
another thread of the same transaction is waiting for — leaves the queue too.

## Errors

`InternalError::Bug` when `txn` holds nothing on `resource`: giving back a lock
that was never taken is a caller bug, as a second `commit` of one handle is for
`TransactionManager::commit` (`tests/lock.rs`, `unlock_without_a_lock_is_a_bug`).

```rust
fn unlock(self: &Self, txn: TxnId, resource: LockResource) -> SqlResult<()>
```


## Methods of `lock::LockResource`

### `lock::LockResource::resource_kind`

*Function*

The kind of resource, as the `resource_type` of a lock names it: `ROW` for
[`LockResource::Row`], `OBJECT` for [`LockResource::Table`]. The identifiers that
describe the resource stay on the variant; no line is formatted here.

```rust
fn resource_kind(self: Self) -> &'static str
```


## Methods of `lock::LockWait`

### `lock::LockWait::cancel`

*Function*

Asks the wait started with this token to give up at its next slice.

```rust
fn cancel(self: &Self)
```



### `lock::LockWait::from_flag`

*Function*

A token over a flag the caller already owns, shared with it.

```rust
fn from_flag(cancelled: Arc<AtomicBool>) -> Self
```



### `lock::LockWait::none`

*Function*

A token nothing has cancelled yet.

```rust
fn none() -> Self
```


## Module `manager`

### `manager::TransactionManager`

*Struct*

Assigns transaction identifiers, tracks open transactions, builds the [`Snapshot`] a
statement reads through and drives commit and rollback down to [`Storage`].

Two visibility engines meet here: the versioning engine carried by `storage`, and the
lock manager (shared locks held or released, 1222, 1205).

**Methods:**

- `fn new(storage: Arc<dyn Storage>) -> Self` - A manager over `storage`, with an empty open-transaction list, the next identifier from
- `fn bump_next_id_above_storage(self: &Self)` - Raises the next identifier above [`Storage::committed_txn_high_water`] when a second
- `fn locks(self: &Self) -> &LockManager` - The lock manager of this server, for the callers that name a mode or a resource
- `fn begin(self: &Self, isolation: IsolationLevel) -> TxnHandle` - Opens a transaction at `isolation` and returns its handle.
- `fn commit(self: &Self, txn: TxnHandle) -> SqlResult<()>` - Commits `txn`: runs the drops it deferred, makes its writes durable in `storage`, then
- `fn rollback(self: &Self, txn: TxnHandle) -> SqlResult<()>` - Rolls `txn` back: compensates the objects it created, undoes its writes in `storage`,
- `fn savepoint(self: &Self, txn: &TxnHandle) -> SqlResult<SavepointId>` - Marks a savepoint in `txn` and returns its identifier, the one `SAVE TRANSACTION`
- `fn rollback_to(self: &Self, txn: &TxnHandle, sp: SavepointId) -> SqlResult<()>` - Rolls `txn` back to the savepoint `sp`, which stays valid.
- `fn register_on_commit(self: &Self, txn: &TxnHandle, action: CommitAction) -> SqlResult<()>` - Registers an action for `txn` to run when it commits, in place of a `storage.drop_*`
- `fn register_on_rollback(self: &Self, txn: &TxnHandle, action: RollbackAction) -> SqlResult<()>` - Registers the action that compensates, at rollback, an object `txn` has just created in
- `fn statement_snapshot(self: &Self, txn: &TxnHandle) -> Snapshot` - The snapshot the next statement of `txn` reads through.
- `fn lock_row(self: &Self, txn: &TxnHandle, table: TableId, id: RowId, timeout: LockTimeout) -> SqlResult<()>` - Takes an exclusive lock on one row for `txn`, waiting as `timeout` allows.
- `fn check_write_conflict(self: &Self, txn: &TxnHandle, table: TableId, id: RowId) -> SqlResult<WriteDecision>` - Decides what `txn` may do with a row it wants to write, from the snapshot it last got
- `fn snapshot_horizon(self: &Self) -> TxnId` - The horizon to pass to [`Storage::vacuum`]: the smallest identifier still open, or the
- `fn active_sessions(self: &Self) -> Vec<TxnInfo>` - The transactions started and not yet closed, oldest first, for the `sys.dm_tran_*`
- `fn effective_level(self: &Self, txn: &TxnHandle, hints: &LockIntent) -> IsolationLevel` - The level this read is served at: the level of the hints when they name one, the
- `fn read_lock(self: &Self, txn: &TxnHandle, table: TableId, row: RowId, hints: &LockIntent, wait: &LockWait) -> SqlResult<ReadAccess>` - Takes the locks the level and the hints ask for before `txn` reads one row, and says
- `fn end_row_read(self: &Self, txn: &TxnHandle, table: TableId, row: RowId) -> SqlResult<()>` - Gives back the shared lock of a row read that was to end with the row.
- `fn write_lock(self: &Self, txn: &TxnHandle, table: TableId, row: RowId, hints: &LockIntent, wait: &LockWait) -> SqlResult<()>` - Takes the exclusive lock `txn` needs to change one row, held until it commits or
- `fn end_statement(self: &Self, txn: &TxnHandle, held_for_the_statement: &[TableId]) -> SqlResult<()>` - Gives back, at the end of one statement of `txn`, the table locks that were to end
- `fn table_lock(self: &Self, txn: &TxnHandle, table: TableId, hints: &LockIntent) -> SqlResult<TableLockDecision>` - Takes the table lock the hints ask for before one instruction walks the rows of
- `fn end_table_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>` - Gives back a table lock that was to end with the instruction.
- `fn maybe_escalate(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<Option<TableLockDecision>>` - When `txn` holds at least [`ESCALATION_THRESHOLD`] row locks on `table`, gives those
- `fn active_locks(self: &Self) -> Vec<LockInfo>` - The locks held and the requests waiting, resource by resource in the order of
- `fn schema_stability_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>` - Takes the `Sch-S` of a statement that reads the shape of `table`, held until `txn`
- `fn schema_modify_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>` - Takes the `Sch-M` of a statement that changes the shape of `table`, held until `txn`
- `fn wait_for_schema_stability(self: &Self, txn: &TxnHandle, table: TableId, timeout: LockTimeout, wait: &LockWait) -> SqlResult<bool>` - Waits, as the binding of a statement that names `table` does, until no other
- `fn hold_schema_stability(self: &Self, txn: &TxnHandle, table: TableId, timeout: LockTimeout, wait: &LockWait) -> SqlResult<SchemaHold>` - Takes the `Sch-S` of a statement that is about to run on `table`, waiting as
- `fn set_deadlock_priority(self: &Self, txn: &TxnHandle, priority: i16)` - Sets the `DEADLOCK_PRIORITY` of an open transaction, read when a cycle has to pick a
- `fn set_versioning_options(self: &Self, db: DbId, opts: VersioningOptions)` - Replaces the options of `db`, the call the executor makes after
- `fn versioning_options(self: &Self, db: DbId) -> VersioningOptions` - The options of `db`: what was last pushed, both off otherwise
- `fn begin_in(self: &Self, db: DbId, isolation: IsolationLevel) -> SqlResult<TxnHandle>` - Opens a transaction on `db` at `isolation` and returns its handle.
- `fn versioning_mode(self: &Self, txn: &TxnHandle) -> VersioningMode` - The mode the reads of `txn` are served at, at its own level: the table of the module


## Methods of `manager::TransactionManager`

### `manager::TransactionManager::active_locks`

*Function*

The locks held and the requests waiting, resource by resource in the order of
[`LockManager::held`](crate::LockManager::held): the holders of a resource, then its
queue in grant order.

Holders and waiters are read under one guard of the lock table, so one call cannot
show a resource with a holder its queue already replaced or the reverse
(`tests/info.rs`, `snapshot_of_locks_is_consistent`). The guard is held for the copy
and released before the call returns; a thread parked on the lock manager is not
kept waiting for longer than that copy.

```rust
fn active_locks(self: &Self) -> Vec<LockInfo>
```



### `manager::TransactionManager::active_sessions`

*Function*

The transactions started and not yet closed, oldest first, for the `sys.dm_tran_*`
views.

[`TransactionManager::begin`] appends to the list;
[`TransactionManager::commit`] and [`TransactionManager::rollback`] remove their entry
once `storage` has accepted the outcome (`tests/txn_basic.rs`,
`commit_and_rollback_close_the_transaction`). `locks_held` and `state` are read off
one [`TransactionManager::active_locks`] taken while the list is held, so the two
fields of one call describe the lock table at one instant (`tests/info.rs`,
`a_waiting_txn_is_visible`); `deadlock_priority` is the value
[`TransactionManager::set_deadlock_priority`] kept, `0` without a call.

```rust
fn active_sessions(self: &Self) -> Vec<TxnInfo>
```



### `manager::TransactionManager::begin`

*Function*

Opens a transaction at `isolation` and returns its handle.

Identifiers are handed out from `TxnId(1)`, one more at each call, so that a
transaction started later carries the larger identifier — what the snapshot rule of
`storage` compares (`vauban_storage::Snapshot`). The first `u64::MAX` calls on one
manager hand out `TxnId(1)` up to `TxnId(u64::MAX)`; from the call after those, the
counter is saturated and `begin` hands out `TxnId(u64::MAX)` again instead of wrapping
round to an identifier already used (unit test `saturated_counter_repeats_its_bound`).

The transaction is added to the list returned by
[`TransactionManager::active_sessions`]. `storage` is not called: it discovers the
transaction at its first write (crate documentation of `vauban_storage`).

## Isolation

`isolation` is kept on the handle and the five variants are accepted. The
transaction is opened on the database `DbId(1)` (`DEFAULT_DB`), the identifier a
fresh `MemoryStorage` hands to its first database (`tests/snapshot_modes.rs`,
`begin_opens_on_the_first_database`), and the options of that database decide
the [`VersioningMode`] of its reads (`snapshot_modes.rs`). With both options off, the
snapshot served is that of [`IsolationLevel::ReadCommitted`]:
[`TransactionManager::statement_snapshot`] rebuilds one at each call, for the five of
them alike (`tests/txn_basic.rs`, `the_five_levels_are_served_as_read_committed`),
and what tells the levels apart is the lock policy of `isolation.rs`. Unlike
[`TransactionManager::begin_in`], this method does not refuse
[`IsolationLevel::Snapshot`] where the option is off: the level is kept on the handle
and served at [`VersioningMode::Locking`].

```rust
fn begin(self: &Self, isolation: IsolationLevel) -> TxnHandle
```



### `manager::TransactionManager::begin_in`

*Function*

Opens a transaction on `db` at `isolation` and returns its handle.

[`TransactionManager::begin`] with the database made explicit: the identifier, the
entry in [`TransactionManager::active_sessions`] and the absence of a `storage` call
are the ones documented there. The database is kept by the manager, not on the
handle, and is what [`TransactionManager::versioning_mode`] reads the options of.

Under `TxnSnapshot`, no snapshot is taken here: the first
[`TransactionManager::statement_snapshot`] call pins it, which is when SQL Server
pins its own (module documentation; `tests/snapshot_modes.rs`,
`the_snapshot_is_pinned_by_the_first_statement_not_by_begin`).

## Errors

`InternalError::Bug` (`snapshot_not_allowed`) when `isolation` is [`IsolationLevel::Snapshot`] and the
`allow_snapshot_isolation` option of `db` is off (`tests/snapshot_modes.rs`,
`snapshot_requires_the_option`); nothing is opened then. The session answers 3952 in
its place. Nothing else.

```rust
fn begin_in(self: &Self, db: DbId, isolation: IsolationLevel) -> SqlResult<TxnHandle>
```



### `manager::TransactionManager::check_write_conflict`

*Function*

Decides what `txn` may do with a row it wants to write, from the snapshot it last got
and the latest version of the row.

Called after [`TransactionManager::write_lock`] took the `X`, so the writer of the
latest version has committed or is `txn` itself. The snapshot compared against is
the one pinned under [`VersioningMode::TxnSnapshot`], or the one the last
[`TransactionManager::statement_snapshot`] call handed out under the two other
modes; `writer` is the transaction [`Storage::latest_version`] names, and settled
means [`Snapshot::is_settled`] on that snapshot.

| shape | `TxnSnapshot` | `StatementSnapshot`, `Locking` |
|---|---|---|
| no snapshot handed out to `txn` yet | `Proceed` | `Proceed` |
| the row is unknown to `storage` | `Proceed` | `Proceed` |
| `writer` is `txn` | `Proceed` | `Proceed` |
| `writer` is settled: the snapshot showed this version | `Proceed` | `Proceed` |
| `writer` is not settled: the row changed after the snapshot | `Conflict` | `Reread(id)` |

The first row is what SQL Server does for a `SNAPSHOT` transaction that has read
nothing before another transaction changed the row (`snapshot_modes.rs`, the table
of what SQL Server does), and it is also why a transaction that never asked for a
snapshot is left to the barrier of `storage`: a write on a version another
transaction has already superseded is refused by [`Storage::update`] /
[`Storage::delete`] as a caller bug (`tests/txn_basic.rs`,
`check_write_conflict_lets_the_writer_proceed`). The last row is the `SNAPSHOT`
conflict, which the executor reports as 3960 (`tests/snapshot_modes.rs`,
`update_conflict_is_reported`, `no_conflict_when_rows_differ`,
`a_delete_after_the_snapshot_is_a_conflict`), and the re-read of `READ COMMITTED`,
where the caller reads the row again through a fresh snapshot and decides again
(`tests/snapshot_modes.rs`, `a_row_changed_since_the_statement_is_reread`).

## Errors

`InternalError::Bug` when `txn` is not open here; the error of
[`Storage::latest_version`] otherwise, which is reached only once a snapshot has been
handed out (`tests/txn_shape.rs`,
`lock_row_and_check_write_conflict_answer_without_contention`, on a table `storage`
does not know).

```rust
fn check_write_conflict(self: &Self, txn: &TxnHandle, table: TableId, id: RowId) -> SqlResult<WriteDecision>
```



### `manager::TransactionManager::commit`

*Function*

Commits `txn`: runs the drops it deferred, makes its writes durable in `storage`, then
closes it.

The [`CommitAction`]s registered with
[`TransactionManager::register_on_commit`] run first, in registration order
(`tests/txn_actions.rs`, `drop_deferred_until_commit`,
`commit_actions_run_in_registration_order`), and the [`RollbackAction`]s are dropped
unrun (`tests/txn_actions.rs`, `a_committed_compensation_leaves_the_table`).

[`Storage::commit`] is called next and the transaction leaves
[`TransactionManager::active_sessions`] afterwards; neither step holds the state lock
(module documentation above). A transaction that wrote nothing commits fine: `storage` accepts
it (unit test `horizon_and_xmin_fall_back_on_the_next_id`). A snapshot another
transaction took while `txn` was open keeps hiding the writes of `txn` after the
commit; the snapshot it takes next shows them (`tests/txn_basic.rs`,
`other_in_progress_is_invisible`).

## Errors

`InternalError::Bug` when `txn` is not open here — a second `commit` of the same
handle, or a handle from another manager (`tests/txn_basic.rs`,
`commit_twice_is_a_bug`) — or when a deferred drop names an object `storage` no longer
knows (`tests/txn_actions.rs`, `a_deferred_drop_of_a_gone_table_is_a_bug`). The error
of [`Storage::commit`] otherwise. In each of these cases the transaction stays open
(`tests/txn_basic.rs`, `a_refused_storage_commit_keeps_the_transaction_open`), and the
deferred drops already run are not undone.

```rust
fn commit(self: &Self, txn: TxnHandle) -> SqlResult<()>
```



### `manager::TransactionManager::effective_level`

*Function*

The level this read is served at: the level of the hints when they name one, the
level of the transaction otherwise.

`HOLDLOCK` is the `SERIALIZABLE` hint under another name and is read as that level
when `hints.level` is `None`. Two hints that name two levels are refused with 1047
before the executor is reached (module documentation), so the order between the two
fields decides nothing a client can reach.

The database options are read after this method, in
[`TransactionManager::read_lock`]: `READ_COMMITTED_SNAPSHOT` turns a `ReadCommitted`
answered here into a versioned read, and `ALLOW_SNAPSHOT_ISOLATION` does the same
for `Snapshot`. Keeping this method to that one job is why it reads no option.

```rust
fn effective_level(self: &Self, txn: &TxnHandle, hints: &LockIntent) -> IsolationLevel
```



### `manager::TransactionManager::end_row_read`

*Function*

Gives back the shared lock of a row read that was to end with the row.

Does nothing when the row read took no lock, when its lock is held to the end of the
transaction, or when the transaction has since converted the row to a stronger mode
— an `UPDATE` that read the row and then wrote it keeps its `X`
(`tests/isolation.rs`, `a_row_converted_to_x_keeps_its_lock`). The intent lock on the
table stays held in each of these cases (`tests/isolation.rs`,
`end_row_read_keeps_the_intent_lock`).

## Errors

The error of [`crate::lock::LockManager::unlock`], which reports a caller bug when
the transaction holds nothing on the row. This method reads the mode held before it
calls `unlock`, so that error is reached by a caller that gave the lock back itself
between the two calls.

```rust
fn end_row_read(self: &Self, txn: &TxnHandle, table: TableId, row: RowId) -> SqlResult<()>
```



### `manager::TransactionManager::end_statement`

*Function*

Gives back, at the end of one statement of `txn`, the table locks that were to end
with it, and keeps the others.

Two kinds go, table by table, when they are what `txn` holds on the table:
- the `IS` of a read at a level whose row locks end with the row (`ReadUncommitted`,
  `ReadCommitted`, `Snapshot`, [`releases_at_end_of_row`]), when no row lock of the
  table is held any more: a writer of a row still holds its `IX`, a read under a
  `REPEATABLEREAD` hint still holds the `S` of its rows, and both keep the table;
- the `Sch-S` [`TransactionManager::hold_schema_stability`] took for the statement,
  one of `held_for_the_statement`.

A table where the transaction also holds an `IX`, an `S`, an `X` or a `Sch-M` keeps
its two modes to the end of the transaction: the lock manager gives back the two
families of a resource together, and what stays stands in the way of a `Sch-M` of
another transaction as the `Sch-S` did (`tests/isolation.rs`,
`the_is_of_a_read_committed_read_goes_with_the_statement`,
`the_is_of_a_repeatable_read_stays_to_the_end`,
`a_written_table_keeps_its_locks_at_the_end_of_the_statement`).

A read under a `REPEATABLEREAD` or `HOLDLOCK` hint in a `ReadCommitted` transaction
that found no row leaves no row lock behind, so its `IS` goes too: the stronger hint
is told apart by the row locks it keeps.

## Errors

The error of [`crate::lock::LockManager::unlock`], a caller bug.

```rust
fn end_statement(self: &Self, txn: &TxnHandle, held_for_the_statement: &[TableId]) -> SqlResult<()>
```



### `manager::TransactionManager::end_table_lock`

*Function*

Gives back a table lock that was to end with the instruction.

Does nothing when this table was not marked for release at the end of the statement,
or when the level holds table locks to the end of the transaction. The mark lives in
a process-wide list, so any thread of the transaction may call this method
(`tests/table_lock.rs`, `end_table_lock_from_another_thread_releases_the_lock`).

## Errors

The error of [`crate::lock::LockManager::unlock`] when the transaction holds nothing
on the table.

```rust
fn end_table_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>
```



### `manager::TransactionManager::hold_schema_stability`

*Function*

Takes the `Sch-S` of a statement that is about to run on `table`, waiting as
[`TransactionManager::wait_for_schema_stability`] does, and keeps it: the caller
gives it back when the statement ends, through [`TransactionManager::end_statement`].

Nothing is taken when `txn` already holds a mode on the table, which stands in the
way of a `Sch-M` of another transaction as the `Sch-S` would (`tests/schema_lock.rs`,
`a_held_sch_s_is_not_taken_over_a_mode_already_held`); [`SchemaHold::taken`] says
whether this call took it, [`SchemaHold::waited`] whether it waited for another
transaction. A `DROP TABLE` or an `ALTER TABLE` another transaction asks for while
the `Sch-S` is held waits for its end (`tests/schema_lock.rs`,
`a_held_sch_s_makes_a_ddl_wait_for_the_end_of_the_statement`).

## Errors

Those of [`TransactionManager::wait_for_schema_stability`]: 1222 state 56 when
`timeout` runs out, 1205 for a deadlock victim, the internal error of a cancelled
wait.

```rust
fn hold_schema_stability(self: &Self, txn: &TxnHandle, table: TableId, timeout: LockTimeout, wait: &LockWait) -> SqlResult<SchemaHold>
```



### `manager::TransactionManager::lock_row`

*Function*

Takes an exclusive lock on one row for `txn`, waiting as `timeout` allows.

The short path over [`LockManager::lock`]: `LockResource::Row(table, id)`,
[`LockMode::X`], and a fresh [`LockWait`] token this method keeps to itself — its
signature has no parameter for one, so a caller that wants its wait interruptible
goes through [`TransactionManager::locks`] with a token of its own
(`tests/lock.rs`, `a_cancelled_wait_returns_cancelled`).

Re-entrant: a transaction that already holds the row does not wait for itself
(`tests/lock.rs`, `reentrant_lock_is_free`). The lock is given back by
[`TransactionManager::commit`] and [`TransactionManager::rollback`]
(`tests/lock.rs`, `commit_releases_locks`, `rollback_releases_locks`), not at the end
of the statement: releasing a shared lock earlier is the `READ COMMITTED` rule of
`isolation.rs`.

## Errors

The error of [`LockManager::lock`] when the lock was refused: the timeout ran out,
a cycle was found, or the wait was cut short (`deadlock::to_error`).

```rust
fn lock_row(self: &Self, txn: &TxnHandle, table: TableId, id: RowId, timeout: LockTimeout) -> SqlResult<()>
```



### `manager::TransactionManager::locks`

*Function*

The lock manager of this server, for the callers that name a mode or a resource
themselves: the table hints, the schema locks, the `sys.dm_tran_*` views and the
tests.

[`TransactionManager::lock_row`] is the short path for one case: an `X` on one row.

```rust
fn locks(self: &Self) -> &LockManager
```



### `manager::TransactionManager::maybe_escalate`

*Function*

When `txn` holds at least [`ESCALATION_THRESHOLD`] row locks on `table`, gives those
locks back and takes one table lock instead.

An `X` on one row escalates to [`TableLockDecision::TableExclusive`]; when each row
lock is an `S`, the table lock is [`TableLockDecision::TableShared`]. Does nothing
when a data mode is already held on the table resource, or when the count sits below
the threshold (`tests/table_lock.rs`, `escalation_converts_at_the_threshold`,
`escalation_does_not_convert_one_row_below`).

## Errors

Those of [`TransactionManager::table_lock`] when the table lock cannot be taken.

```rust
fn maybe_escalate(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<Option<TableLockDecision>>
```



### `manager::TransactionManager::read_lock`

*Function*

Takes the locks the level and the hints ask for before `txn` reads one row, and says
what the caller may do with it.

[`ReadAccess::Dirty`] when the effective level is `ReadUncommitted` and no `UPDLOCK`
or `XLOCK` hint asked for a mode: no row lock, no intent lock, no wait
(`tests/isolation.rs`, `read_uncommitted_does_not_block`,
`nolock_hint_overrides_the_level`). [`ReadAccess::Versioned`] when the read would
take an `S` and the database options serve the effective level from the row
versions — `ReadCommitted` under `READ_COMMITTED_SNAPSHOT`, `Snapshot` under
`ALLOW_SNAPSHOT_ISOLATION` — with the same three absences (`tests/snapshot_modes.rs`,
`rcsi_on_does_not`, `a_read_committed_hint_is_versioned_under_rcsi`).
[`ReadAccess::Skip`] when `READPAST` was asked for and the row lock was refused at
once (`tests/isolation.rs`, `readpast_skips_instead_of_waiting`).
[`ReadAccess::Locked`] otherwise, with the intent lock on the table and the row lock
of the table in the module documentation held.

The `S` taken for a `ReadCommitted` read is given back by
[`TransactionManager::end_row_read`]; the one taken for a `RepeatableRead` or a
`Serializable` read, and a `U` or an `X` a hint asked for, are given back when the
transaction ends (`tests/isolation.rs`, `read_committed_blocks_on_x_then_releases`,
`repeatable_read_holds_the_share_lock`, `updlock_is_held_to_the_end`,
`commit_releases_every_level`).

When the same row is read twice by the same transaction, the read whose lock is held
to the end of the transaction decides: it takes out the entry a releasing read of
that row left, so [`TransactionManager::end_row_read`] gives nothing back. That holds
in both orders (`tests/isolation.rs`,
`a_held_read_overrules_an_earlier_released_read_of_the_same_row`,
`a_plain_repeatable_read_overrules_an_earlier_read_committed_hint`), which is the two
double-read rows of the module documentation. Two releasing reads of one row share
one entry, a shape `SHARED_UNTIL_END_OF_ROW` documents.

## Errors

The error of a refused lock — 1222 or 1205, from `deadlock::to_error`
(`tests/isolation.rs`, `nowait_yields_1222`). `READPAST` turns the refusal of the
**row** lock into [`ReadAccess::Skip`] instead; the intent lock on the table waits as
the timeout allows, since `READPAST` leaves out rows, not tables.

```rust
fn read_lock(self: &Self, txn: &TxnHandle, table: TableId, row: RowId, hints: &LockIntent, wait: &LockWait) -> SqlResult<ReadAccess>
```



### `manager::TransactionManager::register_on_commit`

*Function*

Registers an action for `txn` to run when it commits, in place of a `storage.drop_*`
call the caller does not make now.

This is how `DROP` becomes transactional at the SQL level while
[`Storage::drop_table`] and its siblings take effect at once: the object keeps
answering reads until the commit (`tests/txn_actions.rs`,
`drop_deferred_until_commit`), and a `ROLLBACK` leaves it alone.

## Errors

`InternalError::Bug` when `txn` is not open here.

```rust
fn register_on_commit(self: &Self, txn: &TxnHandle, action: CommitAction) -> SqlResult<()>
```



### `manager::TransactionManager::register_on_rollback`

*Function*

Registers the action that compensates, at rollback, an object `txn` has just created in
`storage`.

This is how `CREATE` becomes transactional at the SQL level: the object exists at
once, and a `ROLLBACK` — whole or down to a savepoint taken before this call — drops
it again (`tests/txn_actions.rs`, `create_compensated_on_rollback`). A `COMMIT` leaves
it alone.

## Errors

`InternalError::Bug` when `txn` is not open here.

```rust
fn register_on_rollback(self: &Self, txn: &TxnHandle, action: RollbackAction) -> SqlResult<()>
```



### `manager::TransactionManager::rollback`

*Function*

Rolls `txn` back: compensates the objects it created, undoes its writes in `storage`,
then closes it.

The [`RollbackAction`]s registered with
[`TransactionManager::register_on_rollback`] run first, in **reverse** registration
order (`tests/txn_actions.rs`, `create_compensated_on_rollback`,
`rollback_actions_run_in_reverse_order`), and the [`CommitAction`]s are dropped unrun
(`tests/txn_actions.rs`, `a_rolled_back_deferred_drop_keeps_the_table`). Then
[`Storage::rollback`], and the transaction leaves the list of open ones, both under the
state lock (module documentation above): after the call, a row `txn`
inserted is hidden from a later snapshot and a row it deleted is back
(`tests/txn_basic.rs`, `rollback_hides_the_row`).

## Errors

`InternalError::Bug` when `txn` is not open here or when a compensation names an
object `storage` no longer knows; the error of [`Storage::rollback`] otherwise. In
each of these cases the transaction stays open.

A compensation that fails in the middle of the reverse run stops it there: the ones
already run stay run, the ones registered before it have not run, and the log keeps
them all. A second `rollback` therefore replays the compensations already run and
fails again on them; what closes such a transaction is a `commit`, which runs no
compensation and leaves behind the objects the transaction created
(`tests/txn_actions.rs`, `a_failed_compensation_leaves_the_transaction_to_a_commit`:
three compensations, the second one refused, the first table still there after the
commit). Resuming the run where it stopped would need the log to keep what it has
run, which it does not do.

```rust
fn rollback(self: &Self, txn: TxnHandle) -> SqlResult<()>
```



### `manager::TransactionManager::rollback_to`

*Function*

Rolls `txn` back to the savepoint `sp`, which stays valid.

Two halves, in this order: the compensations registered after `sp` run, last
registered first, then [`Storage::rollback_to`] undoes the writes made after `sp`.
The registrations made after `sp` — compensations and deferred drops alike — are then
forgotten, so a later `commit` or `rollback` of `txn` does not run them
(`tests/txn_actions.rs`, `nested_savepoints_are_ordered`). What was registered
**before** `sp` is untouched and still runs when `txn` ends
(`tests/txn_actions.rs`, `savepoint_undoes_later_creates`).

`sp` itself stays usable, so a caller can return to it several times, as
[`Storage::rollback_to`] allows; the savepoints taken after it become unknown here.

## Errors

`InternalError::Bug` when `txn` is not open here, when `sp` is not a savepoint this
manager holds for `txn` — another transaction's, a made-up one, or one invalidated by
an earlier call (`tests/txn_actions.rs`, `rollback_to_an_unknown_savepoint_is_a_bug`) —
or when a compensation names an object `storage` no longer knows; the error of
[`Storage::rollback_to`] otherwise.

That last error arrives **after** the log has been cut: the compensations of the
entries after `sp` have run and those entries are already forgotten, so the objects
created after `sp` are gone while `storage` refused to undo the writes, and calling
`rollback_to(sp)` again returns the same error and compensates nothing more
(`tests/txn_actions.rs`, `a_refused_storage_rollback_to_leaves_the_log_truncated`).
A compensation that fails stops the run, in which case nothing is forgotten, with the
consequences described on [`TransactionManager::rollback`].

```rust
fn rollback_to(self: &Self, txn: &TxnHandle, sp: SavepointId) -> SqlResult<()>
```



### `manager::TransactionManager::savepoint`

*Function*

Marks a savepoint in `txn` and returns its identifier, the one `SAVE TRANSACTION`
names.

Calls [`Storage::savepoint`], which marks the writes made so far, and keeps the
identifier it returns in the action log of `txn` at its current end. From there,
[`TransactionManager::rollback_to`] of this savepoint undoes the writes **and**
compensates the objects created after this call (`tests/txn_actions.rs`,
`savepoint_undoes_later_creates`).

## Errors

`InternalError::Bug` when `txn` is not open here; the error of [`Storage::savepoint`]
otherwise, in which case no mark is kept.

```rust
fn savepoint(self: &Self, txn: &TxnHandle) -> SqlResult<SavepointId>
```



### `manager::TransactionManager::schema_modify_lock`

*Function*

Takes the `Sch-M` of a statement that changes the shape of `table`, held until `txn`
commits or rolls back.

Waits for the other transactions that hold anything on that table — a reader under
`Sch-S`, a writer under `IX`, a `TABLOCK` under `S` — because `Sch-M` is compatible
with no mode of the seven (`tests/lock.rs`,
`compatibility_matrix_matches_the_table`; `tests/schema_lock.rs`,
`drop_waits_for_readers`, `reader_waits_for_ddl`).

A transaction that already holds the `Sch-S` of a read it has just made converts to
`Sch-M` without waiting for itself — the shape of an `ALTER TABLE` on a table the
same transaction has read (`tests/schema_lock.rs`, `sch_s_to_sch_m_converts`).

A `DROP TABLE` calls this **before** [`TransactionManager::register_on_commit`]; the
module documentation says what that order buys.

## Errors

Those of [`TransactionManager::schema_stability_lock`].

```rust
fn schema_modify_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>
```



### `manager::TransactionManager::schema_stability_lock`

*Function*

Takes the `Sch-S` of a statement that reads the shape of `table`, held until `txn`
commits or rolls back.

Waits for a `Sch-M` another transaction holds on that table, and not for a data mode:
a writer of a row of `table` holds an `IX`, which `Sch-S` is compatible with
(`tests/schema_lock.rs`, `sch_s_does_not_block_a_writer`), and two readers hold their
`Sch-S` together (`tests/schema_lock.rs`, `sch_s_readers_do_not_block_each_other`,
three threads). The isolation level of `txn` is not read: a `NOLOCK` read takes this
lock as a `SERIALIZABLE` one does (`tests/schema_lock.rs`,
`nolock_still_takes_sch_s`), and the module documentation says why.

Calling it twice on one table costs nothing: the second call is re-entrant in the
lock manager (`tests/lock.rs`, `reentrant_lock_is_free`).

## Errors

The error of [`crate::lock::LockManager::lock`] when the wait ends without the lock:
1222 for a timeout on an object, 1205 for a transaction chosen as a deadlock victim
(`deadlock.rs`). With `session_timeout` at [`LockTimeout::Infinite`] the timeout is
out of reach from here (`tests/schema_lock.rs`,
`a_schema_wait_that_times_out_reports_1222_on_the_object`, which asks the lock
manager itself for the bounded wait the session will pass).

```rust
fn schema_stability_lock(self: &Self, txn: &TxnHandle, table: TableId) -> SqlResult<()>
```



### `manager::TransactionManager::set_deadlock_priority`

*Function*

Sets the `DEADLOCK_PRIORITY` of an open transaction, read when a cycle has to pick a
victim.

`priority` is clamped to `-10..=10`, the range of `SET DEADLOCK_PRIORITY`. The
keywords of that statement are translated by the session: `-5` for `LOW`, `0` for
`NORMAL` and `5` for `HIGH`. A transaction that has not called this sits at `0`
(`tests/deadlock.rs`, `priority_decides_the_victim`).

```rust
fn set_deadlock_priority(self: &Self, txn: &TxnHandle, priority: i16)
```



### `manager::TransactionManager::set_versioning_options`

*Function*

Replaces the options of `db`, the call the executor makes after
`ALTER DATABASE ... SET READ_COMMITTED_SNAPSHOT` or `... SET ALLOW_SNAPSHOT_ISOLATION`.

The transactions already open on `db` are served at the new options from their next
decision on; a snapshot already pinned stays pinned (`tests/snapshot_modes.rs`,
`a_flip_does_not_unpin_the_snapshot`). Whether the `ALTER` may run while they are
open is decided by its executor, see the module documentation.

```rust
fn set_versioning_options(self: &Self, db: DbId, opts: VersioningOptions)
```



### `manager::TransactionManager::snapshot_horizon`

*Function*

The horizon to pass to [`Storage::vacuum`]: the smallest identifier still open, or the
identifier the next [`TransactionManager::begin`] would hand out when the manager
holds nothing open (`tests/txn_basic.rs`,
`snapshot_horizon_follows_the_oldest_open_transaction`).

## What this value does not cover

`Storage::vacuum` asks for a horizon at or below the `xmin` of the snapshots still in
use. The manager keeps no list of handed-out snapshots, so this value is read off the
open transactions instead, and it can sit above the `xmin` of a snapshot a caller is
still reading through — the transaction that took that snapshot need not have closed.
Two shapes are asserted:

- the horizon equals the `xmin` of the snapshot of a transaction still open, when
  nothing older than the reader closed in between (`tests/txn_basic.rs`,
  `horizon_matches_the_xmin_of_a_live_snapshot`);
- it passes that `xmin` when the **oldest** transaction open at the time of the
  snapshot closes after it was taken: the snapshot keeps listing that transaction in
  `active`, the horizon stops counting it, and a `vacuum` at that horizon takes away
  a version the snapshot was showing (`tests/txn_basic.rs`,
  `snapshot_horizon_can_pass_the_xmin_of_a_snapshot_in_use`). Closing a transaction
  older than the reader but not the oldest one leaves the horizon at that `xmin`
  (unit test `horizon_holds_when_a_middle_transaction_closes`).

A snapshot a caller keeps after its own transaction closed falls outside it too.
Calling `Storage::vacuum` with this value therefore waits for a snapshot registry;
the method is here so that its callers can name it.

```rust
fn snapshot_horizon(self: &Self) -> TxnId
```



### `manager::TransactionManager::statement_snapshot`

*Function*

The snapshot the next statement of `txn` reads through.

Built from the state at the moment of the call:

- `own` is `txn.id`, so the transaction sees its own writes before it commits
  (`vauban_storage::Snapshot::is_settled`, `tests/txn_basic.rs`,
  `own_writes_are_visible`);
- `xmax` is the identifier the next [`TransactionManager::begin`] would hand out, so a
  transaction that starts after the call is hidden;
- `active` lists the open transactions other than `txn`, in increasing order, so their
  uncommitted writes are hidden (`tests/txn_basic.rs`,
  `other_in_progress_is_invisible`);
- `xmin` is the smallest open identifier, `txn` included, or `xmax` when the manager
  holds nothing open. Transactions below `xmin` are finished, the invariant
  `vauban_storage::Snapshot` documents and what
  [`TransactionManager::snapshot_horizon`] feeds to `Storage::vacuum`.

## One per statement, or one per transaction

Under [`VersioningMode::Locking`] and [`VersioningMode::StatementSnapshot`] the
snapshot is rebuilt at each call, which is the `READ COMMITTED` behaviour: a
transaction committed between two calls is hidden from the first snapshot and shown
by the second (`tests/txn_basic.rs`, `other_in_progress_is_invisible`;
`tests/snapshot_modes.rs`, `statement_snapshot_is_frozen_for_the_statement`). The
caller reads its whole statement through the one value it got, and asks for the next
at the start of the next statement. `REPEATABLE READ` and `SERIALIZABLE` hold their
shared locks instead (`isolation.rs`).

Under [`VersioningMode::TxnSnapshot`] the first call builds the snapshot and pins it,
and the later calls hand out the same value, `xmax` and `active` included, whatever
committed in between (`tests/snapshot_modes.rs`,
`snapshot_txn_is_frozen_until_commit`). The pin is placed by this call and not by
[`TransactionManager::begin_in`]: a transaction that has read nothing yet sees what
committed since it opened (`tests/snapshot_modes.rs`,
`the_snapshot_is_pinned_by_the_first_statement_not_by_begin`). The mode is read at
each call, so a transaction opened at `SNAPSHOT` on a database whose option was off
gets a fresh snapshot per call (`tests/txn_basic.rs`,
`the_five_levels_are_served_as_read_committed`); a snapshot once pinned stays pinned
(`tests/snapshot_modes.rs`, `a_flip_does_not_unpin_the_snapshot`).

A handle the manager no longer holds open gets a snapshot built from the state, as
under `Locking` (unit test `horizon_and_xmin_fall_back_on_the_next_id`).

```rust
fn statement_snapshot(self: &Self, txn: &TxnHandle) -> Snapshot
```



### `manager::TransactionManager::table_lock`

*Function*

Takes the table lock the hints ask for before one instruction walks the rows of
`table`, and says whether row locks are still needed.

`TABLOCK` takes an `S` on the table and answers [`TableLockDecision::TableShared`].
`TABLOCKX` takes an `X` and answers [`TableLockDecision::TableExclusive`]. When a
table lock is taken, row locks of the same table can be omitted for this instruction.
`ROWLOCK`, the default, and `PAGLOCK` answer [`TableLockDecision::RowLevel`].

Under `ReadCommitted` and `ReadUncommitted`, the table lock is given back by
[`TransactionManager::end_table_lock`]; under the other levels it stays until commit
or rollback (`tests/table_lock.rs`, `tablock_is_released_after_the_statement_under_read_committed`).

## Errors

The error of [`crate::lock::LockManager::lock`] when the wait ends without the lock.

```rust
fn table_lock(self: &Self, txn: &TxnHandle, table: TableId, hints: &LockIntent) -> SqlResult<TableLockDecision>
```



### `manager::TransactionManager::versioning_mode`

*Function*

The mode the reads of `txn` are served at, at its own level: the table of the module
documentation, on the options its database has now.

`Locking` for a handle the manager no longer holds open.

```rust
fn versioning_mode(self: &Self, txn: &TxnHandle) -> VersioningMode
```



### `manager::TransactionManager::versioning_options`

*Function*

The options of `db`: what was last pushed, both off otherwise
(`tests/snapshot_modes.rs`, `options_default_to_off`).

```rust
fn versioning_options(self: &Self, db: DbId) -> VersioningOptions
```



### `manager::TransactionManager::wait_for_schema_stability`

*Function*

Waits, as the binding of a statement that names `table` does, until no other
transaction holds the `Sch-M` of that table, then gives the `Sch-S` it took back;
answers whether it had to wait.

Nothing is asked when `txn` already holds a mode on the table: what it holds stands
in the way of a `Sch-M` of another transaction, and giving a lock back here would
give that mode back with it (`tests/schema_lock.rs`,
`a_wait_at_binding_leaves_the_locks_already_held`). A free table answers `false`
and leaves nothing held (`a_wait_at_binding_on_a_free_table_holds_nothing`); a
table under the `Sch-M` of another transaction waits for its end and answers `true`
(`a_wait_at_binding_waits_for_the_end_of_the_ddl`). The caller binds again after a
`true`: the catalogue it bound against may have changed during the wait.

`timeout` is the `SET LOCK_TIMEOUT` of the session, passed here because `txn` does
not carry it (`session_timeout`), and `wait` the cancellation token of the request.

## Errors

1222, severity 16, state 56 when `timeout` runs out (`tests/schema_lock.rs`,
`a_wait_at_binding_that_times_out_is_1222_state_56`), 1205 for a transaction chosen
as a deadlock victim, and the internal error of a cancelled wait.

```rust
fn wait_for_schema_stability(self: &Self, txn: &TxnHandle, table: TableId, timeout: LockTimeout, wait: &LockWait) -> SqlResult<bool>
```



### `manager::TransactionManager::write_lock`

*Function*

Takes the exclusive lock `txn` needs to change one row, held until it commits or
rolls back.

An `IX` on the table, then an `X` on the row, at the four lock-based levels —
`ReadUncommitted` included (`tests/isolation.rs`,
`write_lock_takes_x_at_every_level`). A row this transaction was reading under
`ReadCommitted` stops being given back by [`TransactionManager::end_row_read`]: the
`X` this call took is stronger than the `S` the read had (`tests/isolation.rs`,
`a_row_converted_to_x_keeps_its_lock`).

`READPAST` is not read here: a write that cannot take its row waits or fails, it does
not leave the row out (`tests/isolation.rs`, `readpast_does_not_apply_to_a_write`).

## Errors

The error of a refused lock, as [`TransactionManager::read_lock`] reports it.

```rust
fn write_lock(self: &Self, txn: &TxnHandle, table: TableId, row: RowId, hints: &LockIntent, wait: &LockWait) -> SqlResult<()>
```


## Module `schema_lock`

### `schema_lock::SchemaHold`

*Struct*

What [`TransactionManager::hold_schema_stability`] did on one table.

**Fields:**
- `taken: bool` - The `Sch-S` was taken by this call: the end of the statement gives it back.
- `waited: bool` - Another transaction held the `Sch-M` of the table, and the call waited for its end.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SchemaHold) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SchemaHold`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> SchemaHold`


## Module `snapshot_modes`

### `snapshot_modes::VersioningMode`

*Enum*

Which engine serves a read: the shared lock of `isolation.rs`, or a snapshot.

**Variants:**
- `Locking` - The read takes the lock its level asks for. The mode of a database whose options
- `StatementSnapshot` - `READ_COMMITTED_SNAPSHOT`: no shared lock, a snapshot taken at each
- `TxnSnapshot` - `SNAPSHOT` under `ALLOW_SNAPSHOT_ISOLATION`: no shared lock, one snapshot pinned by

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &VersioningMode) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> VersioningMode`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `snapshot_modes::VersioningOptions`

*Struct*

The two database options that turn the versioning engine on, as `sys.databases` shows
them (`is_read_committed_snapshot_on`, `snapshot_isolation_state`).

Built by its literal or by [`VersioningOptions::default`], which is both off.

**Fields:**
- `read_committed_snapshot: bool` - `READ_COMMITTED_SNAPSHOT ON`: a `READ COMMITTED` read takes no shared lock and reads
- `allow_snapshot_isolation: bool` - `ALLOW_SNAPSHOT_ISOLATION ON`: the `SNAPSHOT` level may be asked for; its snapshot

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> VersioningOptions`
- **PartialEq**
  - `fn eq(self: &Self, other: &VersioningOptions) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> VersioningOptions`


## Module `table_lock`

### `table_lock::ESCALATION_THRESHOLD`

*Constant*: `usize`

Row locks held on one table at or above this count convert to a table lock through
[`TransactionManager::maybe_escalate`].



### `table_lock::TableLockDecision`

*Enum*

What granularity one instruction uses on one table.

**Variants:**
- `RowLevel` - Row locks are still needed for each row of the instruction.
- `TableShared` - An `S` on the table was taken; row shared locks can be skipped.
- `TableExclusive` - An `X` on the table was taken; another transaction's [`TransactionManager::read_lock`]

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableLockDecision) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TableLockDecision`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
