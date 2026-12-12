# 📦 MV01 Wire Format & Cryptographic Test Vectors Specification

This document defines the exact binary specification and deterministic test vectors for the **Mocuto Vault v01 (`MV01`)** format used across `thumb.bin`, `media.bin`, and `meta.bin`.

---

## 1. File Structure Overview

An `MV01` file consists of an **18-byte header embedded in Chunk 0**, followed immediately by contiguous, authenticated `AES-256-GCM` ciphertext chunks:

```text
+-----------------------+-----------------------------+-----------------------------+
| Header (18 Bytes)     | Chunk 0 Body                | Chunk 1 Body (if present)   |
| (Magic, Version, etc) | (Ciphertext + 16-byte Tag)  | (Ciphertext + 16-byte Tag)  |
+-----------------------+-----------------------------+-----------------------------+
```

---

## 2. Header Layout (18 Bytes Total)

| Offset (Bytes) | Field Name | Data Type | Value / Description |
| :--- | :--- | :--- | :--- |
| `0..3` (4 B) | `Magic` | ASCII `MV01` | Magic number (`0x4D 0x56 0x30 0x31`) |
| `4` (1 B) | `FormatVersion` | `uint8` | Format version (`0x01`) |
| `5` (1 B) | `Role` | `uint8` | `1` = `thumb`, `2` = `media`, `3` = `meta` |
| `6..9` (4 B) | `ChunkSize` | `uint32 BE` | Plaintext chunk size. **Must strictly equal `4,194,304` (4 MiB)** |
| `10..17` (8 B) | `FileNoncePrefix` | `byte[8]` | Cryptographically random prefix generated fresh per file |

> **Validation Invariant**: If `ChunkSize` does not equal `4,194,304` (`0x00400000`), the file parser must immediately reject the stream.

---

## 3. Chunk Body & Cryptographic Construction

* **Plaintext Chunk Size**: Maximum `4 MiB` (`4,194,304` bytes).
* **Chunk Nonce (12 Bytes)**:
  ```text
  Nonce = FileNoncePrefix (8 bytes) || chunkIndex (uint32 BE, 4 bytes)
  ```
* **Additional Authenticated Data (`AAD`) (23 Bytes)**:
  ```text
  AAD = formatVersion (uint8, 1 B)
      || memoryId (16 B UUID bytes, RFC 4122 Big-Endian)
      || role (uint8, 1 B)
      || chunkIndex (uint32 BE, 4 B)
      || isFinal (uint8, 1 B: 0x00 or 0x01)
  ```

> [!IMPORTANT]
> **RFC 4122 Big-Endian UUID**: JavaScript `crypto.randomUUID()` parses to big-endian network byte order. In .NET 10, always use `Guid.TryWriteBytes(span, bigEndian: true)` to ensure identical bit-for-bit AAD across runtimes.

---

## 4. Deterministic Test Vectors

### Vector 0: Empty (0-Byte) File
* **Plaintext**: Empty (0 bytes).
* **Chunks**: 1 chunk (`chunkIndex = 0`, `isFinal = 1`).
* **Header**: 18 bytes.
* **Ciphertext**: 0 bytes + 16 bytes GCM authentication tag.
* **Total File Size**: **34 bytes**.

### Vector A: Minimal 1-Byte File
* **Plaintext**: `0x42` (ASCII `'B'`).
* **Chunks**: 1 chunk (`chunkIndex = 0`, `isFinal = 1`).
* **Header**: 18 bytes.
* **Ciphertext**: 1 byte + 16 bytes GCM authentication tag.
* **Total File Size**: **35 bytes**.

### Vector B: Exact Chunk Boundary (4 MiB)
* **Plaintext**: Exactly `4,194,304` bytes.
* **Chunks**: 1 chunk (`chunkIndex = 0`, `isFinal = 1`).
* **Header**: 18 bytes.
* **Ciphertext**: 4,194,304 bytes + 16 bytes GCM authentication tag.
* **Total File Size**: **4,194,338 bytes**.

### Vector C: Boundary Overflow (4 MiB + 1 Byte)
* **Plaintext**: `4,194,305` bytes.
* **Chunks**: 2 chunks:
  - **Chunk 0**: `4,194,304` bytes ciphertext + 16-byte tag (`chunkIndex = 0`, `isFinal = 0`).
  - **Chunk 1**: `1` byte ciphertext + 16-byte tag (`chunkIndex = 1`, `isFinal = 1`).
* **Total File Size**: `18 + (4,194,304 + 16) + (1 + 16) =` **4,194,355 bytes**.

---

## 5. HKDF Domain-Separation Info Strings

| Key Purpose | Base Key | HKDF `info` String (UTF-8) | Output Length |
| :--- | :--- | :--- | :--- |
| Primary KEK (`K_kek`) | PBKDF2 Master Secret | `vault-kek-v1` | 256 bits |
| Primary Auth (`K_auth`) | PBKDF2 Master Secret | `vault-auth-v1` | 256 bits |
| Recovery KEK (`K_kek_r`) | 256-bit Recovery Key | `recovery-kek-v1` | 256 bits |
| Recovery Auth (`K_auth_r`) | 256-bit Recovery Key | `recovery-auth-v1` | 256 bits |
| Canary Key (`K_canary`) | Master `DEK` | `vault-canary-v1` | 256 bits |
| Per-File Asset Key | Master `DEK` | `file:{memoryId}:{role}` | 256 bits |

