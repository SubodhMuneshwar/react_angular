# ☁️ Cloud Storage, Two-Phase Resumable Commit & Staging Specification

This document details the background resumable upload pipeline, commit marker ordering, temp-disk staging safety limits, and crash-safe startup reconciliation with Google Drive.

---

## 1. Commit Marker Ordering

To ensure atomicity across the 3 files belonging to a memory (`thumb.bin`, `media.bin`, `meta.bin`):

1. **Step 1**: The client uploads all chunks via `PUT /api/memories/{id}/blobs/{role}/chunks/{n}` to server temp disk.
2. **Step 2**: The client calls `POST /api/memories/{id}/commit`.
   - The server validates chunk completeness and sizes.
   - The server returns `202 Accepted { status: "Uploading" }` immediately.
3. **Step 3 (Background)**:
   - Upload `thumb.bin` with Google Drive `appProperties { status: "pending" }`.
   - Upload `media.bin` with Google Drive `appProperties { status: "pending" }`.
   - Upload `meta.bin` **LAST** with Google Drive `appProperties { status: "pending" }`.
   - Flip `thumb.bin` and `media.bin` to `appProperties { status: "committed" }`.
   - Flip `meta.bin` to `appProperties { status: "committed" }` **LAST**.
   - Mark the memory as `Committed` in local SQLite index and purge temp-disk staging files.

> **Why `meta.bin` is the Commit Marker**: If a power failure or crash occurs during upload, Drive files without a committed `meta.bin` are easily identified as incomplete during startup reconciliation.

---

## 2. Server Staging Limits & Safety Guardrails

| Metric | Enforced Limit | Behavior on Breach |
| :--- | :--- | :--- |
| **Max Chunk Size** | `8 MiB` | `413 Payload Too Large` |
| **Max `meta.bin` Size** | `64 KiB` | `400 Bad Request (Metadata Oversized)` |
| **Max Concurrent Uploads** | `3` per active session | `429 Too Many Requests` |
| **Total Temp-Disk Allocation** | `5 GB` | `507 Insufficient Storage` |

---

## 3. Crash-Safe Startup Reconciliation & Activity-Based TTL

1. **Activity-Based 2-Hour TTL**:
   - The 2-hour TTL for pending uploads is measured from the **last chunk activity timestamp**, not creation time. Large files on slow mobile connections are never prematurely deleted as long as chunks are actively arriving.
2. **Server Restart Reconciliation**:
   - On server startup, the background daemon queries Google Drive for files tagged with `appProperties { status: "committed" }`.
   - If a memory has a committed `meta.bin` on Drive but local SQLite still reads `Uploading` (e.g. server crashed right before the DB commit), SQLite is reconciled to `Committed`.
   - Any Drive files tagged with `status: "pending"` where the last activity is older than 2 hours are pruned from Drive.

---

## 4. Google Cloud OAuth 2.0 Configuration Checklist

1. Enable **Google Drive API** in a dedicated Google Cloud project.
2. Configure OAuth Consent Screen as **External** and publish status to **In production** prior to generating tokens.
3. Request only the non-sensitive `https://www.googleapis.com/auth/drive.file` scope.
4. Download the Desktop OAuth client JSON outside the Git working tree (`%USERPROFILE%\.mocuto-vault\client_secret.json` on Windows, `/etc/mocuto-vault/` on Linux VPS with `0600` permissions).

---

## 5. App-Owned Vault Folder Discovery

On startup, the backend queries Drive for `mimeType = 'application/vnd.google-apps.folder' and trashed = false` with `appProperties has { key='vaultRoot' and value='mocuto-v1' }`. If none exists, it creates the folder once and persists its `folderId`.

If multiple folders match `vaultRoot='mocuto-v1'` (for example after manual copying), startup logs a critical configuration error and refuses automatic writes until the operator pins the canonical `VAULT_DRIVE_FOLDER_ID`.

---

## 6. Drive `appProperties` Schema

Google Drive limits each `appProperties` key-value entry to 124 bytes in UTF-8.

