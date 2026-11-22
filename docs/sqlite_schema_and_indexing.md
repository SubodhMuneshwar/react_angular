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
