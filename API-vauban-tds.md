# vauban-tds

Crate `vauban-tds`: TDS 7.4 protocol codec ([MS-TDS]): packets, client messages,
server tokens, type encoding, and the TLS handshake carried in PRELOGIN.

This crate knows nothing about tables or queries: it turns bytes into `ClientMessage`
values and `Token` values into bytes. Only `session` and `cli` use it.

# File plan

| File(s) | Content |
|---|---|
| `error.rs`, `packet.rs`, `message.rs`, `tokens/mod.rs`, this file | error type, framing, dispatch |
| `prelogin.rs` | PRELOGIN decoding, response and encryption negotiation |
| `stream.rs` | `TdsStream`: connection life cycle and framed message I/O |
| `login7.rs` | LOGIN7 decoding and feature extensions |
| `headers.rs`, `batch.rs` | ALL_HEADERS and SQL_BATCH decoding |
| `tokens/{login_ack,env_change,done,message,feature_ext_ack}.rs` | login and status tokens |
| `types/` | TYPE_INFO and value encoding and decoding |
| `tokens/{colmetadata,row,order}.rs` | result set token encoders |
| `tests/*.rs`, `Cargo.toml` (dev-dependencies) | end-to-end tests with a real client |
| `tm.rs` | TRANSACTION_MANAGER decoding |
| `rpc.rs`, `tokens/{return_status,return_value}.rs` | RPC decoding and its response tokens |
| `tls.rs`, `tests/fixtures/` | TLS handshake carried in PRELOGIN packets |

## Contents

