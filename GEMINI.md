# GEMINI.md: Workspace Rules & Architecture Guide

Welcome to the **Timeline** repository. This document defines the architectural invariants, directory mapping, coding standards, and verification protocols for pair-programming and autonomous agent operations in this workspace.

---

## 🛠️ Detected Technology Stack & Versions

| Layer | Technology | Exact Version | Key Responsibilities |
|---|---|---|---|
| **Frontend (Primary)** | **React** | `19.3.1` | User interface, client-side encryption, reactive state |
| **Tooling & Linter** | **Vite / ESLint** | `vite@8.3.5`, `eslint@10.13.0` | Development server, bundling, ESLint hooks rules |
| **Backend API** | **.NET / C#** | `net10.0` (SDK `10.0.402`) | ASP.NET Core Web API, chunk staging, Drive sync |
| **Working Index** | **SQLite** | `WAL Mode` | Local ciphertext metadata cache & upload state machine |
| **API Documentation** | **OpenAPI / Swagger** | `Microsoft.AspNetCore.OpenApi 10.x` | Native endpoint documentation |
| **Frontend (Optional)** | **Angular** | `22.2.x` | Optional Phase 2 comparison track |
| **Security & Privacy** | **Web Crypto API** | Native (`PBKDF2` + `HKDF` + `AES-256-GCM`) | Dedicated Web Worker E2EE (`MV01` `4 MiB` chunks) |
| **Storage Provider** | **Google Drive API** | v3 (`drive.file` scope) | App-owned 5 TB vault folder (`vault.json` + `*.bin`) |

> **Authoritative Specs**: Always consult `@root/ARCHITECTURE.md` and `@docs/INDEX.md` (`@docs/wire_format_spec.md`, `@docs/storage_and_resumability.md`, `@docs/sqlite_schema_and_indexing.md`, `@docs/api_reference.md`) before implementing crypto, API, or storage features.

---

## 📁 Core Directory Map

Use canonical workspace-relative `@path` references when discussing or modifying code in these subsystems:

* `@root`: `./` — Workspace root
* `@react/`: `react/` — React 19 frontend application
  * `@react/src/`: Component hierarchy, custom hooks, and styles
  * `@react/src/components/`: UI components (`Header`, `MemoryCard`, `MemoryModal`, etc.)
  * `@react/src/hooks/`: Custom hooks encapsulating state & API logic (`useMemories`, `useDebounce`)
* `@backend/`: `backend/` — .NET 10 ASP.NET Core Web API
  * `@backend/Controllers/`: API route handlers with attribute routing
  * `@backend/Models/`: Domain entities (`Memory.cs`, `FriendshipStats.cs`)
  * `@backend/DTOs/`: Data transfer objects with validation annotations
  * `@backend/Services/`: Business logic, thread safety, and persistence contracts
  * `@backend/Middleware/`: Global exception handling & security middleware
* `@angular/`: `angular/` — Angular 22 frontend (Phase 2)
* `@docs/`: `docs/` — Architectural guides & translation cheatsheets
* `@agents/`: `.agents/` — Custom Antigravity skills & workspace MCP configs

---

## 🔒 Strict Coding Invariants

### 1. End-to-End Encryption (E2EE) Security Boundary
* **Web Crypto Only (In Dedicated Worker)**: Use only native Web Crypto primitives (`PBKDF2-SHA256` at `600,000` iterations -> `HKDF-SHA256` -> non-extractable `DEK` -> per-file `HKDF` keys -> `AES-256-GCM`). No custom crypto or third-party JS crypto libraries.
* **`MV01` Wire Format & RFC 4122 UUIDs**: All `thumb`, `media`, and `meta` blobs use the `4 MiB` chunked `MV01` format (18-byte header in Chunk 0, 23-byte `AAD` with `isFinal`). In .NET 10, always write/parse UUID AAD bytes in RFC 4122 big-endian order (`Guid.TryWriteBytes(span, bigEndian: true)`).
* **Ciphertext-Only Ingestion**: Backend DTOs, SQLite (`WAL`), temp disk staging, and Google Drive **only ever receive and store `MV01` ciphertext blobs, public salts/nonces, and `SHA-256(K_auth)` hashes—never plaintext media, passphrases, or raw cryptographic keys**.
* **Constant-Time Auth & Hardened Sessions**: Compare all credential hashes and setup tokens using `CryptographicOperations.FixedTimeEquals`. Issue `__Host-vault-session` (`HttpOnly; Secure; SameSite=Strict`) cookies and require `X-Vault-CSRF: 1` on mutating routes.

### 2. .NET 10 Backend Invariants
* **Clean Architecture & Separation of Concerns**: Controllers must remain thin. Controllers only handle HTTP status codes, routing, and model state validation. All data I/O and calculations must live in `Services/`.
* **DTO vs Model Separation**: Never bind domain entities (`Models/`) directly to incoming request bodies. Always bind via typed DTOs (`DTOs/`) with validation attributes (`[Required]`, `[MaxLength]`).
* **Async All the Way**: All I/O operations must use asynchronous signatures (`async Task<T>`) and support cancellation tokens where applicable.
* **JSON Serialization**: Enforce `JsonNamingPolicy.CamelCase` in `Program.cs` so C# PascalCase properties map seamlessly to frontend camelCase expectations.
* **Thread Safety**: File-based and in-memory persistence stores must be guarded by synchronization primitives (e.g., `SemaphoreSlim`).

### 3. React 19 Frontend Invariants
* **Functional Components & Explicit Props**: All components are pure functional components. Props must be explicitly destructured and typed.
* **Rules of Hooks**: Strict compliance with `eslint-plugin-react-hooks`. Never call hooks inside loops, conditions, or nested functions. All variables used inside `useEffect` must be declared in its dependency array or encapsulated in custom hooks.
* **Separation of Logic & UI**: Do not embed raw `fetch()` calls or complex state logic inside UI components. Extract reusable state operations into custom hooks (`@react/src/hooks/`).
* **State Immutability**: Never mutate state directly (e.g. `array.push()`). Always create new references (`[...prev, item]`, `prev.map(...)`, `prev.filter(...)`).
* **Controlled Inputs**: All input fields in forms must be controlled via React state (`value` + `onChange`).

### 4. Secrets & Environment Handling
* **No Hardcoded Secrets**: Passwords, tokens, API keys, and connection strings must use environment variables (`${ENV_VAR}`) or `.env` files (which must be git-ignored).

---

## 🧪 Verification Protocol

Before committing or completing any task, execute the corresponding verification steps:

### Backend (.NET 10)
```powershell
# 1. Build backend with zero warnings/errors
dotnet build backend

# 2. Run automated tests (when test project is present)
dotnet test backend

# 3. Test API Health Endpoint
Invoke-RestMethod -Uri "http://localhost:5000/api/health"
```

### Frontend (React 19)
```powershell
# 1. Run ESLint checks (ensures React Hooks rules and syntax compliance)
npm.cmd --prefix react run lint

# 2. Verify production bundle build
npm.cmd --prefix react run build
```
