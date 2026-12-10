# Timeline: Moments with My Best Friend

A hands-on, full-stack journey from **Beginner to Advanced**, comparing **React** and **Angular** powered by a **.NET 10 Web API** backend.

---

## 🗺️ Architectural Plan

```
react_angular/
├── react/        # Frontend (Primary): React 19 + Vite
├── backend/      # Backend API: .NET 10 ASP.NET Core Web API
├── angular/      # Frontend (Phase 2): Angular 22
├── docs/         # Architectural guides & documentation
└── .agents/      # Antigravity skills & MCP configuration
```

---

## 🛠️ Technology Stack

| Layer | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| **Frontend** | React + Vite | `19.3.1` / `8.3.5` | Reactive UI, custom hooks, client-side E2EE |
| **Backend API** | .NET / ASP.NET Core | `net10.0` (`10.0.402`) | REST controllers, DTO validation, storage proxy |
| **Encryption** | Web Crypto API | `AES-256-GCM` | Browser-side zero-knowledge media encryption |
| **Cloud Storage** | Google Drive API | `v3` (`5 TB Plan`) | Encrypted binary blob storage (`IStorageProvider`) |

---

## 🔒 End-to-End Encryption (E2EE) Security Boundary

1. **On-Device Key Derivation**: Master keys are derived locally in the browser using `PBKDF2` / `AES-256-GCM` and never leave the client device.
2. **Ciphertext-Only Transmission**: Photos, videos, audio notes, and documents are encrypted into binary ciphertext blobs (`*.bin`) + Initialization Vectors (`IV`) before upload.
3. **Zero-Knowledge Cloud Storage**: Neither the `.NET 10` backend nor Google Drive ever receives plaintext media or raw cryptographic keys.

---

## 🧪 Local Development & Verification

```powershell
# Frontend (React 19 + Vite 8)
npm.cmd --prefix react run dev
npm.cmd --prefix react run lint
npm.cmd --prefix react run build

# Backend (.NET 10 Web API)
dotnet build backend
dotnet run --project backend
```

---

## 🎯 Implementation Roadmap

- [x] **Workspace & Guardrails**: Configure `GEMINI.md`, `.gitignore` secret filters, and `scaffold-vertical-slice` skill.
- [x] **Frontend Initialization**: Scaffold React `19.3.1` + Vite `8.3.5` + ESLint `10.13.0`.
- [x] **Cryptographic Architecture & Specification**: Document [ARCHITECTURE.md](ARCHITECTURE.md), [Wire Format Spec](docs/wire_format_spec.md), and [Storage Resumability](docs/storage_and_resumability.md).
- [ ] **Step 2 — Google Drive OAuth Spike**: Prove app-owned folder creation, 20 MB resumable upload, range download, appProperties tagging, and refresh token persistence.
- [ ] **Step 3 — Web Crypto Module & Vitest**: Implement `PBKDF2`, `HKDF`, and `AES-256-GCM` chunking with full test vector suite.
- [ ] **Step 3.5 — Standalone .NET Decrypt CLI**: Cross-implementation test proving RFC 4122 UUID endianness and AAD parity.
- [ ] **Step 4 — .NET 10 Backend & SQLite WAL**: Build two-phase upload staging, `vault.json` Drive sync, and index reconstruction.
- [ ] **Step 5 — React 19 UI & Web Worker**: Build Lock Screen, gallery, voice recorder, and 15-minute worker auto-lock.
- [ ] **Step 6 — Hardening & VPS Deployment**: Disaster recovery drill ("Wipe server & restore from Drive") and Caddy deployment.

---

## 🧪 Step 2 Console Spike: 9 Acceptance Criteria

1. Creates an app-owned vault folder on Google Drive.
2. Re-finds the existing folder on subsequent runs without duplicates.
3. Resumable upload of a ~20 MB test binary blob (using 256 KiB chunk multiples).
4. `Range` download of arbitrary byte ranges (e.g., bytes 1024..2047) matching original bytes.
5. Query files by Google Drive `appProperties`.
6. Flip an `appProperties` value (`status: "pending"` ➔ `"committed"`).
7. Move a test file to Drive Trash and verify it disappears from `trashed = false` queries.
8. Persist refresh token in `%AppData%` so program restarts require zero browser prompts.
9. Verify zero secrets or tokens are tracked in git repository.

---

## 🐉 Branding Candidates (Dragon Ball Inspired)

| Name | Inspiration |
| :--- | :--- |
| **Mocuto Rosé** | Fusion of our nicknames (Motyaa + Cutoo) with Goku Black's Super Saiyan Rosé |
| **Mocuto Chamber** | Our own private Hyperbolic Time Chamber |
| **Rosé Ring** | Goku Black's Time Ring used to cross into another timeline |
| **TimeNest** | The Xenoverse sanctuary where every timeline and memory is guarded |
| **Zero Timeline** | Zero outsiders — only the two of us can see what's inside |

---

## ⚖️ Frontend Framework Evaluation (React 19 vs Angular 22)

| Criterion | React 19 + Vite 8 | Angular 22 |
| :--- | :--- | :--- |
| **Web Crypto + Blob URL handling** | Hooks with `useEffect` cleanup | RxJS/Signals + `DomSanitizer` |
| **Media-rich UI ecosystem** | Large (icons, animation, dropzones) | Enterprise/form focused |
| **Build speed** | ~250 ms production build | Heavier CLI pipeline |
| **Similarity to C# / .NET** | Functional JS/JSX | Classes, decorators, DI |

> Status: React 19 is the primary frontend; Angular remains an optional Phase 2 study track.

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

---
*Building step-by-step from scratch.*
