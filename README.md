# 💙 GoBlu — Private End-to-End Encrypted Memory Vault

A private, zero-knowledge memory vault built with **React 19** and **.NET 10 Web API**, where photos, videos, voice notes, and stories are encrypted chunk-by-chunk inside the browser using the native **Web Crypto API (`AES-256-GCM`)** before being stored in **5 TB Google Drive**.

---

## 🗺️ Workspace Structure

```text
GoBlu/
├── react/        # Frontend: React 19.3.1 + Vite 8.3.5 + Web Crypto Worker
├── backend/      # Backend API: .NET 10 ASP.NET Core Web API + SQLite (WAL)
├── tools/        # Standalone Offline .NET Decrypt CLI (Step 3.5)
├── docs/         # Cryptographic, database, API, and deployment specifications
└── .agents/      # Antigravity workspace skills & MCP guardrails
```

---

## 🛠️ Technology Stack

| Layer | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| **Frontend** | React + Vite + ESLint | `19.3.1` / `8.3.5` / `10.13.0` | UI gallery, upload modal, dedicated Web Crypto Worker |
| **Backend API** | .NET / ASP.NET Core | `net10.0` (`10.0.402`) | Auth sessions, chunk staging, Drive resumable sync |
| **Local Index** | SQLite | `WAL Mode` | Ciphertext metadata cache & two-phase upload state machine |
| **Encryption** | Web Crypto API | `PBKDF2` + `HKDF` + `AES-256-GCM` | Zero-knowledge `MV01` (`4 MiB` chunked) client-side E2EE |
| **Cloud Storage** | Google Drive API | `v3` (`drive.file` scope) | App-owned 5 TB vault folder (`vault.json` + `*.bin`) |

---

## 🔒 Zero-Knowledge Security Summary

1. **On-Device Key Hierarchy**: `Passphrase -> PBKDF2-SHA256 (600,000 iterations) -> HKDF-SHA256 -> K_kek & K_auth`. `K_kek` unwraps a non-extractable 256-bit `DEK` inside a dedicated browser Web Worker.
2. **Authenticated Chunked Wire Format (`MV01`)**: Every thumbnail, media file, and metadata sidecar is encrypted in `4 MiB` chunks with a 23-byte `AAD` (`formatVersion | memoryId | role | chunkIndex | isFinal`) that blocks tampering, swapping, reordering, and truncation.
3. **Blind Server & Cloud**: Neither the `.NET 10` backend nor Google Drive ever receives plaintext media, passphrases, or encryption keys.

---

## 🧪 Local Development & Verification

```powershell
# Frontend (React 19 + Vite 8)
npm.cmd --prefix react run dev
npm.cmd --prefix react run lint
npm.cmd --prefix react run build

# Backend (.NET 10 Web API — created in Step 4)
dotnet build backend
dotnet test backend
```

---

## 🎯 6-Step Build Roadmap

- [x] **Step 1 — Architecture & Cryptographic Spec**: Finalized [ARCHITECTURE.md](ARCHITECTURE.md) and `@docs/` specifications.
- [ ] **Step 2 — Google Drive OAuth Console Spike**: Verify app-owned folder discovery, 20 MB resumable upload, `Range` download, `appProperties`, Trash filter, and refresh token persistence.
- [ ] **Step 3 — Web Crypto Module & Vitest**: Implement key hierarchy, recovery key, and `MV01` chunking with full positive/tamper test suite.
- [ ] **Step 3.5 — Standalone .NET Decrypt CLI**: Verify Vitest-to-.NET RFC 4122 big-endian UUID & `MV01` wire parity.
- [ ] **Step 4 — .NET 10 Backend & SQLite WAL**: Build `/api/vault/*` (`FixedTimeEquals`), chunk staging, background Drive commit, and `--rebuild-index`.
- [ ] **Step 5 — React 19 UI & Web Worker**: Build Lock Screen, lazy `IntersectionObserver` gallery, `.heic` ➔ `JPEG`, voice notes, and 15-min auto-lock.
- [ ] **Step 6 — Hardening, DR Drill & VPS Deploy**: Security headers/CSP verification, wipe-and-restore drill, and Caddy Linux VPS deployment.

---

## 📚 Detailed Specifications (`@docs/`)

* [Documentation Index](docs/INDEX.md)
* [Full Architecture & Threat Model](ARCHITECTURE.md)
* [MV01 Wire Format & Test Vectors](docs/wire_format_spec.md)
* [Cloud Storage & Resumable Commit](docs/storage_and_resumability.md)
* [SQLite (WAL) Schema & Indexing](docs/sqlite_schema_and_indexing.md)
* [REST API Reference](docs/api_reference.md)
* [Frontend Crypto Worker & Media Pipeline](docs/frontend_worker_and_media.md)
* [Security Headers & VPS Deployment](docs/security_headers_and_vps_deploy.md)
* [Standalone Decrypt CLI & Disaster Recovery](docs/disaster_recovery_and_cli.md)
* [Testing & QA Plan](docs/testing_and_qa_plan.md)
