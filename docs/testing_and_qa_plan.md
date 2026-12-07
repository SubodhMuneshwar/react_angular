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
