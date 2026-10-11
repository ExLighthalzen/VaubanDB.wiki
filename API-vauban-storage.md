# vauban-storage

Crate `vauban-storage`: the [`Storage`] trait, its associated types and the MVCC
visibility rule shared by every implementation.

This crate is a **contract between modules that do not talk to each other**: the
catalogue, the transaction manager and the executor are written against the in-memory
implementation (`MemoryStorage`) and switch to the on-disk one (`DiskStorage`) without
changing a line. Rows are versioned in both implementations: the on-disk one persists
what the in-memory one already models.

# Model

- A **logical row** is identified by a [`RowId`], unique within its table and never reused
  after a delete or a vacuum. **The `RowId` of a logical row never changes, whatever the
  implementation**: a physical move (a clustered-key change on disk) is invisible to the
  caller. The `txn` module relies on this for `lock_row` and `check_write_conflict`.
- A logical row has one or more **versions**. Each version carries `xmin: TxnId` (the
  transaction that created it) and `xmax: Option<TxnId>` (the transaction that deleted or
  replaced it, `None` otherwise). **Invariant**: the versions of a logical row form a
  chain (the `xmax` of one version is the `xmin` of the next), so for a given snapshot
  **at most one** version of a logical row is visible.
- [`TxnId`]s are assigned by `txn` and are strictly increasing over time. `storage` never
  creates a `TxnId`: it discovers a transaction at its first write and learns its fate
  through [`Storage::commit`] or [`Storage::rollback`].
- A [`Snapshot`] describes what a reader may see: `xmin` is the smallest `TxnId` still
  active when the snapshot was taken (every `TxnId < xmin` is finished), `xmax` is the
  next `TxnId` to be assigned (every `TxnId >= xmax` is invisible), `active` lists the
  transactions in progress within `[xmin, xmax)` (sorted), and `own` is the reading
  transaction. `own` may be `>= xmax` when the snapshot was taken before the transaction
  started; the visibility rule handles `own` before anything else.
- **Visibility rule** ([`Snapshot::is_settled`], [`Snapshot::is_visible`]): a transaction
  `t` is *settled* for a snapshot when `t == own`, or when `t < xmax`, `t` is not listed
  in `active` and its status is `Committed`. A version `(xmin, xmax)` is *visible* when
  `xmin` is settled and `xmax` is not `Some(x)` with `x` settled. Consequences: a
  transaction sees its own uncommitted writes; a delete by another uncommitted
  transaction does not hide the row; a version whose creator rolled back is never visible;
  a delete by a rolled-back transaction hides nothing. `txn` reuses `is_settled` in
  `check_write_conflict`.
- **DDL is not transactional at the storage level**: `create_*`/`drop_*` take effect
  immediately and have no `txn` parameter. The SQL-level transactional behaviour of DDL is
  built by the caller; the protocol is written in the [`Storage`] documentation.
- **No shape change**: the trait has no `ALTER TABLE`. The caller creates a table of the
  new shape, copies the visible rows, switches the reference in the catalogue and drops the
  old table at commit. `TRUNCATE` is a `delete` of every visible row, or a re-creation by
  the same procedure.
- **No unversioned data**: a counter that must survive a rollback (`IDENTITY`) is
  implemented with a short autonomous transaction, serialised by the caller.

## Contents

