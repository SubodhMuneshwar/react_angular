# 📚 Documentation Index

Central map of architectural, cryptographic, database, API, and operational specifications for the **GoBlu Private E2EE Memory Vault**.

---

## Core Specifications

* [Project Architecture & Threat Model](../ARCHITECTURE.md) — 3 security zones, key hierarchy, transport flows, and 6-step roadmap.
* [MV01 Wire Format & Test Vectors](wire_format_spec.md) — 18-byte header, 23-byte RFC 4122 UUID AAD, HKDF labels, and boundary vectors.
* [Cloud Storage & Resumable Commit](storage_and_resumability.md) — Google Drive `drive.file` setup, chunk staging, `meta.bin` commit marker, and reconciliation.
* [SQLite (WAL) Schema & Indexing](sqlite_schema_and_indexing.md) — Tables, PRAGMAs, cursor pagination, `If-Match` concurrency, and safe snapshots.
* [REST API Payload & Error Reference](api_reference.md) — Endpoint payloads, `__Host-` session cookies, `X-Vault-CSRF`, and `ProblemDetails`.
* [React 19 Web Worker & Media Pipeline](frontend_worker_and_media.md) — Zero-copy worker RPC, `IntersectionObserver` queue, HEIC->JPEG, and voice notes.
* [Security Headers & Linux VPS Deployment](security_headers_and_vps_deploy.md) — Caddyfile TLS, CSP rationale, `systemd` hardening, and secret hygiene.
* [Standalone Decrypt CLI & Disaster Recovery](disaster_recovery_and_cli.md) — Offline recovery kit, CLI flags, and wipe-and-restore drill.
* [Testing & QA Plan](testing_and_qa_plan.md) — Spike criteria, Vitest tamper matrix, cross-runtime parity, and mobile QA.
