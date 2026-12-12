# 💙 GoBlu — Project Architecture & Cryptographic Specification

> **In One Sentence**: **GoBlu** is a private, two-person end-to-end encrypted memory vault for **Motyaa & Cutoo**—where photos, videos, voice notes, and stories are encrypted chunk-by-chunk inside the browser using the native **Web Crypto API** before being stored in your **5 TB Google Drive**.

---

## 🧭 Table of Contents
1. [The Core Idea (In Simple Words)](#-1-the-core-idea-in-simple-words)
2. [Verified Technology Stack & Versions](#-2-verified-technology-stack--versions)
3. [The 3 Security Zones (Architecture Diagram)](#-3-the-3-security-zones-architecture-diagram)
4. [Key Hierarchy & Passphrase Recovery (`PBKDF2` + `HKDF` + `DEK`)](#-4-key-hierarchy--passphrase-recovery-pbkdf2--hkdf--dek)
5. [Vault Setup, Canary Check & Session Authentication](#-5-vault-setup-canary-check--session-authentication)
6. [Exact Wire Format Specification & Nonce Layout (`MV01`)](#-6-exact-wire-format-specification--nonce-layout-mv01)
7. [Upload & Download Transport Flows (Resumable Two-Phase Commit)](#-7-upload--download-transport-flows-resumable-two-phase-commit)
8. [Google Drive & SQLite Index Durability (`vault.json` Source-of-Truth)](#-8-google-drive--sqlite-index-durability-vaultjson-source-of-truth)
9. [Frontend & Media Architecture (`@react/`)](#-9-frontend--media-architecture-react)
10. [REST API Contract](#-10-rest-api-contract)
11. [Security Headers, Supply Chain & Standalone Offline CLI](#-11-security-headers-supply-chain--standalone-offline-cli)
12. [Threat Model & Security Boundaries](#-12-threat-model--security-boundaries)
13. [Hosting Requirements & Selected Option](#-13-hosting-requirements--selected-option)
14. [6-Step Engineering Roadmap](#-14-6-step-engineering-roadmap)

---

## 💡 1. The Core Idea (In Simple Words)

Think of **Google Drive (5 TB)** as a massive storage warehouse and **your browser** as a private vault room where only **Motyaa & Cutoo** hold the physical keys:

* **Zero Custom Crypto**: We use **only** native browser **Web Crypto API** primitives (`PBKDF2`, `HKDF`, `AES-256-GCM`, and `crypto.getRandomValues`). No third-party JavaScript crypto libraries are used.
* **Everything Is Encrypted Before Leaving Your Device**: Every photo, video, voice note, thumbnail (`thumb`), and text story (`meta`) is formatted into authenticated `4 MiB` chunks inside a browser Web Worker before being uploaded.
* **The Server & Google Are Blind**: The `.NET 10` backend and Google Drive never see your passphrase, your encryption keys, your captions, or your readable media.

> [!IMPORTANT]
> **Strict Security Rule**: Keys, passphrases, session tokens, and plaintext data are **never** logged or persisted by the backend. All server-side credential hash comparisons use `CryptographicOperations.FixedTimeEquals` to prevent timing attacks.

---

## 🛠️ 2. Verified Technology Stack & Versions

```mermaid
flowchart LR
    subgraph Client["🎨 Browser (Single Origin)"]
        R["React 19.3.1 + Vite 8.3.5"]
        WW["Dedicated Crypto Web Worker"]
        WC["Web Crypto API (PBKDF2 / HKDF / AES-256-GCM)"]
        R <--> WW <--> WC
    end

    subgraph Server["⚙️ .NET 10 Web API (SDK 10.0.402)"]
        STATIC["Serves React from wwwroot"]
        API["Chunk Staging & Auth Endpoints"]
        SQL["SQLite (WAL Mode) Working Index"]
        API <--> SQL
    end

    subgraph Cloud["☁️ Google Drive (5 TB Plan)"]
        DRV["App-Owned Vault Folder (drive.file)"]
    end

    Client <-->|"HTTPS (__Host- Cookie + Chunk Streams)"| Server
    Server <-->|"Resumable Upload / Range Stream"| Cloud
```

| Layer | Technology | Verified Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Frontend UI** | **React** | `19.3.1` | Gallery UI, upload modal, voice recorder, lock screen |
| **Bundler & Test** | **Vite / Vitest** | `8.3.5` | Production bundling into `.NET wwwroot` and crypto unit tests |
| **Linter** | **ESLint** | `10.13.0` | Static code analysis and React Hooks rules |
| **Browser Crypto** | **Web Crypto API** | Native (`crypto.subtle`) | `PBKDF2-SHA256`, `HKDF-SHA256`, `AES-256-GCM` |
| **Backend Runtime** | **.NET SDK** | `10.0.402` (`net10.0`) | Serves SPA, authenticates sessions, stages chunks to Drive |
| **Working Index** | **SQLite** | `WAL Mode` | Fast local metadata cache & two-phase upload state machine |
| **Cloud Storage** | **Google Drive API** | `v3` (`drive.file` scope) | Durable source-of-truth storage for encrypted `.bin` blobs |

---

## 🏰 3. The 3 Security Zones (Architecture Diagram)

```mermaid
flowchart TB
    subgraph Zone1["🟢 ZONE 1: TRUSTED CLIENT BOUNDARY (Browser + Web Worker)"]
        direction TB
        U["👫 Motyaa / Cutoo"]
        PASS["🗣️ Passphrase (5-6 Random Words) OR Recovery Key"]
        KDF["🌀 PBKDF2-SHA256 (600,000 Iterations) + HKDF-SHA256"]
        DEK["🔑 Master DEK (Imported as Non-Extractable HKDF CryptoKey in RAM)"]
        FILEKEY["🗝️ Per-File Keys: HKDF(DEK, 'file:{memoryId}:{role}')"]
        CHUNK["📦 4 MiB Chunk Encryptor (AES-256-GCM + AAD)"]

        U --> PASS --> KDF --> DEK --> FILEKEY --> CHUNK
    end

    subgraph Zone2["🟡 ZONE 2: SEMI-TRUSTED SERVER BOUNDARY (.NET 10 + SQLite WAL)"]
        direction TB
        AUTH["🛡️ Session Auth (__Host- Cookie + X-Vault-CSRF Header)"]
        STAGE["💿 Temp Disk Chunk Staging (PUT .../chunks/{n})"]
        DB["🗄️ SQLite WAL Index (Ciphertext, Cached Meta & Credential Hashes)"]
        GSDK["🔌 Google Drive v3 Resumable Uploader"]

        AUTH --> STAGE --> GSDK
        AUTH --> DB
    end

    subgraph Zone3["🔴 ZONE 3: UNTRUSTED CLOUD BOUNDARY (5 TB Google Drive)"]
        direction TB
        VFOLDER["📁 App-Owned Vault Folder (drive.file)"]
        VRECORD["📄 vault.json (Salt, KDF Params, Wrapped DEKs, Canary)"]
        BLOBS["📦 {memoryId}_thumb.bin | {memoryId}_media.bin | {memoryId}_meta.bin"]
        SNAP["📸 SQLite Index Snapshots (Last N Versions)"]

        VFOLDER --> VRECORD & BLOBS & SNAP
    end

    CHUNK ==>|"HTTPS: Encrypted 4 MiB Chunks"| AUTH
    GSDK ==>|"Google Drive API v3"| VFOLDER
```

---

## 🔑 4. Key Hierarchy & Passphrase Recovery (`PBKDF2` + `HKDF` + `DEK`)

### 4.1 How Keys Are Derived & Web Crypto Semantics
In Web Crypto, a key used as the base input for `crypto.subtle.deriveKey()` using `HKDF` must be imported specifically with `{ name: "HKDF" }`.

```mermaid
flowchart TD
    PASS["🗣️ User Passphrase (5-6 Random Words)"]
    SALT["🧂 Random 16-Byte Salt (Stored in vault.json)"]
    PBK["🌀 PBKDF2-SHA256 (600,000 Iterations)"]
    MASTER["Master Secret"]

    PASS & SALT --> PBK --> MASTER

    MASTER -->|"HKDF-SHA256 (info = 'vault-kek-v1')"| KEK["🔐 K_kek (AES-256-GCM Key)"]
    MASTER -->|"HKDF-SHA256 (info = 'vault-auth-v1')"| AUTH["🪪 K_auth (Login Authentication Key)"]

    KEK -->|"Unwraps AES-256-GCM"| RAWB["Raw 256-bit DEK Bytes (Zeroed out immediately)"]
    RAWB -->|"Import as { name: 'HKDF', extractable: false }"| DEK["💎 Master DEK CryptoKey (Non-Extractable HKDF Input)"]

    DEK -->|"HKDF-SHA256 (info = 'vault-canary-v1')"| KCAN["🐤 Canary Key (AES-256-GCM)"]
    DEK -->|"HKDF-SHA256 (info = 'file:{memoryId}:thumb')"| KT["🖼️ Thumbnail Key (AES-256-GCM)"]
    DEK -->|"HKDF-SHA256 (info = 'file:{memoryId}:media')"| KM["🎬 Media Key (AES-256-GCM)"]
    DEK -->|"HKDF-SHA256 (info = 'file:{memoryId}:meta')"| KMETA["📝 Metadata Key (AES-256-GCM)"]
```

1. **Vault Setup Flow**:
   * The Web Worker generates 256 bits of raw cryptographic entropy via `crypto.getRandomValues(new Uint8Array(32))`.
   * **Single Wrapping Primitive (`AES-256-GCM`)**: The raw DEK is wrapped using `AES-256-GCM` with a 12-byte random nonce and authenticated data (`AAD = "wrapped-dek-v1:primary"`) to produce `wrappedDek`. It is wrapped a second time using `K_kek_r` with `AAD = "wrapped-dek-v1:recovery"` to produce `wrappedDekRecovery`.
   * It imports the raw DEK as a `CryptoKey` with `{ name: "HKDF" }`, `extractable: false`, and usages `["deriveKey"]`.
   * **Memory Hygiene**: The temporary plaintext ArrayBuffer containing raw DEK bytes is explicitly zeroed out (`buffer.fill(0)`) immediately after import.
2. **Unified Canary Derivation (`K_canary`)**:
   * The canary encryption key is derived directly from the DEK: `K_canary = HKDF(DEK, info = "vault-canary-v1")`.
   * Because both the regular passphrase flow and the recovery flow unwrap the exact same `DEK`, **both paths verify the same canary ciphertext** without duplicating keys.
3. **Per-File & Per-Role Key Isolation**:
   Every asset gets a unique AES-256-GCM key derived from the master `DEK`:
   * `info = "file:{memoryId}:thumb"`
   * `info = "file:{memoryId}:media"`
   * `info = "file:{memoryId}:meta"`

### 4.2 Emergency Recovery Key & Passphrase Rotation vs. Full Re-Key

```mermaid
flowchart LR
    REC["🆘 256-Bit Recovery Key (Grouped Base32, Shown Once at Setup)"]
    REC -->|"HKDF (info = 'recovery-kek-v1')"| RKEK["🔐 K_kek_r (AES-256-GCM Key)"]
    REC -->|"HKDF (info = 'recovery-auth-v1')"| RAUTH["🪪 K_auth_r (Server Stores SHA-256 Hash)"]
```

* **Passphrase Rotation (Regular)**: If you want to change your passphrase, you must supply your **current raw `K_auth`** (or `K_auth_r`) in the request body of `PUT /api/vault/credentials`. The server verifies `SHA-256(currentKAuth)` via `CryptographicOperations.FixedTimeEquals` before applying any changes. *(This prevents a compromised session cookie from overwriting key material)*.
  * The browser unwraps the `DEK`, derives a new `K_kek` and `K_auth`, re-wraps the `DEK`, and posts the new `wrappedDek` and `SHA-256(newKAuth)` hash.
  * The server archives the previous vault record as `vault.v{N}.json` and writes the new one to Drive.
  * **Zero media files on Drive need to be re-encrypted.**
* **Passphrase Recovery**: If you forget your passphrase, you enter the 256-bit Base32 Recovery Key. It derives `K_kek_r` (to unwrap the `DEK`) and `K_auth_r` (to authenticate the rotation request with the server via `PUT /api/vault/credentials`), allowing you to set a new passphrase and replace the `K_auth` hash.
* **Full Re-Key (Rare Security Incident)**: If your old passphrase was compromised *and* an attacker obtained a copy of your encrypted Drive blobs, changing the passphrase does not prevent them from decrypting those older blobs with the old `wrappedDek`. A **Full Re-Key** is an explicit, heavy operation that generates a brand new `DEK`, re-encrypts all files from scratch, and replaces all Drive blobs.
* **Permanent Data Loss Rule**: Because this is a zero-knowledge system, **if both the Passphrase and the Recovery Key are lost, all encrypted data in the vault is permanently unrecoverable.**

---

## 🛡️ 5. Vault Setup, Canary Check & Session Authentication

### 5.1 One-Time Authenticated Vault Initialization (`POST /api/vault/init`)
To prevent an attacker from initializing an unconfigured server:
1. `POST /api/vault/init` is **rate-limited** and succeeds **only if no vault record exists yet**.
2. The request **must supply the one-time `VAULT_SETUP_TOKEN`** (configured via server environment variable). The server compares it using `CryptographicOperations.FixedTimeEquals`.
3. The setup token is **never** logged, persisted to disk, or committed to source control. Once initialized, all future calls to `/api/vault/init` are permanently rejected.

### 5.2 Unlocking the Vault & Session Management (`GET /api/vault/canary` -> `POST /api/vault/login`)

```mermaid
stateDiagram-v2
    [*] --> FetchCanary: Open App (Public GET /api/vault/canary)
    FetchCanary --> LockScreen: Receive Salt, KDF Params, Wrapped DEK & Canary
    LockScreen --> DeriveKeys: User Enters Passphrase (or Recovery Key)
    DeriveKeys --> UnwrapAndCheck: PBKDF2 (600k) -> HKDF -> Unwrap DEK -> Derive K_canary -> Decrypt Canary

    state UnwrapAndCheck <<choice>>
    UnwrapAndCheck --> ShowError: Decryption Fails (Wrong Passphrase)
    ShowError --> LockScreen: Display Error & Back Off
    UnwrapAndCheck --> ExchangeSession: Canary Valid! Send K_auth (POST /api/vault/login)
    ExchangeSession --> VaultUnlocked: Server Sets __Host-vault-session Cookie + Issues CSRF Token
    VaultUnlocked --> [*]: Load Timeline & Decrypt In-Memory
```

* **Public, Rate-Limited Canary**: `GET /api/vault/canary` returns `{ formatVersion, kdfParams, salt, wrappedDek, wrappedDekRecovery, canaryCipher, canaryNonce }` without authentication so the client can derive keys locally.
* **Per-IP Rate Limiting**: Rate limiting and exponential backoff on `/api/vault/canary`, `/api/vault/login`, and `/api/vault/init` are enforced **per client IP** (sliding window). This guarantees an external attacker cannot trigger a lockout against legitimate users.
  * *Honest Security Note*: Rate limiting prevents online guessing attacks against your server. It **cannot** prevent an attacker from attempting offline brute-force attacks against a downloaded canary. Protection against offline cracking relies entirely on using a **strong 5–6 random word passphrase** combined with the **600,000 PBKDF2 iterations**.
* **Session Lifecycle**:
  * The session cookie is named `__Host-vault-session` (`HttpOnly; Secure; SameSite=Strict; Path=/`) with a 12-hour sliding lifetime.
  * Mutating requests (`POST`, `PUT`, `DELETE`) require the `X-Vault-CSRF: 1` custom header.
  * The Web Worker retains `K_auth` in memory to perform silent session renewal before expiry.
  * On manual logout or the **15-minute inactivity auto-lock**, `K_auth` and all `CryptoKey` references are zeroed/dropped, the Web Worker is terminated, and a call to `POST /api/vault/logout` clears the session cookie.

---

## 📦 6. Exact Wire Format Specification & Nonce Layout (`MV01`)

Every stored blob (`thumb.bin`, `media.bin`, `meta.bin`) follows an **exact, deterministic binary wire format**.

### 6.1 Binary Header Layout (18 Bytes Total — In Chunk 0 Only)
The 18-byte header exists **only once at the very beginning of Chunk 0** (bytes `0..17` of the file). Subsequent chunks do not repeat the header.

| Byte Offset | Field Name | Type | Description |
| :--- | :--- | :--- | :--- |
| `0..3` (4 bytes) | `Magic` | ASCII `MV01` (`0x4D 0x56 0x30 0x31`) | Identifies Mocuto Vault format version 1 |
| `4` (1 byte) | `FormatVersion` | `uint8` (`0x01`) | Format version identifier |
| `5` (1 byte) | `Role` | `uint8` | `1` = `thumb`, `2` = `media`, `3` = `meta` |
| `6..9` (4 bytes) | `ChunkSize` | `uint32 BE` | Plaintext chunk size. **Must strictly equal `4,194,304` (4 MiB)**. Any other value is rejected. |
| `10..17` (8 bytes) | `FileNoncePrefix` | `byte[8]` | Cryptographically random prefix generated per file |

> **Strict Validation Invariants**:
> 1. If `ChunkSize` is any value other than `4,194,304` (`0x00400000`), the parser **must reject the file**.
> 2. Every single encryption operation—including every edit of metadata (`meta.bin`)—**must generate a fresh, random 8-byte `FileNoncePrefix`**.

### 6.2 Chunk Body Structure (Repeated for Chunk `n = 0 .. N-1`)
Immediately following the 18-byte header in Chunk 0 are the contiguous encrypted chunks:
```text
[Chunk 0: 18-byte Header + Ciphertext (<= 4 MiB) + 16-byte GCM Tag]
[Chunk 1: Ciphertext (<= 4 MiB) + 16-byte GCM Tag]
...
[Chunk N-1: Ciphertext (<= 4 MiB) + 16-byte GCM Tag]
```
* **Single-Chunk Files**: Any file `<= 4 MiB` (all thumbnails, metadata sidecars, and standard photos) consists of the 18-byte header followed by **exactly 1 chunk** (`chunkIndex = 0`, `isFinal = 1`).
* **The 0-Byte File Case**: A 0-byte file (e.g., empty text note) consists of the 18-byte header + 0 bytes of ciphertext + 16-byte GCM tag = **exactly 34 bytes total file size** (`chunkIndex = 0`, `isFinal = 1`).
* **Chunk Nonce (12 Bytes)**:
  `Nonce = FileNoncePrefix (8 bytes) || chunkIndex (uint32 BE, 4 bytes)`
* **Additional Authenticated Data (`AAD`) & RFC 4122 Big-Endian UUID**:
  Every chunk passes structured 23-byte `AAD` into `AES-256-GCM`:
  ```text
  AAD = formatVersion (uint8, 1 B)
      || memoryId (16 B UUID bytes, RFC 4122 Big-Endian / Network Order)
      || role (uint8, 1 B)
      || chunkIndex (uint32 BE, 4 B)
      || isFinal (uint8, 1 B: 0x00 or 0x01)
  ```
  > [!IMPORTANT]
  > **UUID Byte-Order Invariant**: The 16-byte `memoryId` must strictly follow **RFC 4122 big-endian byte order**. (In browser JavaScript, standard string parsing produces big-endian bytes; in .NET, `Guid.ToByteArray()` produces legacy mixed-endian bytes, so .NET code **must use `Guid.TryWriteBytes(span, bigEndian: true)`** to ensure bit-for-bit compatibility with Web Crypto).

```mermaid
flowchart LR
    subgraph Chunk0["📦 Chunk 0 (First Chunk Only)"]
        H["18-Byte Header (MV01 + Role + 4MiB + Prefix)"] --- C0["Ciphertext 0 (<= 4 MiB)"] --- T0["16-Byte GCM Tag"]
    end

    subgraph ChunkN["📦 Chunk n (n > 0)"]
        Cn["Ciphertext n (<= 4 MiB)"] --- Tn["16-Byte GCM Tag"]
    end
```

### 6.3 Deterministic Range Request Calculations
Because the header size (18 bytes), plaintext chunk size (4 MiB = 4,194,304 bytes), and tag overhead (16 bytes per chunk) are constant, ciphertext offsets for Range requests are mathematically deterministic:
* Ciphertext size of Chunk 0 = `18 + 4,194,304 + 16 = 4,194,338` bytes.
* Ciphertext size of subsequent full Chunks `n >= 1` = `4,194,304 + 16 = 4,194,320` bytes.
* Byte offset of chunk `n` in file:
  - For `n = 0`: starts at byte `0`.
  - For `n >= 1`: starts at byte `18 + 16 + (n * 4,194,320) - 16 = 18 + (n * 4,194,320)`.

### 6.4 Crypto Module Test Vectors & Cross-Implementation Requirement
Before Step 3 is completed, test vectors must verify:
* **Vector 0 (0-Byte File)**:
  - Header: 18 bytes. Body: 0 bytes ciphertext + 16 bytes tag. Total file: 34 bytes. `chunkIndex = 0`, `isFinal = 1`.
* **Vector A (Minimal 1-Byte File)**:
  - Header: 18 bytes. Body: 1 byte ciphertext + 16 bytes tag. Total file: 35 bytes. `chunkIndex = 0`, `isFinal = 1`.
* **Vector B (Boundary Exactly 4 MiB)**:
  - Header: 18 bytes. Body: 4,194,304 bytes ciphertext + 16 bytes tag. Total file: 4,194,338 bytes. Single chunk, `isFinal = 1`.
* **Vector C (Boundary 4 MiB + 1 Byte)**:
  - Header: 18 bytes.
  - Chunk 0: 4,194,304 bytes ciphertext + 16 bytes tag (`isFinal = 0`).
  - Chunk 1: 1 byte ciphertext + 16 bytes tag (`isFinal = 1`).
  - Total file: 18 + 4,194,320 + 17 = 4,194,355 bytes.
* **Cross-Implementation Parity**: Test vectors generated by Vitest (TypeScript / Web Crypto) must decrypt correctly in the .NET CLI tool, proving RFC 4122 UUID endianness and AAD layout parity.

---

## 🚀 7. Upload & Download Transport Flows (Resumable Two-Phase Commit)

### 7.1 Background Resumable Upload Flow
Large uploads (e.g. 150 MB video) must never block the client or timeout during the Drive commit. The commit returns `202 Accepted` immediately and processes in the background while the client polls:

```mermaid
sequenceDiagram
    autonumber
    actor User as 👫 Motyaa / Cutoo
    participant Client as 🎨 React + Worker
    participant Server as ⚙️ .NET 10 API
    participant Disk as 💿 Temp Staging Disk
    participant SQLite as 🗄️ SQLite (WAL)
    participant Drive as ☁️ Google Drive (5 TB)

    User->>Client: Select Media + Enter Story -> Click Upload
    Client->>Server: POST /api/memories (Create Upload Session)
    Server->>SQLite: Insert Memory (status="Pending", version=1)
    Server-->>Client: 201 Created { memoryId, version }

    Client->>Server: GET /api/memories/{id}/blobs/{role}/chunks (Check already-staged chunks)
    Server-->>Client: { stagedChunkIndices: [] }

    loop For each role & chunk n = 0..N-1
        Client->>Client: Encrypt chunk n with Per-File Key, Nonce(prefix, n) & AAD
        Client->>Server: PUT /api/memories/{id}/blobs/{role}/chunks/{n} (Raw application/octet-stream, <= 8 MiB)
        Server->>Server: Validate chunkIndex, size limit & total count
        Server->>Disk: Stage verified chunk n on temp disk
        Server-->>Client: 200 OK
    end

    Client->>Server: POST /api/memories/{id}/commit { blobs: { thumb, media, meta } }
    Server->>Server: Derive encryptedMetaCache directly from staged meta.bin (Cap: 64 KiB)
    Server->>SQLite: Update status="Uploading", Cache encryptedMeta
    Server-->>Client: 202 Accepted { memoryId, status: "Uploading" }

    par Background Upload to Drive (Commit Marker Order)
        Server->>Drive: Upload thumb.bin with appProperties { status: "pending" }
        Server->>Drive: Upload media.bin with appProperties { status: "pending" }
        Server->>Drive: Upload meta.bin LAST (Commit Marker) with appProperties { status: "pending" }
        Server->>Drive: Flip thumb & media appProperties { status: "committed" }
        Server->>Drive: Flip meta.bin appProperties { status: "committed" } LAST
        Server->>SQLite: Update Memory status="Committed", Save Drive File IDs
        Server->>Disk: Purge temp staging files
    and Client Polling
        loop Every 2 seconds until Committed or Failed
            Client->>Server: GET /api/memories/{id}/status
            Server-->>Client: { status: "Uploading" | "Committed" }
        end
        Client-->>User: Upload Complete! Card rendered in Gallery
    end
```

### 7.2 Staging Endpoints & Interrupted Upload Recovery
* **Resume Support**: If a mobile connection drops at chunk 25 of 40, the client calls `GET /api/memories/{id}/blobs/{role}/chunks`. The server returns `[0, 1, ..., 24]`. The client resumes immediately from chunk 25 without re-uploading the first 100 MB.
* **Upload Abort**: `DELETE /api/memories/{id}/abort` cancels an upload in progress and immediately purges all staged temp-disk files.
* **Server Staging Safety Limits**:
  - Maximum chunk size: `8 MiB` per request.
  - Maximum size of `meta.bin`: **`64 KiB`** (strictly validated before staging; rejects oversized metadata).
  - Maximum concurrent pending uploads per session: `3`.
  - Maximum total temp-disk allocation: `5 GB` (returns `507 Insufficient Storage` if temp disk is full).
* **Crash-Safe Startup Reconciliation & Sweep**:
  - **Activity-Based TTL**: The 2-hour TTL counts from **last chunk activity/timestamp** (not creation time), so slow mobile uploads on large files are never prematurely killed.
  - **Restart Resume**: On server restart, active `Uploading` records are resumed from already-staged temp files rather than being marked `Failed`.
  - **Drive Reconciliation**: If server crashed after committing files to Drive but before updating SQLite, startup reconciliation detects that `meta.bin` is `status: "committed"` on Drive and reconciles SQLite to `Committed`. Old abandoned Drive files with `status: "pending"` older than 2 hours are pruned.

---

## ☁️ 8. Google Drive & SQLite Index Durability (`vault.json` Source-of-Truth)

### 8.1 Vault Record Durability on Google Drive (`vault.json`)
To ensure total disaster recovery if the server disk dies:
* The vault record (`formatVersion`, `kdfParams`, `salt`, `wrappedDek`, `wrappedDekRecovery`, `canaryCipher`, `canaryNonce`, `authHash`, `recoveryAuthHash`) is written directly to **Google Drive as a dedicated, versioned `vault.json` file** inside the root of the app's vault folder.
* Whenever credentials are changed, the new record is committed to Drive as `vault.json` and the previous version is preserved as `vault.v{N}.json`.
* A copy of `vault.json` is included in the exported client-side **Recovery Kit**.

### 8.2 Fast List Caching in SQLite & Pagination
* **`GET /api/memories?cursor={id}&limit=50` returns cached `encryptedMeta` with Cursor Pagination**:
  - Each memory row in SQLite caches the small (<= 64 KiB) encrypted `meta.bin` ciphertext extracted directly from the staged file during commit.
  - Calling `GET /api/memories` returns a page of memory envelopes with their encrypted metadata.
  - The client decrypts all titles, dates, tags, and authors in RAM in **one pass**—enabling instant search, category filtering, and milestone calculations without fetching individual Drive files!
* **Memory Editing Flow (`PUT /api/memories/{id}`)**:
  - To edit a caption, story, or tags, the client encrypts a new `meta.bin` (Header + 1 Chunk, fresh 8-byte nonce prefix) and sends it as raw binary to `PUT /api/memories/{id}` with `If-Match: "{version}"`.
  - The server verifies `If-Match`, stages the new `meta.bin`, streams it to Drive, updates the SQLite cache, and increments the version.
* **Local Thumbnail Cache**: The server caches downloaded encrypted thumbnail ciphertext on disk (`backend/data/cache/thumbs/{id}.bin`). Subsequent requests for thumbnails are served immediately from disk cache with `Cache-Control: private, immutable`.

### 8.3 Disaster Recovery: Rebuild Index from Drive Drill
If the local server database is completely destroyed, running the backend CLI command:
```powershell
dotnet run --project backend -- --rebuild-index
```
executes the following recovery procedure:
1. Downloads `vault.json` from the Google Drive vault folder and initializes the SQLite schema and auth tables.
2. Scans all files in the vault folder matching `appProperties { status: "committed" }`.
3. Downloads `{memoryId}_meta.bin` for each memory, extracts the header and encrypted metadata, and repopulates the local SQLite database.
4. **Result**: Full index reconstruction from Drive with zero data loss.

---

## 🎨 9. Frontend & Media Architecture (`@react/`)

### 9.1 Media Handling & HEIC Strategy
* **HEIC Conversion Strategy**:
  - iPhone `.heic` photos are converted to standard high-quality **JPEG during upload** inside the browser using lazy-loaded `heic2any` (`await import('heic2any')`).
  - *Why JPEG over WebP*: Safari historically exhibited canvas WebP encoding bugs; JPEG guarantees 100% cross-platform compatibility across iOS, Android, macOS, and Windows.
  - *CSP Verification*: We verify in Step 5 whether the latest `heic2any` bundle strictly requires `'wasm-unsafe-eval'`. If not required, we immediately drop `'wasm-unsafe-eval'` from the Content-Security-Policy to maximize security.
* **Video Playback & Size Cap**:
  - v1 supports videos up to a configurable cap (**default: 150–200 MB**; enforced on both client before chunking and on the server via chunk limits).
  - Encrypted chunks are streamed, decrypted in worker memory, assembled into a `Blob`, and assigned a `blob:` URL for playback in `<video>`.
* **Voice Notes (`MediaRecorder`)**:
  - Negotiates native browser formats: `audio/webm;codecs=opus` on Chrome/Edge/Firefox, falling back to `audio/mp4` on Safari/iOS.
  - The negotiated MIME type is stored inside the encrypted `meta.bin` sidecar so the audio player knows the exact container format on playback.
  - *Device Testing*: Audio formats will be verified directly on the actual devices Motyaa & Cutoo use (iOS Safari and Chromium).
* **Memory & Resource Management**:
  - `IntersectionObserver` initiates thumbnail decryption only for cards entering the visible viewport.
  - Decryptions are limited to `4` concurrent Web Worker tasks to prevent UI jank.
  - All object URLs are revoked via `URL.revokeObjectURL()` upon card/modal unmount.
  - A **15-minute inactivity timer** wipes the `DEK` and `K_auth` from worker RAM and terminates the worker.

---

## 📡 10. REST API Contract

| Method | Route | Auth Required | Request Headers & Body | Response | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | *None* | `200 OK` | Liveness & health check |
| `GET` | `/api/stats` | Session | *None* | `200 OK` `{ totalMemories, totalStorageBytes, firstUploadTimestamp }` | Friendship & vault stats (`firstUploadTimestamp` is server-side upload time; calendar dates are computed in client) |
| `GET` | `/api/vault/canary` | **Public** *(Rate-Limited per IP)* | *None* | `200 OK` `{ formatVersion, kdfParams, salt, wrappedDek, wrappedDekRecovery, canaryCipher, canaryNonce }` | Public parameters to derive keys locally |
| `POST` | `/api/vault/init` | **Setup Token** *(Rate-Limited per IP)* | Header: `X-Setup-Token` + Body: `{ kdfParams, salt, wrappedDek, wrappedDekRecovery, authHash, recoveryAuthHash, canaryCipher, canaryNonce }` | `201 Created` | One-time vault initialization (fails if vault exists) |
| `POST` | `/api/vault/login` | Public *(Rate-Limited per IP)* | `{ authKey }` (or `{ recoveryAuthKey }`) | `200 OK` + Sets `__Host-vault-session` Cookie | Verifies `SHA-256(K_auth)` via `FixedTimeEquals` |
| `POST` | `/api/vault/logout` | Session + CSRF | Header: `X-Vault-CSRF: 1` | `204 No Content` | Clears session cookie & invalidates session |
| `PUT` | `/api/vault/credentials` | Session + CSRF | Header: `X-Vault-CSRF: 1`, `If-Match` + Body: `{ currentAuthKey, kdfParams, salt, wrappedDek, newAuthHash }` | `200 OK` | Passphrase rotation (verifies current raw `K_auth` before re-wrapping DEK) |
| `GET` | `/api/memories` | Session | `?cursor={id}&limit=50` | `200 OK` `MemorySummaryDto[]` *(includes cached encryptedMeta)* | Paginated memories with encrypted metadata for instant search |
| `POST` | `/api/memories` | Session + CSRF | Header: `X-Vault-CSRF: 1` | `201 Created` `{ memoryId, version, status: "Pending" }` | Starts two-phase upload |
| `GET` | `/api/memories/{id}/blobs/{role}/chunks` | Session | *None* | `200 OK` `{ stagedChunkIndices: int[] }` | Queries staged chunks to resume interrupted uploads |
| `PUT` | `/api/memories/{id}/blobs/{role}/chunks/{n}` | Session + CSRF | Header: `X-Vault-CSRF: 1`, Body: `application/octet-stream` (<= 8 MiB) | `200 OK` | Stages chunk `n` on server temp disk |
| `POST` | `/api/memories/{id}/commit` | Session + CSRF | Header: `X-Vault-CSRF: 1` + Body: `{ blobs: { thumb, media, meta } }` | `202 Accepted` `{ status: "Uploading" }` | Validates chunks, extracts meta cache & queues background Drive upload |
| `DELETE` | `/api/memories/{id}/abort` | Session + CSRF | Header: `X-Vault-CSRF: 1` | `204 No Content` | Aborts pending upload & wipes staged temp disk chunks |
| `GET` | `/api/memories/{id}/status` | Session | *None* | `200 OK` `{ status: "Pending" \| "Uploading" \| "Committed" \| "Failed" }` | Client polls during background Drive upload |
| `GET` | `/api/memories/{id}/blobs/{role}` | Session | Optional `Range` header | `200 OK` / `206 Partial Content` (`application/octet-stream`) | Streams ciphertext from Drive/cache (`thumb` cached on disk) |
| `PUT` | `/api/memories/{id}` | Session + CSRF | Header: `X-Vault-CSRF: 1`, `If-Match` + Body: `application/octet-stream` (new `meta.bin` <= 64 KiB) | `200 OK` or `409 Conflict` | Updates encrypted metadata sidecar & SQLite cache |
| `DELETE` | `/api/memories/{id}` | Session + CSRF | Header: `X-Vault-CSRF: 1`, `If-Match` | `204 No Content` | Moves Drive blobs to Trash (purged after `N` days) |

---

## 🔒 11. Security Headers, Supply Chain & Standalone Offline CLI

### 11.1 Security Headers
The `.NET 10` backend serves both the API and the React production build with hardened security headers:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; img-src 'self' blob: data:; media-src 'self' blob:; connect-src 'self'; worker-src 'self' blob:; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
Strict-Transport-Security: max-age=31536000
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Permissions-Policy: microphone=(self)
```
* **Why `blob:` is in `img-src`, `media-src`, and `worker-src`**: Decrypted media is rendered in-memory via `blob:` URLs, and cryptography runs inside an in-memory Web Worker.
* **Why `'wasm-unsafe-eval'` is in `script-src`**: Required strictly for `heic2any` WebAssembly photo conversion during upload.
* **Scoped HSTS**: Uses `max-age=31536000` without `preload` or `includeSubDomains` for safe deployment.
* **Permissions-Policy**: Explicitly restricts microphone access strictly to `self` for voice note recording.

### 11.2 Standalone Offline Decrypt CLI (Proves Wire Parity)
A cross-platform standalone CLI tool (`tools/decrypt-vault/`) is implemented immediately following the crypto module (Step 3.5). It allows Motyaa or Cutoo to recover all photos, videos, and stories **even if the web server permanently ceases to exist**:
1. You download or sync your Google Drive vault folder locally to your laptop (containing `vault.json`, `*_thumb.bin`, `*_media.bin`, `*_meta.bin`).
2. You run the CLI:
   ```bash
   dotnet run --project tools/decrypt-vault -- --vault-dir ./drive-backup/ --out ./decrypted-memories/
   ```
3. The CLI prompts for your Passphrase (or Recovery Key), unwraps the `DEK` locally, verifies all chunk AADs, and exports your entire archive into clean, organized folders: `/decrypted-memories/{date}_{title}/{media.jpg}`.
4. **Key Backup Advice**: The OAuth Client Secret, Refresh Token, and `VAULT_SETUP_TOKEN` should be backed up separately in a secure password manager (e.g., 1Password, Bitwarden, or KeePass) outside of any single device.

---

## 🕵️ 12. Threat Model & Security Boundaries

| Threat Scenario | Protected? | Defense Mechanism |
| :--- | :--- | :--- |
| **Google Drive Cloud Storage Breach** | ✅ **Protected** | Drive only contains `AES-256-GCM` ciphertext (`*.bin`), random nonces, and opaque metadata. |
| **Passive Server Disk Theft / Inspection** | ✅ **Protected** | SQLite and server disks contain only ciphertext, public salts, and `SHA-256(K_auth)` hashes. |
| **Chunk Tampering, Reordering or Truncation** | ✅ **Protected** | GCM `AAD` checks `formatVersion \| memoryId \| role \| chunkIndex \| isFinal` on every chunk. |
| **Stolen OAuth Refresh Token / Malicious Server Admin** | ⚠️ **Partial** | An attacker with Google Drive credentials can delete or trash your `.bin` files, but **cannot read their contents**. *(Mitigated by separate offline backups and Drive Trash retention).* |
| **Google Account Lockout / Termination** | ⚠️ **Operational Risk** | Cloud outage risk. *(Mitigated by maintaining periodic offline copies of the Drive vault folder).* |
| **Replay / Rollback of Old Blobs** | ❌ **Not Protected** | GCM guarantees integrity, but an attacker with Google Drive write access who replaces a file with an older valid ciphertext cannot be cryptographically blocked. |
| **Compromised npm Dependency (Supply Chain)** | ⚠️ **Managed Risk** | Zero runtime third-party crypto libraries. Lockfiles are strictly committed, and `npm audit` is enforced. |
| **Actively Compromised Host Serving Malicious JS** | ❌ **Not Protected** | If an attacker modifies the React bundle in `wwwroot`, they can exfiltrate passphrases when typed. |
| **Endpoint Malware / Keylogger on Phone or PC** | ❌ **Not Protected** | Client-side E2EE assumes the operating system running the browser is not actively compromised. |

---

## 🖥️ 13. Hosting Requirements & Selected Option

### Hosting Baseline
1. **HTTPS (TLS)**: Mandatory for Web Crypto API and `__Host-` cookies.
2. **Persistent Disk (`~1–5 GB`)**: Stores SQLite (`WAL`) index and disk thumbnail cache.
3. **Temp Disk (`~2–5 GB`)**: Stages incoming `4 MiB` chunks before committing to Google Drive.

### Selected Primary Option: Small Linux VPS + Caddy
* **Stack**: Hetzner / DigitalOcean / Linode VPS running Ubuntu Linux.
* **Reverse Proxy**: **Caddy** (provides fully automatic HTTPS/TLS certificates, HTTP/2 & HTTP/3 support, zero body size bottlenecks, and seamless reverse proxying to `.NET 10` on `localhost:5000`).
* **Cost**: ~$4–$5/month for 100% uptime, dedicated SSD, and complete operational control.

---

## 🗺️ 14. 6-Step Engineering Roadmap

```mermaid
flowchart LR
    S1["✅ Step 1: Architecture & Cryptographic Spec"]
    S2["🧪 Step 2: Google Drive OAuth Console Spike"]
    S3["🔐 Step 3: Crypto Module + Vitest Suite"]
    S4["⚙️ Step 4: .NET 10 Backend + SQLite WAL"]
    S5["🎨 Step 5: React 19 UI + Web Worker"]
    S6["🛡️ Step 6: Hardening, DR Drill & Deployment"]

    S1 ==> S2 ==> S3 ==> S4 ==> S5 ==> S6
```

1. **Step 1 (Complete)**: Architecture, wire format, key hierarchy, and threat model specification finalized in `ARCHITECTURE.md`.
2. **Step 2 (Next)**: **Google Drive OAuth Console Spike**
   * *Goal*: Verify Google Drive API v3 connectivity, app-owned vault folder creation, test blob round-trip, and OAuth refresh token persistence.
   * *Pass Criteria*:
     1. Creates its own app-owned vault folder in Google Drive (and re-finds the existing folder on subsequent runs without creating duplicates).
     2. Resumable upload of a ~20 MB test binary blob (using chunk sizes that are multiples of 256 KiB).
     3. A `Range` download of arbitrary byte ranges (e.g., bytes 1024..2047) matching the original file slice.
     4. Query files by Google Drive `appProperties`.
     5. Flip an `appProperties` value (e.g., toggle `status: "pending"` to `status: "committed"`).
     6. Move a file to Google Drive Trash and verify it disappears from active `trashed = false` queries.
     7. Refresh token persists and works automatically across process restarts without browser prompts.
     8. Google Drive UI shows the unreadable `.bin` file in the vault folder.
     9. All credentials and token stores are placed outside the repository; `git status` and `git ls-files` confirm zero secrets are tracked.
3. **Step 3: Web Crypto Module + Vitest Suite**
   * Implement Web Crypto hierarchy (`PBKDF2` -> `HKDF` -> non-extractable `DEK` -> per-file keys -> `MV01` wire format).
   * Vitest test suite verifying: round-trip at 0 B, 1 B, 4 MiB, 4 MiB + 1 B, 50 MiB; bit-flip rejection; chunk swap/reorder rejection; truncation rejection (`isFinal`); wrong passphrase; passphrase rotation; recovery key path; `extractable: false`.
4. **Step 3.5: Standalone .NET Decrypt CLI (Wire Parity Proof)**
   * Implement standalone `tools/decrypt-vault/` in .NET 10.
   * Cross-implementation test: Decrypt Vitest-encrypted test vectors in .NET, verifying RFC 4122 big-endian UUID parsing and AAD layout parity before building the full backend.
5. **Step 4: .NET 10 Backend & SQLite WAL**
   * Implement `vault.json` Drive persistence, `/api/vault/*` auth endpoints with `FixedTimeEquals`, two-phase chunk staging with activity-based TTL, background Drive resumable upload, and `rebuild-index`.
6. **Step 5: React 19 UI & Web Worker**
   * Implement Lock Screen, Recovery Key export modal, gallery with `IntersectionObserver`, lazy `heic2any` (JPEG output), `MediaRecorder` voice notes, and 15-minute worker auto-lock.
7. **Step 6: Hardening, Disaster Recovery Drill & Deployment**
   * Security headers, CSP verification, **"Wipe the server and restore from Drive" disaster recovery drill**, and Caddy VPS deployment.
