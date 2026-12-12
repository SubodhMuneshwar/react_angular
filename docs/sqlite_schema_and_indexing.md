# 🗄️ SQLite (WAL) Schema & Local Index Specification

This document defines the local SQLite database configuration, tables, indexes, optimistic concurrency rules, and snapshot lifecycle for the `.NET 10` backend.

---

## 1. Mandatory Connection `PRAGMA` Settings

Every SQLite connection opened by the `.NET 10` pool executes:

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA temp_store = MEMORY;
```

### 1.1 WAL Checkpointing & Safe Backups

Never copy `vault.db` directly from the filesystem while connections are open. Snapshot jobs run `PRAGMA wal_checkpoint(PASSIVE);` followed by `VACUUM INTO '/tmp/snapshot.sqlite';` to produce a self-contained, consistent single-file snapshot.

---

## 2. Table: `vault_config` (Singleton Row `id = 1`)

```sql
CREATE TABLE vault_config (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    format_version INTEGER NOT NULL,
    vault_version INTEGER NOT NULL DEFAULT 1,
    kdf_name TEXT NOT NULL,
    kdf_iterations INTEGER NOT NULL,
    salt_b64 TEXT NOT NULL,
    wrapped_dek_b64 TEXT NOT NULL,
    wrapped_dek_nonce_b64 TEXT NOT NULL,
    wrapped_dek_rec_b64 TEXT NOT NULL,
    wrapped_dek_rec_nonce_b64 TEXT NOT NULL,
    canary_cipher_b64 TEXT NOT NULL,
    canary_nonce_b64 TEXT NOT NULL,
    auth_hash_b64 TEXT NOT NULL,
    rec_auth_hash_b64 TEXT NOT NULL,
    drive_file_id TEXT,
    updated_at TEXT NOT NULL
);
```

The `CHECK (id = 1)` constraint guarantees at the database engine level that at most one vault record can ever exist, reinforcing the one-time `POST /api/vault/init` check against race conditions.

---

## 3. Table: `memories`

```sql
CREATE TABLE memories (
    memory_id TEXT PRIMARY KEY,
    version INTEGER NOT NULL DEFAULT 1,
    status TEXT NOT NULL CHECK (status IN ('Pending', 'Uploading', 'Committed', 'Failed', 'Trashed')),
    encrypted_meta BLOB,
    total_ciphertext_bytes INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    last_activity_at TEXT NOT NULL,
    deleted_at TEXT
);
```

### 3.1 Pagination & Sweep Indexes

```sql
CREATE INDEX idx_memories_committed_cursor
    ON memories (created_at DESC, memory_id DESC)
    WHERE status = 'Committed';

CREATE INDEX idx_memories_pending_activity
    ON memories (status, last_activity_at)
    WHERE status IN ('Pending', 'Uploading');
```

Keyset pagination (`WHERE status = 'Committed' AND (created_at, memory_id) < (@cursorCreatedAt, @cursorId) ORDER BY created_at DESC, memory_id DESC LIMIT @limit`) avoids `OFFSET` scans and guarantees stable pages even when new memories are uploaded.

---

## 4. Table: `memory_blobs`

```sql
CREATE TABLE memory_blobs (
    memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('thumb', 'media', 'meta')),
    drive_file_id TEXT NOT NULL,
    ciphertext_bytes INTEGER NOT NULL,
    chunk_count INTEGER NOT NULL,
    updated_at TEXT NOT NULL,
    PRIMARY KEY (memory_id, role)
);
```

---

## 5. Table: `staged_chunks`

```sql
CREATE TABLE staged_chunks (
    memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('thumb', 'media', 'meta')),
    chunk_index INTEGER NOT NULL CHECK (chunk_index >= 0),
    byte_length INTEGER NOT NULL CHECK (byte_length > 0),
    staged_at TEXT NOT NULL,
    PRIMARY KEY (memory_id, role, chunk_index)
);
```

If a mobile client retries `PUT .../chunks/{n}` due to a dropped response, `INSERT INTO staged_chunks ... ON CONFLICT(memory_id, role, chunk_index) DO UPDATE` overwrites the staged file and updates `byte_length` and `last_activity_at` cleanly.

---

## 6. Table: `sessions`

```sql
CREATE TABLE sessions (
    session_id_hash TEXT PRIMARY KEY,
    created_at TEXT NOT NULL,
    expires_at TEXT NOT NULL,
    last_seen_at TEXT NOT NULL
);
```

> [!IMPORTANT]
> Raw session cookie values are never stored in SQLite. Only `SHA-256(cookieToken)` is stored in `session_id_hash`, so a leaked database snapshot cannot be replayed to hijack an active browser session.

Before uploading a `VACUUM INTO` snapshot to Google Drive, the snapshot job clears the temporary copy's `sessions` and `staged_chunks` tables so cloud backups hold only durable vault and memory ciphertext records.

---

## 7. Optimistic Concurrency (`If-Match`)

Metadata updates execute:

```sql
UPDATE memories
SET encrypted_meta = @meta,
    version = version + 1,
    updated_at = @now
WHERE memory_id = @id AND version = @expectedVersion AND status = 'Committed';
```

If `rowsAffected == 0`, the endpoint returns `409 Conflict` with the latest `ETag`.

---

## 8. Memory Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending: POST /api/memories
    Pending --> Uploading: POST /commit (202)
    Pending --> Failed: Abort or 2h Inactivity Sweep
    Uploading --> Committed: meta.bin Committed on Drive
    Uploading --> Failed: Permanent Drive Error
    Committed --> Trashed: DELETE /api/memories/{id}
    Trashed --> [*]: 30-Day Purge
```

---

## 9. Fast `/api/stats` Query

```sql
SELECT
    COUNT(*) AS total_memories,
    COALESCE(SUM(total_ciphertext_bytes), 0) AS total_storage_bytes,
    MIN(created_at) AS first_upload_timestamp
FROM memories
WHERE status = 'Committed';
```

---

## 10. Lightweight Schema Migrations

Schema migrations run inside an immediate transaction (`BEGIN IMMEDIATE`) on startup, checking `PRAGMA user_version` and applying numbered forward SQL migrations idempotently without requiring heavy ORM runtime overhead.

### 10.1 Single-Writer Coordination in .NET 10

Because SQLite WAL allows concurrent readers with a single writer at a time, write transactions in `SqliteIndexRepository` stay short (never awaiting network/Drive I/O inside an open SQLite write transaction).