- [`vauban_tds`](#module-vauban_tds)
- [`batch`](#module-batch)
- [`error`](#module-error)
- [`login7`](#module-login7)
- [`message`](#module-message)
- [`packet`](#module-packet)
- [`prelogin`](#module-prelogin)
- [`rpc`](#module-rpc)
- [`stream`](#module-stream)
- [`stream::TdsReader`](#methods-of-streamtdsreader)
- [`stream::TdsStream`](#methods-of-streamtdsstream)
- [`tm`](#module-tm)
- [`tokens`](#module-tokens)

## Module `vauban_tds`

**vauban_tds**



### `ResetConnection`

*Enum*

Whether the client asks the server to reset the connection state
([MS-TDS] 2.2.3.1.2 Status: RESETCONNECTION and RESETCONNECTIONSKIPTRAN).

**Variants:**
- `None` - No reset requested.
- `Full` - RESETCONNECTION (0x08): full reset.
- `SkipTransaction` - RESETCONNECTIONSKIPTRAN (0x10): reset, skipping transaction rollback.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ResetConnection`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> ResetConnection`
- **PartialEq**
  - `fn eq(self: &Self, other: &ResetConnection) -> bool`


## Module `batch`

### `batch::SqlBatch`

*Struct*

Decoded SQL_BATCH message ([MS-TDS] 2.2.6.7).

**Fields:**
- `text: String` - `SQLText`, decoded from UCS-2.
- `transaction_descriptor: u64` - `TransactionDescriptor` of the Transaction Descriptor header ([MS-TDS] 2.2.5.3.1);
- `reset: crate::ResetConnection` - RESETCONNECTION or RESETCONNECTIONSKIPTRAN from the first packet's status

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SqlBatch) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SqlBatch`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `error`

### `error::TdsError`

*Enum*

Protocol-level error of the TDS codec.

**Variants:**
- `Io(std::io::Error)` - Underlying socket error.
- `Tls(rustls::Error)` - TLS handshake or record error ([MS-TDS] 2.2.6.5 PRELOGIN, ENCRYPTION option).
- `Malformed(&'static str)` - The byte stream violates [MS-TDS]; the label says where.
- `MessageTooLarge(usize)` - A client message exceeds the size limit given to `read_message`; carries the
- `UnexpectedPacketType(u8)` - A packet type ([MS-TDS] 2.2.3.1.1) that is valid but not expected at this point
- `Unsupported(&'static str)` - A feature the V1 refuses on purpose (MARS, TDS 8.0, SSPI, BULK_LOAD…).
- `NotImplemented(&'static str)` - A code path that is declared but not implemented yet.
- `EncryptionRefused` - The encryption negotiation failed: the client and the `EncryptPolicy` disagree.
- `ConnectionClosed` - The peer closed the connection.
- `ValueTypeMismatch{ expected: &'static str }` - A `Value` does not match the `TypeInfo` it is encoded with.
- `NullInNotNullable` - A `NULL` value in a column whose metadata says it is not nullable.
- `RowWithoutMetadata` - A `Token::Row` emitted before any `Token::ColMetaData`.
- `ColumnCountMismatch{ expected: usize, got: usize }` - A `Token::Row` whose value count differs from the last `Token::ColMetaData`.

**Methods:**

- `fn is_encoding_failure(self: &Self) -> bool` - Whether the failure is the codec refusing to turn a token into bytes, rather than

**Trait Implementations:**

- **From**
  - `fn from(source: std::io::Error) -> Self`
- **Display**
  - `fn fmt(self: &Self, __formatter: & mut ::core::fmt::Formatter) -> ::core::fmt::Result`
- **Error**
  - `fn source(self: &Self) -> ::core::option::Option<&dyn ::thiserror::__private20::Error>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **From**
  - `fn from(source: rustls::Error) -> Self`


## Module `login7`

### `login7::FeatureExt`

*Struct*

One FeatureExt entry of a LOGIN7 message ([MS-TDS] 2.2.6.4, FeatureExt).

**Fields:**
- `id: u8` - `FeatureId` (e.g. [`FeatureExt::SESSIONRECOVERY`], [`FeatureExt::UTF8_SUPPORT`]).
- `data: Vec<u8>` - `FeatureData`, opaque to this crate.

**Methods:**


**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> FeatureExt`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &FeatureExt) -> bool`



### `login7::Login7`

*Struct*

Decoded LOGIN7 message ([MS-TDS] 2.2.6.4). User name and password are delivered in
clear to `session`, which authenticates.

`Debug` is implemented by hand so that the password never reaches a log line.

**Fields:**
- `username: String` - `UserName` field.
- `password: String` - `Password` field, de-obfuscated ([MS-TDS] 2.2.6.4, password encryption note).
- `database: Option<String>` - `Database` field; `None` when empty.
- `app_name: String` - `AppName` field.
- `hostname: String` - `HostName` field.
- `server_name: String` - `ServerName` field.
- `tds_version: u32` - `TDSVersion` field (0x74000004 for TDS 7.4).
- `packet_size: u32` - `PacketSize` field requested by the client.
- `client_lcid: u32` - `ClientLCID` field.
- `sspi: bool` - `fIntSecurity` flag of `OptionFlags2`: the client wants integrated (SSPI) auth.
- `features: Vec<FeatureExt>` - `FeatureExt` entries, in order of appearance.
- `language: Option<String>` - `Language` field; `None` when empty.
- `client_interface_name: String` - `CltIntName` field (client interface name, e.g. `ODBC`).
- `client_pid: u32` - `ClientPID` field.
- `read_only_intent: bool` - `fReadOnlyIntent` flag of `TypeFlags`.
- `option_flags: [u8; 4]` - Raw `OptionFlags1`, `OptionFlags2`, `TypeFlags`, `OptionFlags3`, in wire order.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Login7) -> bool`
- **Debug**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result` - Every field but the password, which is rendered as `"<redacted>"`.
- **Clone**
  - `fn clone(self: &Self) -> Login7`


## Module `message`

### `message::ClientMessage`

*Enum*

A decoded client message. PRELOGIN is handled by `TdsStream::accept` and never reaches
this enum.

**Variants:**
- `Login7(crate::login7::Login7)` - LOGIN7 ([MS-TDS] 2.2.6.4).
- `SqlBatch(crate::batch::SqlBatch)` - SQL Batch ([MS-TDS] 2.2.6.7).
- `Rpc(crate::rpc::Rpc)` - RPC Request ([MS-TDS] 2.2.6.6).
- `Attention` - Attention ([MS-TDS] 2.2.1.7), no payload.
- `TransactionManager(crate::tm::TmRequest)` - Transaction Manager Request ([MS-TDS] 2.2.6.9).
- `Unsupported(u8)` - Any other packet type, carried as its header byte so the session can refuse it.
- `Refused{ packet_type: u8, reason: &'static str }` - A message read to its last packet, framed and laid out as [MS-TDS] describes, whose

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`


## Module `packet`

### `packet::PacketType`

*Enum*

Packet type, first byte of the header ([MS-TDS] 2.2.3.1.1 Type).

**Variants:**
- `SqlBatch` - SQL_BATCH (0x01).
- `PreTds7Login` - PRE_TDS7_LOGIN (0x02), refused.
- `Rpc` - RPC (0x03).
- `TabularResult` - TABULAR_RESULT (0x04): every server response.
- `Attention` - ATTENTION (0x06).
- `BulkLoad` - BULK_LOAD (0x07), refused in V1.
- `FedAuthToken` - FEDAUTH_TOKEN (0x08), refused in V1.
- `TransactionManager` - TRANSACTION_MANAGER (0x0E).
- `Login7` - LOGIN7 (0x10).
- `Sspi` - SSPI (0x11), refused in V1.
- `PreLogin` - PRELOGIN (0x12).
- `Unknown(u8)` - Any value not listed by [MS-TDS] 2.2.3.1.1.

**Methods:**

- `fn from_u8(byte: u8) -> Self` - Maps the header byte to a packet type.
- `fn to_u8(self: Self) -> u8` - Header byte of this packet type.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> PacketType`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &PacketType) -> bool`


## Module `prelogin`

### `prelogin::EncryptPolicy`

*Enum*

Server-side encryption policy applied during the PRELOGIN negotiation
([MS-TDS] 2.2.6.5, option ENCRYPTION).

**Variants:**
- `Off` - No TLS at all (server announces ENCRYPT_NOT_SUP); clients that insist on
- `Optional` - Server announces ENCRYPT_OFF: the login alone is encrypted when the client sends
- `Required` - Server announces ENCRYPT_REQ: everything is encrypted; clients that cannot encrypt

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &EncryptPolicy) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> EncryptPolicy`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `rpc`

### `rpc::Rpc`

*Struct*

Decoded RPC message ([MS-TDS] 2.2.6.6).

**Fields:**
- `proc: RpcProc` - `ProcName` or `ProcID`.
- `options: u16` - `OptionFlags` (fWithRecomp, fNoMetaData, fReuseMetaData).
- `params: Vec<RpcParam>` - `ParameterData` entries, in order.
- `transaction_descriptor: u64` - `TransactionDescriptor` of the ALL_HEADERS block ([MS-TDS] 2.2.5.3.1); 0 when absent.
- `reset: crate::ResetConnection` - RESETCONNECTION or RESETCONNECTIONSKIPTRAN from the first packet's status

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Rpc) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Rpc`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `rpc::RpcParam`

*Struct*

One RPC parameter ([MS-TDS] 2.2.6.6, ParameterData).

**Fields:**
- `name: String` - `ParamMetaData.Name`, without the leading `@` handling (kept as sent).
- `output: bool` - `StatusFlags.fByRefValue`: OUTPUT parameter.
- `default: bool` - `StatusFlags.fDefaultValue`: use the procedure's default.
- `ty: vauban_types::TypeInfo` - `TYPE_INFO` of the parameter.
- `value: vauban_types::Value` - Decoded value (`Value::Null` for NULL).

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &RpcParam) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> RpcParam`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `rpc::RpcProc`

*Enum*

Target of an RPC: a procedure name or a well-known `ProcID`
([MS-TDS] 2.2.6.6, ProcIDSwitch: 10 = sp_executesql, 11 = sp_prepare, …).

**Variants:**
- `Name(String)` - `ProcName` as US_VARCHAR.
- `Id(u16)` - `ProcID` (0xFFFF switch followed by the identifier).

**Methods:**

- `fn well_known_name(self: &Self) -> Option<&'static str>` - The procedure name a `ProcID` of [MS-TDS] 2.2.6.6 stands for (`Id(10)` →

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &RpcProc) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> RpcProc`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`


## Module `stream`

### `stream::TdsReader`

*Struct*

Read half of a `TdsStream` after `split`.

**Generic Parameters:**
- S

**Methods:**

- `fn read_message(self: & mut Self) -> Result<ClientMessage, TdsError>` - Reads and decodes the next client message; an oversized one is skipped and
- `fn take_skipped_reset(self: & mut Self) -> ResetConnection` - The RESETCONNECTION or RESETCONNECTIONSKIPTRAN of the last message `read_message`



### `stream::TdsStream`

*Struct*

A TDS connection after PRELOGIN: raw socket or TLS, framing, packet size, negotiated
`TlsMode` and SPID. The only object the session manipulates.

`S` is the underlying byte stream, `TcpStream` in the server; the tests use
`tokio::io::duplex`.

**Generic Parameters:**
- S

**Methods:**

- `fn read_message(self: & mut Self) -> Result<ClientMessage, TdsError>` - Reads and decodes the next client message, whatever the transport.
- `fn set_max_message_size(self: & mut Self, max: usize)` - Largest client message, in payload bytes, that `read_message` hands over; the
- `fn write_tokens(self: & mut Self, tokens: &[Token]) -> Result<(), TdsError>` - Encodes `tokens` into the response buffer; every packet that becomes full leaves
- `fn flush(self: & mut Self) -> Result<(), TdsError>` - Ends the current response: sends the remainder with EOM. One response = one `flush`;
- `fn set_packet_size(self: & mut Self, size: u16)` - Packet size for the packets sent from now on (clamped to `512..=32767`).
- `fn set_spid(self: & mut Self, spid: i16)` - SPID written in the header of every following packet ([MS-TDS] 2.2.3.1.4); 0 before.
- `fn downgrade_encryption(self: Self) -> Self` - Goes back to clear text when the negotiated mode is `LoginOnly` (ENCRYPT_OFF): the
- `fn stays_encrypted_after_login(self: &Self) -> bool` - Whether the connection stays encrypted once the login is over: true when the client
- `fn split(self: Self) -> (TdsReader<S>, TdsWriter<S>)` - Splits the connection into independent halves so that an ATTENTION can be read
- `fn accept(tcp: TcpStream, tls: Option<Arc<ServerConfig>>, policy: EncryptPolicy) -> Result<Self, TdsError>` - Performs the PRELOGIN exchange and, if negotiated, the TLS handshake carried in



### `stream::TdsWriter`

*Struct*

Write half of a `TdsStream` after `split`: response buffer, packet size, `PacketID`
and SPID.

**Generic Parameters:**
- S

**Methods:**

- `fn write_tokens(self: & mut Self, tokens: &[Token]) -> Result<(), TdsError>` - Same as `TdsStream::write_tokens`.
- `fn flush(self: & mut Self) -> Result<(), TdsError>` - Same as `TdsStream::flush`.
- `fn set_packet_size(self: & mut Self, size: u16)` - Same as `TdsStream::set_packet_size`.
- `fn set_spid(self: & mut Self, spid: i16)` - Same as `TdsStream::set_spid`.


## Methods of `stream::TdsReader`

### `stream::TdsReader::take_skipped_reset`

*Function*

The RESETCONNECTION or RESETCONNECTIONSKIPTRAN of the last message `read_message`
dropped for its size ([MS-TDS] 2.2.3.1.2), then `None` until another such message.
A client that set the bit expects the reset even though its request is refused.

```rust
fn take_skipped_reset(self: & mut Self) -> ResetConnection
```


## Methods of `stream::TdsStream`

### `stream::TdsStream::downgrade_encryption`

*Function*

Goes back to clear text when the negotiated mode is `LoginOnly` (ENCRYPT_OFF): the
raw stream is taken back without `close_notify`, as the state machine of
[MS-TDS] 3.3.5 sends the login response in clear text. No-op in any other mode.
The session calls it after reading the LOGIN7 and before writing the response,
when the client is waiting: nothing decrypted is pending on either side.

```rust
fn downgrade_encryption(self: Self) -> Self
```



### `stream::TdsStream::set_max_message_size`

*Function*

Largest client message, in payload bytes, that `read_message` hands over; the
reader half returned by [`TdsStream::split`] keeps it. 32 MiB until set. The PRELOGIN keeps its own, much smaller, bound.

```rust
fn set_max_message_size(self: & mut Self, max: usize)
```



### `stream::TdsStream::split`

*Function*

Splits the connection into independent halves so that an ATTENTION can be read
while a response is being written. The writer takes the buffer, the packet size,
the `PacketID` counter and the SPID with it.

```rust
fn split(self: Self) -> (TdsReader<S>, TdsWriter<S>)
```


## Module `tm`

### `tm::TmRequest`

*Enum*

Decoded TRANSACTION_MANAGER request ([MS-TDS] 2.2.6.9, RequestType).

`transaction_descriptor` is the `TransactionDescriptor` of the ALL_HEADERS block
([MS-TDS] 2.2.5.3.1), 0 when the client is outside any explicit transaction. The
session matches it against the transaction it handed out in its ENVCHANGE.

**Variants:**
- `Begin{ transaction_descriptor: u64, isolation: u8, name: String }` - TM_BEGIN_XACT (5).
- `Commit{ transaction_descriptor: u64, name: String, begin_next: Option<u8> }` - TM_COMMIT_XACT (7).
- `Rollback{ transaction_descriptor: u64, name: String, begin_next: Option<u8> }` - TM_ROLLBACK_XACT (8).
- `Save{ transaction_descriptor: u64, name: String }` - TM_SAVE_XACT (9).
- `Unsupported(u16)` - Any other `RequestType` (TM_GET_DTC_ADDRESS, TM_PROPAGATE_XACT, undefined values).

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> TmRequest`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TmRequest) -> bool`


## Module `tokens`

### `tokens::ColumnFlags`

*Struct*

`Flags` of a COLMETADATA column ([MS-TDS] 2.2.7, token COLMETADATA).

**Fields:**
- `nullable: bool` - `fNullable`.
- `case_sensitive: bool` - `fCaseSen`.
- `updatable: bool` - `usUpdateable` = 1 (read/write).
- `identity: bool` - `fIdentity`.
- `computed: bool` - `fComputed`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnFlags) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> ColumnFlags`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Default**
  - `fn default() -> ColumnFlags`



### `tokens::ColumnMeta`

*Struct*

One column of a COLMETADATA ([MS-TDS] 2.2.7, token COLMETADATA, ColumnData).

**Fields:**
- `name: String` - `ColName`.
- `ty: vauban_types::TypeInfo` - `TYPE_INFO`.
- `flags: ColumnFlags` - `Flags`.

**Traits:** Eq

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> ColumnMeta`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &ColumnMeta) -> bool`



### `tokens::DoneStatus`

*Struct*

`Status` bit field of DONE, DONEPROC and DONEINPROC ([MS-TDS] 2.2.7, token DONE).
The spec names (`DONE_MORE`…) live only in the comments; combine with `|`.

**Tuple Struct**: `(u16)`

**Methods:**

- `fn contains(self: Self, other: Self) -> bool` - `true` when every bit of `other` is set in `self`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &DoneStatus) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DoneStatus`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **BitOrAssign**
  - `fn bitor_assign(self: & mut Self, rhs: Self)`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **BitOr**
  - `fn bitor(self: Self, rhs: Self) -> Self`



### `tokens::EnvChange`

*Enum*

ENVCHANGE payloads ([MS-TDS] 2.2.7, token ENVCHANGE, `Type` field).

**Variants:**
- `Database{ old: String, new: String }` - Type 1: database.
- `Language{ old: String, new: String }` - Type 2: language.
- `PacketSize{ old: u16, new: u16 }` - Type 4: packet size.
- `Collation{ old: Option<vauban_types::Collation>, new: vauban_types::Collation }` - Type 7: SQL collation.
- `BeginTransaction(u64)` - Type 8: begin transaction; carries the new transaction descriptor.
- `CommitTransaction(u64)` - Type 9: commit transaction; carries the descriptor of the ended transaction.
- `RollbackTransaction(u64)` - Type 10: rollback transaction; carries the descriptor of the ended transaction.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &EnvChange) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> EnvChange`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `tokens::FeatureAck`

*Struct*

One acknowledged feature of a FEATUREEXTACK ([MS-TDS] 2.2.7, token FEATUREEXTACK).

**Fields:**
- `id: u8` - `FeatureId`.
- `data: Vec<u8>` - `FeatureAckData`, opaque to this crate.

**Traits:** Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &FeatureAck) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> FeatureAck`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `tokens::Token`

*Enum*

A server token ([MS-TDS] 2.2.7). `Token::Row` is encoded as ROW or NBCROW depending on
the presence of NULLs.

**Variants:**
- `LoginAck{ tds_version: u32, program_name: String, version: [u8; 4] }` - LOGINACK.
- `EnvChange(EnvChange)` - ENVCHANGE.
- `Info(vauban_errors::InfoMessage)` - INFO.
- `Error(vauban_errors::SqlError)` - ERROR.
- `ColMetaData(Vec<ColumnMeta>)` - COLMETADATA.
- `Row(Vec<vauban_types::Value>)` - ROW or NBCROW; one value per column of the last COLMETADATA.
- `Done{ status: DoneStatus, cur_cmd: u16, row_count: Option<u64> }` - DONE.
- `DoneProc{ status: DoneStatus, cur_cmd: u16, row_count: Option<u64> }` - DONEPROC.
- `DoneInProc{ status: DoneStatus, cur_cmd: u16, row_count: Option<u64> }` - DONEINPROC.
- `ReturnStatus(i32)` - RETURNSTATUS.
- `ReturnValue{ name: String, ordinal: u16, ty: vauban_types::TypeInfo, value: vauban_types::Value }` - RETURNVALUE.
- `Order(Vec<u16>)` - ORDER: ordinals of the columns of the ORDER BY clause.
- `FeatureExtAck(Vec<FeatureAck>)` - FEATUREEXTACK.

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Token) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Token`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
