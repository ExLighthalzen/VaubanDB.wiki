# API

Rust API of the workspace, one page per crate, generated from the source documentation.

## Server

| Crate | Purpose |
|---|---|
| [vauban-session](API-vauban-session) | Crate `vauban-session`: connection life cycle. |
| [vauban-tds](API-vauban-tds) | Crate `vauban-tds`: TDS 7.4 protocol codec (MS-TDS): packets, client messages, server tokens, type encoding, and the TLS handshake carried in PRELOGIN. |
| [vauban-compat](API-vauban-compat) | Crate `vauban-compat`: what clients expect beyond T-SQL. |

## Language

| Crate | Purpose |
|---|---|
| [vauban-parser](API-vauban-parser) | Crate `vauban-parser`: T-SQL lexer and parser producing a complete, position-annotated AST. |
| [vauban-binder](API-vauban-binder) | Crate `vauban-binder`: gives a meaning to the AST the `parser` produced. |
| [vauban-planner](API-vauban-planner) | Crate `vauban-planner`: turns the bound logical plan into the physical plan the `executor` runs. |
| [vauban-executor](API-vauban-executor) | Crate `vauban-executor`: runs a physical statement and hands its rows to a sink. |
| [vauban-sysfn](API-vauban-sysfn) | Crate `vauban-sysfn`: registry of the T-SQL built-in functions. |

## Data

| Crate | Purpose |
|---|---|
| [vauban-types](API-vauban-types) | Crate `vauban-types`: SQL Server data types, in-memory values, `NULL` and collations. |
| [vauban-catalog](API-vauban-catalog) | Crate `vauban-catalog`: the metadata of the instance — databases, schemas, tables, columns, indexes, constraints — and the `sys.*` / `INFORMATION_SCHEMA` views built on them. |
| [vauban-txn](API-vauban-txn) | Crate `vauban-txn`: transactions — identifiers, isolation levels, MVCC snapshots, write locks, conflict detection, savepoints. |
| [vauban-storage](API-vauban-storage) | Crate `vauban-storage`: the `Storage` trait, its associated types and the MVCC visibility rule shared by every implementation. |
| [vauban-errors](API-vauban-errors) | Crate `vauban-errors`: the single error type sent to SQL Server clients, its `Result` alias, the informational message type and the internal error type. |

## Other

| Crate | Purpose |
|---|---|
| [vauban-witness](API-vauban-witness) | Client-scenario integration tests for VaubanDB. |