- [`disk`](#module-disk)
- [`disk::DiskStorage`](#methods-of-diskdiskstorage)
- [`ids`](#module-ids)
- [`key_range`](#module-key_range)
- [`memory`](#module-memory)
- [`row`](#module-row)
- [`shape`](#module-shape)
- [`snapshot`](#module-snapshot)
- [`snapshot::Snapshot`](#methods-of-snapshotsnapshot)
- [`storage`](#module-storage)

## Module `disk`

### `disk::DiskOptions`

*Struct*

Options of an on-disk instance, passed to [`DiskStorage::open`].

**Fields:**
- `buffer_pages: usize` - Number of frames the buffer pool holds, that is `buffer_pages * 8192` bytes of cache.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &DiskOptions) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DiskOptions`
- **Default**
  - `fn default() -> Self` - 1 024 pages, that is 8 MiB of cache.



### `disk::DiskStorage`

*Struct*

Durable implementation of [`crate::Storage`] over a directory of paged files.

The structure holds the directory, the open files, the control block read from
`vauban.ctl` and the buffer pool over the data file. On the path of the engine, pages of
`data` are read and written through the pool: a caller `pin`s a page rather than reading
it, and the reads and writes of the file layer are issued from there.
[`DiskStorage::data`] is a second `pub(crate)` handle on the same file, which the tests of
this module use to write a page behind the pool, and which the allocator ([`alloc`]) grows;
each access of the file layer names its own offset, so the two may move pages at once. The `impl Storage` is in `storage_impl`.

**Methods:**

- `fn open(dir: &Path, opts: DiskOptions) -> Result<Self, InternalError>` - Opens the instance held by `dir`, or creates an empty one.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Storage**
  - `fn create_database(self: &Self, name: &str) -> SqlResult<DbId>`
  - `fn drop_database(self: &Self, db: DbId) -> SqlResult<()>`
  - `fn databases(self: &Self) -> SqlResult<Vec<(DbId, String)>>`
  - `fn create_table(self: &Self, db: DbId, shape: &TableShape) -> SqlResult<TableId>`
  - `fn drop_table(self: &Self, table: TableId) -> SqlResult<()>`
  - `fn tables(self: &Self, db: DbId) -> SqlResult<Vec<(TableId, TableShape)>>`
  - `fn create_index(self: &Self, table: TableId, def: &IndexShape) -> SqlResult<IndexId>`
  - `fn drop_index(self: &Self, index: IndexId) -> SqlResult<()>`
  - `fn indexes(self: &Self, table: TableId) -> SqlResult<Vec<(IndexId, IndexShape)>>`
  - `fn insert(self: &Self, txn: TxnId, table: TableId, row: &Row) -> SqlResult<RowId>`
  - `fn update(self: &Self, txn: TxnId, table: TableId, id: RowId, row: &Row) -> SqlResult<()>`
  - `fn delete(self: &Self, txn: TxnId, table: TableId, id: RowId) -> SqlResult<()>`
  - `fn get(self: &Self, snap: &Snapshot, table: TableId, id: RowId) -> SqlResult<Option<Row>>`
  - `fn scan(self: &Self, snap: &Snapshot, table: TableId) -> SqlResult<Box<dyn RowIter>>`
  - `fn seek(self: &Self, snap: &Snapshot, index: IndexId, range: &KeyRange, dir: Direction) -> SqlResult<Box<dyn RowIter>>`
  - `fn latest_version(self: &Self, table: TableId, id: RowId) -> SqlResult<Option<(TxnId, Row)>>`
  - `fn commit(self: &Self, txn: TxnId) -> SqlResult<()>`
  - `fn rollback(self: &Self, txn: TxnId) -> SqlResult<()>`
  - `fn savepoint(self: &Self, txn: TxnId) -> SqlResult<SavepointId>`
  - `fn rollback_to(self: &Self, txn: TxnId, sp: SavepointId) -> SqlResult<()>`
  - `fn checkpoint(self: &Self) -> SqlResult<()>`
  - `fn vacuum(self: &Self, horizon: TxnId) -> SqlResult<()>`
  - `fn next_txn_id(self: &Self) -> u64`
  - `fn committed_txn_high_water(self: &Self) -> u64`


## Methods of `disk::DiskStorage`

### `disk::DiskStorage::open`

*Function*

Opens the instance held by `dir`, or creates an empty one.

## Layout of an instance

An instance is one directory holding three files:

| File | Contents |
|---|---|
| `vauban.ctl` | versioned header and persisted counters, 128 bytes ([`control`]) |
| `data` | the pages, a whole number of 8 192-byte pages, 0 at creation ([`file`]) |
| `wal` | the journal, empty at creation; its record format is that of the `wal` module |

## Creation

`dir` is created when it is missing (`create_dir_all`, parents included). A directory
that holds no `vauban.ctl`, no `data` and no `wal` is taken for an empty one and the
three files are created in it; anything else it may hold is left alone, so that the
`tls/` directory the server writes does not make it look like an instance.

`data` and `wal` are created first, then `vauban.ctl` is written and `sync_all`ed. A
crash between the two steps leaves `data` or `wal` without a `vauban.ctl`. When both
are empty or absent, the creation had written nothing yet: the next `open` removes
them and creates the instance again (test
`open_completes_a_creation_stopped_before_its_control_file`). When one of them holds
bytes, the next `open` reports corruption rather than creating an instance over them;
a crash before them leaves a directory this `open` treats as the empty one it is.

## Reopening

A `vauban.ctl` that is there is read and checked: its size, its magic, its
`format_version` and its checksum. A `format_version` other than the 2 this build
writes is
[`InternalError::Corruption`], and this build does not migrate it. `data` and `wal`
are then opened as they stand; either of the two missing is
[`InternalError::Corruption`] naming the file, and so is a `data` whose size is not a
whole number of pages. A directory that holds a non-empty `data` or `wal` without a
`vauban.ctl` is corruption too: it holds part of an instance, and this build does not
complete it.

The journal is opened by [`wal::Wal::open`], which scans its records and truncates a
tail an unfinished append left behind. A `data` that holds more pages than the
`next_page_id` of `vauban.ctl` has those pages counted as handed out
([`alloc::count_the_pages_of_data`]), before the catalogue is read.

## Recovery

Once the three files are open and the pool is built, [`recover::recover`] replays the
journal: the row records of the transactions that hold a `Commit` are applied to the
heaps, the ones of the transactions that do not are left out, and the counters of
`vauban.ctl` take the identifiers the journal names. The replay starts at the first
record of the journal rather than at [`control::Control::latest_checkpoint_lsn`], and
is idempotent, both of which [`recover`] explains and
`recover::tests::txn_straddling_checkpoint_is_redone` asserts. What it found is kept
in [`DiskStorage::recovery`], which is where the head page of a heap and the list of
the interrupted transactions are read from
([`version::HeapTable::resume_after_recovery`]).

## Buffer pool

The instance opens with a pool of `opts.buffer_pages` frames over `data`, empty: no
page is read at open time. The pool reads the durable LSN of the journal through the
[`WalHandle`] this `open` builds, so a page it holds waits for the record that
describes it to be flushed ([`buffer::BufferPool::flush`]). `buffer_pages == 0` is
[`InternalError::Bug`], checked before any file is touched, so a refused option leaves
no half-created instance.

## Errors

A failure reported by the operating system is [`InternalError::Io`]; a file that is
there but does not hold what this build reads is [`InternalError::Corruption`]; an
option this build refuses is [`InternalError::Bug`].

```rust
fn open(dir: &Path, opts: DiskOptions) -> Result<Self, InternalError>
```


## Module `ids`

### `ids::DbId`

*Struct*

Identifier of a database, unique within the instance, assigned by
[`Storage::create_database`](crate::Storage::create_database).

**Tuple Struct**: `(u32)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &DbId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &DbId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DbId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &DbId) -> $crate::cmp::Ordering`



### `ids::IndexId`

*Struct*

Identifier of an index, unique within the **whole instance** (not per table),
assigned by [`Storage::create_index`](crate::Storage::create_index).

**Tuple Struct**: `(u32)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &IndexId) -> $crate::cmp::Ordering`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &IndexId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> IndexId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ids::RowId`

*Struct*

Identifier of a logical row, unique within its table, never reused after a delete or
a vacuum, and stable for the whole life of the row in every implementation.

**Tuple Struct**: `(u64)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &RowId) -> $crate::cmp::Ordering`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &RowId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &RowId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> RowId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ids::SavepointId`

*Struct*

Identifier of a savepoint, assigned by
[`Storage::savepoint`](crate::Storage::savepoint), increasing within its transaction
and meaningful only for that transaction.

**Tuple Struct**: `(u64)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &SavepointId) -> $crate::cmp::Ordering`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &SavepointId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &SavepointId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SavepointId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `ids::TableId`

*Struct*

Identifier of a table, unique within the **whole instance** (not per database),
assigned by [`Storage::create_table`](crate::Storage::create_table). This is why
[`Storage::drop_table`](crate::Storage::drop_table) takes no database parameter.

**Tuple Struct**: `(u32)`

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &TableId) -> $crate::option::Option<$crate::cmp::Ordering>`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TableId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &TableId) -> $crate::cmp::Ordering`



### `ids::TxnId`

*Struct*

Identifier of a transaction, assigned by the `txn` module, strictly increasing over
time. The storage layer never creates one.

**Tuple Struct**: `(u64)`

**Traits:** Copy, Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TxnId) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TxnId`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Display**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Writes the bare decimal integer, without the type name.
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Ord**
  - `fn cmp(self: &Self, other: &TxnId) -> $crate::cmp::Ordering`
- **PartialOrd**
  - `fn partial_cmp(self: &Self, other: &TxnId) -> $crate::option::Option<$crate::cmp::Ordering>`


## Module `key_range`

### `key_range::Direction`

*Enum*

Direction of a [`crate::Storage::seek`] relative to the index order.

**Variants:**
- `Forward` - From the lowest key to the highest, in index order.
- `Backward` - From the highest key to the lowest, in index order.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Direction) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Direction`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `key_range::KeyRange`

*Enum*

The set of index keys served by one [`crate::Storage::seek`].

Values are compared column by column with the same comparator as the index
([`crate::TableShape`], "Key order"). Bounds are expressed **in index order**
([`crate::KeyColumn::descending`] already applied): `lo` is the first key served in
[`Direction::Forward`], `hi` the last.

A key of length `p` shorter than the index key is a *prefix* and designates the set of
all keys that start with it, `NULL` equal to `NULL` in every column. A prefix longer than
the index key, or a [`Value`] whose variant does not match the [`vauban_types::TypeInfo`]
of its column, is a caller bug (`InternalError::Bug`). Not `Eq`: [`Value`] is not.

**Variants:**
- `Point(Vec<vauban_types::Value>)` - The keys whose first `k.len()` columns equal `k` (`k.len()` may be shorter than the
- `Between(std::ops::Bound<Vec<vauban_types::Value>>, std::ops::Bound<Vec<vauban_types::Value>>)` - The keys between two bounds, in index order. `Bound::Included(p)` includes the whole
- `Full` - The whole index.

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &KeyRange) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> KeyRange`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `memory`

### `memory::MemoryStorage`

*Struct*

In-memory [`Storage`]. Cheap to create, forgets everything when dropped.

All methods take `&self`: the state lives behind a [`RwLock`], taken for writing by DDL,
`insert`, `update`, `delete`, `savepoint`, `rollback_to`, `commit`, `rollback` and
`vacuum`, for reading by `get`, `scan`, `seek`, `latest_version`, `databases`, `tables`
and `indexes`. No method ever returns something that keeps the lock: `scan` and `seek`
copy the visible rows while holding it, then release it before handing out the
iterator.

## Indexes

An index is a `Vec` of entries sorted by `(key, RowId, version)`, one entry per row
**version** (`index::Index`); `seek` filters the entries of the requested range by the
visibility of their version. Every `insert`/`update` adds entries (after the uniqueness
check of "Duplicate keys" on [`Storage`]), `rollback`/`rollback_to` remove the entries
of the versions they undo, `vacuum` those of the versions it discards; `delete` leaves
the index alone, visibility does the filtering. The clustered key is not an index:
`scan` sorts the visible rows with the same comparator (`key_order::KeyOrder`).

## Transaction statuses

The registry only knows the transactions that wrote (`insert`, `update`, `delete`),
took a `savepoint`, or were explicitly committed or rolled back, and `vacuum` forgets
the finished ones below its horizon. Any other transaction is reported as `Committed` to
[`Snapshot::is_visible`]. This closure is exact in both cases:

- a transaction the storage never saw wrote nothing, so no version carries its id and
  its status influences nothing;
- a transaction forgotten by `vacuum` had finished below the horizon. If it had aborted,
  `rollback` had removed its versions and reset the `xmax`s it set, and the second pass
  of `vacuum` discards any version its `xmin` still named before the registry is pruned.
  If it had committed, the first pass discarded every version whose `xmax` names it; the
  only surviving references are `xmin`s of committed versions, for which `Committed` is
  the truth. A usable snapshot (`xmin >= horizon`) therefore gets the same answers as
  before the pruning, which is what the contract of [`Storage::vacuum`] demands.

**Methods:**

- `fn new() -> Self` - An empty storage: no database, no table, no index, no transaction known.

**Trait Implementations:**

- **Default**
  - `fn default() -> MemoryStorage`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Storage**
  - `fn create_database(self: &Self, name: &str) -> SqlResult<DbId>`
  - `fn drop_database(self: &Self, db: DbId) -> SqlResult<()>`
  - `fn databases(self: &Self) -> SqlResult<Vec<(DbId, String)>>`
  - `fn create_table(self: &Self, db: DbId, shape: &TableShape) -> SqlResult<TableId>`
  - `fn drop_table(self: &Self, table: TableId) -> SqlResult<()>`
  - `fn tables(self: &Self, db: DbId) -> SqlResult<Vec<(TableId, TableShape)>>`
  - `fn create_index(self: &Self, table: TableId, def: &IndexShape) -> SqlResult<IndexId>`
  - `fn drop_index(self: &Self, index: IndexId) -> SqlResult<()>`
  - `fn indexes(self: &Self, table: TableId) -> SqlResult<Vec<(IndexId, IndexShape)>>`
  - `fn insert(self: &Self, txn: TxnId, table: TableId, row: &Row) -> SqlResult<RowId>`
  - `fn update(self: &Self, txn: TxnId, table: TableId, id: RowId, row: &Row) -> SqlResult<()>`
  - `fn delete(self: &Self, txn: TxnId, table: TableId, id: RowId) -> SqlResult<()>`
  - `fn get(self: &Self, snap: &Snapshot, table: TableId, id: RowId) -> SqlResult<Option<Row>>`
  - `fn scan(self: &Self, snap: &Snapshot, table: TableId) -> SqlResult<Box<dyn RowIter>>`
  - `fn seek(self: &Self, snap: &Snapshot, index: IndexId, range: &KeyRange, dir: Direction) -> SqlResult<Box<dyn RowIter>>`
  - `fn latest_version(self: &Self, table: TableId, id: RowId) -> SqlResult<Option<(TxnId, Row)>>`
  - `fn commit(self: &Self, txn: TxnId) -> SqlResult<()>`
  - `fn rollback(self: &Self, txn: TxnId) -> SqlResult<()>`
  - `fn savepoint(self: &Self, txn: TxnId) -> SqlResult<SavepointId>`
  - `fn rollback_to(self: &Self, txn: TxnId, sp: SavepointId) -> SqlResult<()>`
  - `fn checkpoint(self: &Self) -> SqlResult<()>`
  - `fn vacuum(self: &Self, horizon: TxnId) -> SqlResult<()>`
  - `fn committed_txn_high_water(self: &Self) -> u64`


## Module `row`

### `row::Row`

*Struct*

The content of one row version: one [`Value`] per column of the table, in
[`crate::TableShape::columns`] order.

The storage layer checks the arity (`0.len() == columns.len()`) and nothing else: the
executor is responsible for the values matching the column types. Not `Eq`: [`Value`]
is not.

**Tuple Struct**: `(Vec<vauban_types::Value>)`

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Row) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Row`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `row::RowIter`

*Trait*

An iterator over the rows produced by [`crate::Storage::scan`] and
[`crate::Storage::seek`]: the [`RowId`] of each visible logical row and the content of
its visible version.

Any iterator with the right `Item` type is a `RowIter` (blanket impl below), so
implementations may return any concrete iterator boxed. An error item (I/O failure on
disk) ends the iteration: the caller must not pull further items after an `Err`.


## Module `shape`

### `shape::IndexShape`

*Struct*

Shape of an index on one table.

**Fields:**
- `columns: Vec<KeyColumn>` - Key columns, in key order. Never empty; every `column` is `< columns.len()` of the
- `unique: bool` - `true` forbids two *live* rows with the same key. For this test, `NULL` equals `NULL`
- `included: Vec<u16>` - Positions of the non-key columns stored in the index leaves. Stored as given, with no

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> IndexShape`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &IndexShape) -> bool`



### `shape::KeyColumn`

*Struct*

One column of a key (clustered key or index key) and its sort direction.

**Fields:**
- `column: u16` - Position of the column in [`TableShape::columns`], zero-based.
- `descending: bool` - `true` reverses the order of this column, `NULL` included: `NULL` sorts first on an

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &KeyColumn) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> KeyColumn`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `shape::TableShape`

*Struct*

Shape of a table: the type of each column and the optional clustered key.

## Key order

Wherever this crate orders keys (clustered key, index key, [`crate::KeyRange`] bounds),
the order of one column is: `NULL` first (handled by `storage` itself, `compare` returning
`Ok(None)`), then `vauban_types::compare(a, b, &collation)` (signature
`SqlResult<Option<Ordering>>`) with the collation of the column's
[`TypeInfo`] ([`vauban_types::Collation::DEFAULT`] when it is `None`).
[`KeyColumn::descending`] reverses the whole thing, `NULL` included. Composite keys are
compared column by column. Equal keys are ordered by increasing [`crate::RowId`].

**Fields:**
- `columns: Vec<vauban_types::TypeInfo>` - Type of each column, in position order. Never empty. A [`crate::Row`] of this table
- `clustered_key: Option<Vec<KeyColumn>>` - Clustered key, if any. Defines the order of [`crate::Storage::scan`] and the physical

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TableShape`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TableShape) -> bool`


## Module `snapshot`

### `snapshot::Snapshot`

*Struct*

What a reading transaction may see. Built by the `txn` module, never by `storage`.

- `xmin`: the smallest [`TxnId`] still active when the snapshot was taken. Every
  `TxnId < xmin` is finished (committed or aborted).
- `xmax`: the next `TxnId` to be assigned when the snapshot was taken. Every
  `TxnId >= xmax` is invisible (except `own`).
- `active`: the transactions in progress within `[xmin, xmax)`, sorted in increasing
  order. A transaction listed here is invisible even if it has committed since.
- `own`: the reading transaction. It may be `>= xmax` when the snapshot was taken before
  the transaction started; the rule handles `own` before anything else.

The visibility rule lives here, in [`Snapshot::is_settled`] and [`Snapshot::is_visible`],
so that both implementations and the `txn` module (`check_write_conflict`) share it.

**Fields:**
- `xmin: crate::TxnId` - Smallest transaction still active at snapshot time; every `TxnId < xmin` is finished.
- `xmax: crate::TxnId` - Next transaction to be assigned at snapshot time; every `TxnId >= xmax` is invisible.
- `active: Vec<crate::TxnId>` - Transactions in progress within `[xmin, xmax)` at snapshot time, sorted.
- `own: crate::TxnId` - The reading transaction.

**Methods:**

- `fn is_settled(self: &Self, t: TxnId, status: &dyn Fn) -> bool` - Whether the effects of transaction `t` count as done for this snapshot.
- `fn is_visible(self: &Self, xmin: TxnId, xmax: Option<TxnId>, status: &dyn Fn) -> bool` - Whether the version `(xmin, xmax)` is visible to this snapshot.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Snapshot`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &Snapshot) -> bool`



### `snapshot::TxnStatus`

*Enum*

The fate of a transaction, as known by the storage layer.

An implementation learns a transaction at its first write (`InProgress`) and its fate
through [`crate::Storage::commit`] (`Committed`) or [`crate::Storage::rollback`]
(`Aborted`). Transactions forgotten by [`crate::Storage::vacuum`] are all `Committed`
or `Aborted` and older than the horizon: whatever an implementation answers for them
is never consulted by a usable snapshot.

**Variants:**
- `InProgress` - The transaction has written and has neither committed nor rolled back.
- `Committed` - [`crate::Storage::commit`] returned `Ok` for this transaction.
- `Aborted` - [`crate::Storage::rollback`] returned `Ok` for this transaction.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &TxnStatus) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TxnStatus`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Methods of `snapshot::Snapshot`

### `snapshot::Snapshot::is_settled`

*Function*

Whether the effects of transaction `t` count as done for this snapshot.

`true` when `t == self.own`, or when `t < self.xmax`, `t` is not listed in
`self.active` and `status(t) == TxnStatus::Committed`. `status` is consulted even for
`t < self.xmin`: such a transaction is finished, but it may have been aborted.

`own` is settled unconditionally, which is what makes a transaction see its own
uncommitted writes and its own deletes. The `txn` module reuses this function in
`check_write_conflict`.

```rust
fn is_settled(self: &Self, t: TxnId, status: &dyn Fn) -> bool
```



### `snapshot::Snapshot::is_visible`

*Function*

Whether the version `(xmin, xmax)` is visible to this snapshot.

`true` when `xmin` is settled ([`Snapshot::is_settled`]) and `xmax` is not `Some(x)`
with `x` settled. Consequences: a transaction sees its own uncommitted writes; a
delete by another uncommitted transaction does not hide the row; a version whose
creator rolled back is never visible; a delete by a rolled-back transaction hides
nothing.

Because the versions of a logical row form a chain (the `xmax` of one is the `xmin`
of the next), at most one version of a row is visible to a given snapshot.

```rust
fn is_visible(self: &Self, xmin: TxnId, xmax: Option<TxnId>, status: &dyn Fn) -> bool
```


## Module `storage`

### `storage::Storage`

*Trait*

Durable storage of databases, tables and indexes, serving versioned rows to the rest of
the engine. Implemented twice (`MemoryStorage` and `DiskStorage`); the callers
(`catalog`, `txn`, `executor`) are written against this trait alone. Exactly 22 methods; the model (logical rows, versions, snapshots)
is described in the [crate documentation](API-vauban-storage#module-crate).

## Indexes are maintained by the implementation

Indexes are maintained by the implementation on every `insert`/`update`/`delete`/
`rollback`/`vacuum`. The caller only declares them ([`Storage::create_index`]) and
searches them ([`Storage::seek`]).

## DDL is not transactional at the storage level

`create_*`/`drop_*` have no `txn` parameter and take effect immediately. The
transactional behaviour of DDL at the SQL level is obtained by the caller:
[`Storage::drop_table`], [`Storage::drop_index`] and [`Storage::drop_database`] are
deferred to commit (a list of commit-time actions in `txn`, kept per savepoint), and a
[`Storage::create_table`]/[`Storage::create_index`] whose transaction rolls back is
compensated by the matching `drop_*`. A crash between the two leaves at worst an orphan
object with no reference in the catalogue. Protecting concurrent readers is the job of a
schema lock in `txn`. Note that SQL Server itself refuses `CREATE`/`DROP DATABASE` inside a
transaction (error 226). `drop_table` removes every version and every index of the
table; `drop_database` removes its tables and indexes.

## No shape change, no unversioned data

There is no `ALTER TABLE`: the caller creates a table of the new shape, copies the visible
rows, switches the catalogue reference and drops the old table at commit. There is no
unversioned data either: a counter that must survive a rollback (`IDENTITY`) is a short
autonomous transaction, serialised by the caller. This trait has no counting, statistics
or locking method: `txn` handles locks, the executor counts.

## Errors

`storage` knows nothing of SQL semantics. Every precondition violation (unknown
identifier, `Row` of the wrong arity, already committed `TxnId`, `RowId` whose latest
version is not current, invalid `SavepointId`) is a **caller bug** and returns
`Err(InternalError::Bug(msg).into())`, not a panic. The "business" errors an
implementation emits are the uniqueness violation (2601, "Duplicate keys" below) and
I/O failures (`InternalError::Io`, on disk).

## Duplicate keys

Applies to [`Storage::insert`], [`Storage::update`] and [`Storage::create_index`]. On a
duplicate, return exactly
`SqlError::duplicate_key_index(&table.to_string(), &index.to_string(), &key_text)`;
`TableId`/`IndexId` display as the bare decimal integer, which lets the caller identify
the violated index and rephrase the error with the catalogue names. This check sees the
uncommitted inserts of other transactions and replaces SQL Server's wait with an immediate
error: a deliberate difference from SQL Server. This is the barrier that holds in the
presence of concurrent writers: a prior `seek` by the executor is not enough.

A `unique` index forbids two *live* rows with the same key, where `NULL` equals `NULL` in
every column (so `(1, NULL)` can exist only once, like in a SQL Server unique index and
unlike the `=` predicate). "Live", for this test and from the point of view of the
writing transaction `txn`, means a version whose `xmin` is not `Aborted` and whose `xmax`
is `None`, or `Some(x)` with `x != txn` and `status(x) == InProgress`. A version deleted or
replaced by `txn` itself is never live for `txn` (an `UPDATE` that keeps the key, or a
`DELETE` followed by an `INSERT` of the same key in the same transaction, pass). An
in-progress transaction that inserted the key therefore blocks the others (SQL Server
waits; we return the error).

## Key order

See [`TableShape`] ("Key order"): `NULL` first, then `vauban_types::compare` with
the column's collation, reversed by `descending`, column by column, then by `RowId`.

**Methods:**

- `create_database`: Creates a database and returns its fresh [`DbId`].
- `drop_database`: Drops a database with all its tables and indexes.
- `databases`: Lists the databases of the instance.
- `create_table`: Creates an empty table of the given shape in database `db` and returns its fresh
- `drop_table`: Drops a table with all its versions and indexes.
- `tables`: Lists the tables of database `db` with their shape.
- `create_index`: Creates an index on `table` and returns its fresh [`IndexId`].
- `drop_index`: Drops an index.
- `indexes`: Lists the indexes of `table` with their shape.
- `insert`: Inserts a new logical row on behalf of transaction `txn` and returns its [`RowId`].
- `update`: Replaces the content of logical row `id` on behalf of transaction `txn`.
- `delete`: Deletes logical row `id` on behalf of transaction `txn`.
- `get`: Reads the version of logical row `id` visible to `snap`.
- `scan`: Iterates over every logical row of `table` visible to `snap`.
- `seek`: Iterates over the rows visible to `snap` whose key falls within `range`, in the order
- `latest_version`: Reads the most recent version of logical row `id`, ignoring any snapshot.
- `commit`: Commits transaction `txn`.
- `rollback`: Rolls back transaction `txn`.
- `savepoint`: Records a savepoint in transaction `txn` and returns its identifier.
- `rollback_to`: Rolls transaction `txn` back to savepoint `sp`.
- `checkpoint`: Makes everything committed so far durable.
- `vacuum`: Removes the versions that no usable snapshot can see any more.
- `next_txn_id`: Lowest transaction identifier a new [`vauban_txn::TransactionManager`] should hand out.
- `committed_txn_high_water`: Highest transaction identifier the storage already knows as finished or in progress.