### 5.1 Wrapped DEK AAD Binding

* Primary wrapped DEK uses `AES-256-GCM` with 12-byte random nonce and UTF-8 AAD `wrapped-dek-v1:primary`.
* Recovery wrapped DEK uses `AES-256-GCM` with 12-byte random nonce and UTF-8 AAD `wrapped-dek-v1:recovery`.

---

## 6. Byte-Level Header Hex Layout

```text
Byte:  00 01 02 03 | 04 | 05 | 06 07 08 09 | 10 11 12 13 14 15 16 17
Hex:   4D 56 30 31 | 01 | 02 | 00 40 00 00 | <8-byte FileNoncePrefix>
Desc:  'M''V''0''1'| v1 |role| 4,194,304 B | CSPRNG per-encryption
```

### 6.1 Role Byte Values

* `0x01`: `thumb` (encrypted preview thumbnail)
* `0x02`: `media` (encrypted primary photo, video, audio, or document)
* `0x03`: `meta` (encrypted JSON metadata sidecar, capped at 64 KiB)
* Any other byte value (`0x00`, `0x04..0xFF`) must be rejected with `InvalidRoleError`.

---

## 7. Cross-Runtime UUID Endianness Guide

JavaScript parses canonical UUID strings (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) directly into 16 big-endian bytes by stripping hyphens and hex-decoding pairs.

In .NET 10, `Guid.ToByteArray()` uses legacy COM mixed-endian layout for the first three fields. Always write AAD UUID bytes with `guid.TryWriteBytes(aadSpan.Slice(1, 16), bigEndian: true)` and parse with `new Guid(span, bigEndian: true)`.

### 7.1 Exact 23-Byte AAD Offsets

| Offset | Length | Field | Encoding |
| :--- | :--- | :--- | :--- |
| `0` | `1 B` | `formatVersion` | `0x01` (`uint8`) |
| `1..16` | `16 B` | `memoryId` | RFC 4122 big-endian UUID |
| `17` | `1 B` | `role` | `1`, `2`, or `3` (`uint8`) |
| `18..21` | `4 B` | `chunkIndex` | `uint32` big-endian (`0..N-1`) |
| `22` | `1 B` | `isFinal` | `0x00` (more chunks) or `0x01` (last chunk) |

---

## 8. Chunk Counter Bounds & Nonce Safety

With a 32-bit big-endian chunk counter and 4 MiB chunks, the theoretical limit per file is `2^32 * 4 MiB`, while application policy caps v1 media blobs at `150–200 MB` (~38–50 chunks).

### 8.1 Stream End & Truncation Verification

A decrypting reader must maintain an expected `chunkIndex` starting at `0`, increment by `1` per chunk, and reject the stream if EOF is reached before encountering a chunk authenticated with `isFinal = 0x01`.

Conversely, if a chunk authenticates with `isFinal = 0x01` and unread bytes still remain in the stream afterwards, the parser must fail closed with `TrailingDataError` to prevent appended-chunk smuggling.

---

## 9. Encrypted Metadata (`meta.bin`) Plaintext Schema

Before encryption into `meta.bin`, metadata is serialized as UTF-8 JSON:

```json
{
  "schemaVersion": 1,
  "title": "Evening Coffee Walk",
  "story": "Rain started halfway back.",
  "capturedAt": "2026-10-24T18:30:00Z",
  "author": "Motyaa",
  "mimeType": "image/jpeg",
  "originalSize": 3412908,
  "tags": ["walk", "coffee"]
}
```

### 9.1 Metadata Validation Rules

* `title`: 1 to 160 characters (trimmed).
* `story`: 0 to 10,000 characters.
* `tags`: up to 12 normalized lowercase tags, max 32 characters each.
* Total serialized `meta.bin` ciphertext (including 18-byte header and 16-byte tag) must not exceed `65,536` bytes (`64 KiB`).

---

## 10. Recovery Key Encoding Format

* Raw entropy: 32 bytes (`256 bits`) from `crypto.getRandomValues`.
* Encoded using RFC 4648 Base32 (uppercase, no padding `=`), yielding 52 characters.
* Displayed in 13 hyphen-separated groups of 4 characters (`XXXX-XXXX-...`) for low-error transcription.

When a user types a recovery key during recovery, input normalization strips spaces and hyphens, uppercases ASCII letters, and validates exact 52-character RFC 4648 alphabet membership before Base32 decoding.

---

## 11. Decoder Error Taxonomy

| Error Code | Trigger Condition |
| :--- | :--- |
| `InvalidMagic` | Bytes `0..3` != `MV01` |
| `UnsupportedVersion` | Byte `4` != `0x01` |
| `InvalidChunkSize` | Bytes `6..9` != `4,194,304` |
| `AuthenticationFailed` | Web Crypto / .NET `AesGcm` tag mismatch |
| `UnexpectedEof` | Stream ended before `isFinal == 1` chunk |
| `TrailingData` | Extra bytes found after `isFinal == 1` chunk |

### 11.1 Logging Hygiene for Decoder Errors

Decoder error handlers log only the error enum code, `memoryId`, `role`, and `chunkIndex`—never raw header bytes, nonces, or partial decrypted buffers.