| Key | Example Value | Purpose |
| :--- | :--- | :--- |
| `memoryId` | `550e8400-e29b-41d4-a716-446655440000` | Links blob to memory UUID |
| `role` | `thumb` \| `media` \| `meta` | Identifies blob role |
| `status` | `pending` \| `committed` | Two-phase Drive commit state |
| `v` | `1` | Schema version |

---

## 7. Drive Resumable Upload Parameters

* `ResumableUpload.ChunkSize` must be a multiple of `256 KiB` (`262,144` bytes).
* Recommended server setting: `4 MiB` (`4,194,304` bytes) or `8 MiB` per Drive upload request.
* If Google returns `500`, `502`, `503`, `504`, or `429`, resume from the last acknowledged byte range using exponential backoff with jitter.

### 7.1 Exponential Backoff Schedule

| Attempt | Base Delay | Jitter | Max Wait |
| :--- | :--- | :--- | :--- |
| 1 | `500 ms` | `±150 ms` | `650 ms` |
| 2 | `1.5 s` | `±400 ms` | `1.9 s` |
| 3 | `4.0 s` | `±1.0 s` | `5.0 s` |
| 4 | `10.0 s` | `±2.0 s` | `12.0 s` |

---

## 8. Temp-Disk Staging Layout

```text
{TEMP_STAGING_ROOT}/
  └── {memoryId}/
        ├── thumb/
        │     └── 0.part
        ├── meta/
        │     └── 0.part
        └── media/
              ├── 0.part
              ├── 1.part
              └── ...
```

Each incoming `PUT /api/memories/{id}/blobs/{role}/chunks/{n}` writes first to `{n}.part.tmp`, flushes to disk, verifies byte length `<= 4,194,338` bytes, and atomically renames to `{n}.part` so interrupted requests never leave half-written chunk files.

During `POST /api/memories/{id}/commit`, the server checks that chunks `0 .. expectedCount - 1` all exist with zero gaps, verifies Chunk `0` starts with magic `MV01`, and rejects the commit with `400 Bad Request` if any index is missing.

When uploading to Google Drive, a read-only `ConcatenatedChunkStream` reads `{0.part, 1.part, ...}` sequentially from disk so a 180 MB video does not require duplicating another 180 MB merged file on temp disk.

---

## 9. Ciphertext Range Downloads

`GET /api/memories/{id}/blobs/media` accepts standard `Range: bytes=start-end` headers and forwards the byte range to Google Drive's media download request, returning `206 Partial Content` with `Accept-Ranges: bytes` and `Content-Range`.

### 9.1 Encrypted Thumbnail Disk Cache

* Cached under `{DATA_ROOT}/cache/thumbs/{memoryId}_{version}.bin`.
* Bounded by a configurable max size (default `512 MB`) with LRU eviction based on last-access timestamp.
* Contains strictly `MV01` ciphertext—never decrypted bytes.

---

## 10. Two-Step Deletion & Trash Retention

* `DELETE /api/memories/{id}` marks the SQLite record `DeletedAt = UtcNow` and sets `Trashed = true` on all 3 Drive blobs.
* A daily background job permanently deletes Drive blobs whose `DeletedAt` is older than `30 days` (configurable via `TRASH_RETENTION_DAYS`).

---

## 11. Versioned `vault.json` Updates

Whenever credentials rotate via `PUT /api/vault/credentials`, the server copies the existing `vault.json` on Drive to `vault.v{previousVersion}.json` before uploading the updated `vault.json`, preserving rollback history if a rotation is interrupted.

Debounced SQLite snapshots (`index-snapshot-{timestamp}.sqlite`) created via `VACUUM INTO` retain the most recent `10` snapshots in Drive and move older snapshots to Drive Trash automatically.

---

## 12. Step 2 Spike Hygiene

After the Step 2 console spike verifies all 9 Drive API acceptance checks, remove temporary 20 MB spike test blobs from Drive Trash so the production vault folder starts clean.
