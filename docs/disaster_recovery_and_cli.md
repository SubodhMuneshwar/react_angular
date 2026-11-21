# 🛡️ Standalone Decrypt CLI & Disaster Recovery Specification

This document defines the operation of the standalone offline .NET Decrypt CLI and the "Wipe the Server and Restore from Drive" disaster recovery drill.

---

## 1. Standalone Offline Decrypt CLI (`tools/decrypt-vault/`)

The standalone Decrypt CLI guarantees that users can recover their entire photo and video library even if the web server permanently ceases to exist.

### Prerequisites
1. A local copy or sync of the Google Drive vault folder containing:
   - `vault.json`
   - All `{memoryId}_thumb.bin`, `{memoryId}_media.bin`, and `{memoryId}_meta.bin` files.
2. The user's secret Passphrase OR the 256-bit Base32 Recovery Key.

### Execution Command
```bash
dotnet run --project tools/decrypt-vault -- --vault-dir ./drive-backup/ --out ./decrypted-memories/
```

### Decryption Pipeline
1. Parses `vault.json` to extract `salt`, `kdfParams`, and `wrappedDek`.
2. Prompts user for Passphrase (or Recovery Key) and derives `K_kek` using `PBKDF2-SHA256` (600,000 iterations).
3. Unwraps the `DEK` via `AES-256-GCM` using `AAD = "wrapped-dek-v1:primary"`.
4. Derives `K_canary = HKDF(DEK, "vault-canary-v1")` and verifies canary integrity.
5. For each `{memoryId}`:
   - Derives `K_meta` and decrypts `meta.bin` to extract title, story, author, date, and original file MIME type.
   - Derives `K_media` and decrypts `media.bin` chunk by chunk, verifying RFC 4122 UUID AAD on each slice.
   - Saves clean, unencrypted output to:  
     `./decrypted-memories/{date}_{title}/{media.jpg}`.

---

## 2. Disaster Recovery Drill: "Wipe Server & Restore from Drive"

This drill proves that the local server and SQLite index are disposable caches, and Google Drive remains the true source of truth.

### The Drill Scenario
1. Stop the backend server.
2. Completely delete the local SQLite database (`vault.db`, `vault.db-wal`, `vault.db-shm`) and thumbnail cache.
3. Run the automated rebuild command:
   ```bash
   dotnet run --project backend -- --rebuild-index
   ```
4. **Verification Checks**:
   - `vault.json` is re-downloaded from Google Drive and credentials table is re-seeded.
   - All memories tagged `appProperties { status: "committed" }` are scanned.
   - Each `meta.bin` is downloaded and its encrypted payload is cached into the fresh SQLite index.
   - The web app is restarted, unlocked with the passphrase, and all memories load with zero data loss.

---

## 3. Offline Recovery Kit Contents

Both users should store a copy of the Offline Recovery Kit in a password manager or printed safe:

1. The 52-character grouped Base32 **256-bit Recovery Key**.
2. A downloaded copy of `vault.json` (updated after initial setup).
3. Instructions for running `tools/decrypt-vault` against a Google Takeout or synced Drive folder.

> [!NOTE]
> In the Recovery Kit, only the **Passphrase** and **256-bit Recovery Key** are secret. `vault.json` holds public salts, KDF parameters, wrapped DEKs, and auth hashes, though keeping them together simplifies offline recovery.

---

## 4. Decrypt CLI Flags & Options

| Flag | Required | Description |
| :--- | :--- | :--- |
| `--vault-dir <path>` | Yes | Path to local folder containing `vault.json` and `*.bin` blobs |
| `--out <path>` | Yes (unless `--verify-only`) | Destination folder for decrypted memories |
| `--verify-only` | No | Verifies canary, headers, and every chunk's GCM tag without writing plaintext files |
| `--recovery` | No | Prompts for the Base32 Recovery Key instead of the passphrase |

### 4.1 Zero Secret Leakage in Shell History

The CLI never accepts passphrases or recovery keys as command-line arguments (which leak via `ps` and `.bash_history` / PowerShell history). It reads secrets interactively from stdin with echo disabled.

### 4.2 Exported File & Path Sanitization

Because `title` comes from decrypted JSON, the CLI strips path-traversal sequences (`..`, `/`, `\`, `:`), control characters, and Windows reserved names (`CON`, `NUL`, `AUX`) before creating `{yyyy-MM-dd}_{safeTitle}/` output directories.

### 4.3 CLI Exit Codes

* `0`: All memories verified and exported cleanly.
* `1`: Invalid CLI arguments or missing `vault.json`.
* `2`: Passphrase or Recovery Key failed canary verification.
* `3`: One or more memory blobs failed `MV01` header or `AES-GCM` tag authentication.

---

## 5. Operational Runbook: Rotating Google OAuth Credentials

If the VPS environment secrets ever need rotation:

1. Revoke the old refresh token in Google Account -> Security -> Third-party apps, or rotate the client secret in Google Cloud Console *(keep the **same OAuth Client ID** so `drive.file` access to app-created files is preserved!)*.
2. **Critical `drive.file` Rule**: Never delete the OAuth Client ID itself! Under `drive.file`, permissions are bound to the numeric Google Cloud Project / Client ID that created the folder and blobs. Rotating the client *secret* or *refresh token* on the existing Client ID preserves full file access.

---

## 6. Protecting Against Google Account Lockout

Once per quarter, sync or download the `/Encrypted_Vault/` folder from Google Drive onto an external drive or secondary cloud bucket, then run `decrypt-vault --verify-only` to confirm every ciphertext chunk is intact.

---

## 7. `rebuild-index` Edge Cases

* **Missing `meta.bin`**: Logged as an incomplete/uncommitted upload and skipped (not exposed in gallery).
* **Missing `thumb.bin` with valid `meta.bin` + `media.bin`**: Indexed with `HasThumb = false` so the client can still view the memory and regenerate a thumbnail.
* **Duplicate committed role blobs for same `memoryId`**: `rebuild-index` selects the blob whose Drive `modifiedTime` matches the latest committed `meta.bin` generation and logs a warning for manual inspection.

---

## 8. Step 6 Disaster Recovery Drill Scorecard

| Check | Expected Outcome |
| :--- | :--- |
| Delete `vault.db*` & thumb cache | Server starts cleanly in `--rebuild-index` mode |
| Restore `vault.json` | Passphrase and Recovery Key hashes match prior state |
| Scan committed memories | Count and total bytes match pre-wipe `/api/stats` |
| Unlock in browser | Titles, thumbnails, full videos, and voice notes decrypt identically |

---

## 9. Full Vault Re-Key Procedure (Compromised Passphrase + Ciphertext)

If an old passphrase ever leaks publicly alongside a copy of old ciphertexts, use the client-driven **Full Re-Key** tool: it generates a fresh `DEK`, downloads and decrypts each memory in the worker, re-encrypts with new `MV01` prefixes, uploads new blobs, and purges old Drive revisions.

For routine passphrase changes where no breach occurred, standard credential rotation (`PUT /api/vault/credentials`) only re-wraps the existing `DEK` and completes in a single atomic request.
