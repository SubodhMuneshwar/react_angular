# 📚 Documentation Index

Central map of architectural, cryptographic, database, API, and operational specifications for the **Private E2EE Memory Vault**.

---

## Core Specifications

* [Project Architecture & Threat Model](../ARCHITECTURE.md) — 3 security zones, key hierarchy, transport flows, and 6-step roadmap.
* [MV01 Wire Format & Test Vectors](wire_format_spec.md) — 18-byte header, 23-byte RFC 4122 UUID AAD, HKDF labels, and boundary vectors.
* [Cloud Storage & Resumable Commit](storage_and_resumability.md) — Google Drive `drive.file` setup, chunk staging, `meta.bin` commit marker, and reconciliation.
* [SQLite (WAL) Schema & Indexing](sqlite_schema_and_indexing.md) — Tables, PRAGMAs, cursor pagination, `If-Match` concurrency, and safe snapshots.
* [REST API Payload & Error Reference](api_reference.md) — Endpoint payloads, `__Host-` session cookies, `X-Vault-CSRF`, and `ProblemDetails`.
