# 🧪 Testing, Cryptographic Vectors & QA Plan

Verification strategy covering the Google Drive console spike, Web Crypto Vitest suite, cross-runtime `.NET 10` CLI parity, and device media checks.

---

## 1. Step 2: Google Drive Spike Matrix

| # | Test Case | Pass Condition |
| :--- | :--- | :--- |
| 1 | App folder creation | Creates folder with `vaultRoot=mocuto-v1` once |
| 2 | Restart folder lookup | Reuses same `folderId`, zero duplicates |
| 3 | 20 MB resumable upload | Uploads with `N * 256 KiB` chunks; SHA-256 matches |
| 4 | Byte-range download | `Range: bytes=1024-2047` returns exact 1,024 slice |
| 5 | `appProperties` lifecycle | Query, flip `pending` -> `committed`, and Trash filter pass |

---

## 2. Step 3: Vitest Crypto Positive Round-Trips

* **0-byte payload**: Produces 34-byte `MV01` output (`chunkIndex=0`, `isFinal=1`) and decrypts back to 0 bytes.
* **1-byte payload**: Produces 35-byte `MV01` output and round-trips.
* **Exact `4 MiB` (`4,194,304 B`)**: Single chunk (`4,194,338 B`) with `isFinal=1`.
* **`4 MiB + 1 B` (`4,194,305 B`)**: Two chunks (`isFinal=0` then `isFinal=1`, `4,194,355 B` total).
* **`50 MiB` payload**: 13 chunks streamed sequentially without holding full file in one buffer.

---

## 3. Step 3: Mandatory Negative / Tamper Tests (All Must Reject)

1. Single flipped bit in ciphertext body or 16-byte GCM tag.
2. Single flipped bit in `FileNoncePrefix` or `ChunkSize` header.
3. Swapped Chunk `0` and Chunk `1` payloads.
4. Truncated multi-chunk stream missing the final `isFinal=1` chunk.
5. Extra bytes appended after the `isFinal=1` chunk.
6. Valid `thumb.bin` decrypted under `role = media` or a different `memoryId` UUID.
7. Wrong passphrase and wrong Base32 Recovery Key.

---

## 4. Key Hierarchy & Rotation Tests

* Assert `dekCryptoKey.extractable === false` and verify `crypto.subtle.exportKey('raw', dekCryptoKey)` throws `InvalidAccessError`.
* Rotate passphrase -> verify previously encrypted blobs still decrypt cleanly under the newly unwrapped `DEK`.
* Recover via 256-bit Base32 Recovery Key -> unwrap `DEK`, set new passphrase, verify canary and old blobs.

---

## 5. Step 3.5: Cross-Runtime Fixture Verification (Browser <-> .NET 10)

Vitest writes deterministic encrypted fixture files (`vault.json`, `0b.bin`, `1b.bin`, `4mib_plus_1.bin`, `meta.bin`) for UUID `550e8400-e29b-41d4-a716-446655440000`, and `dotnet test` / `tools/decrypt-vault --verify-only` decrypts them and asserts exact SHA-256 plaintext parity.

---

## 6. Step 4: Backend Integration Tests

* `POST /api/vault/init` rejects missing/wrong `X-Setup-Token` (`401`) and rejects second init call (`409`).
* Concurrent `PUT /api/memories/{id}` with stale `If-Match` returns `409 Conflict`.
* Partial chunk upload + resume query (`GET .../chunks`) + remaining chunks + commit succeeds.
* Simulated restart with `status='committed'` on Drive reconciles SQLite from `Uploading` to `Committed`.

---

## 7. Cross-Browser & Mobile Device QA

| Flow | Desktop Chromium / Firefox | iOS Safari / Android Chrome |
| :--- | :--- | :--- |
| Unlock & Web Worker HKDF | Verify unlock & 15-min lock | Verify lock on screen sleep |
| Photo + `.heic` upload | Verify JPEG output & EXIF orientation | Verify camera roll `.heic` upload |
| Voice note record & play | Record & play back | Verify cross-device playback |
| 150 MB video upload | Test chunk progress & pause/resume | Verify Blob playback memory headroom |

---

## 8. Memory Leak Check

Open 25 lightbox photos/videos in sequence, close each, and inspect `chrome://blob-internals` (or Performance Memory tab) to confirm `URL.revokeObjectURL` leaves zero leaked media blobs after unmount and zero retained buffers after auto-lock.

---

## 9. Secret-Hygiene Verification Commands

Run before every commit during Steps 2–6:

```powershell
git status -s
git ls-files | Select-String "secret|token|\.db|\.env"
```

### 9.1 Fast Suite Runtime Target

Keep default `vitest run` execution under 10 seconds by running the 50 MiB streaming test in deterministic 4 MiB buffer slices without disk temp writes.
