# 📡 REST API Payload & Error Reference

Detailed request/response contracts, status codes, headers, and ProblemDetails error envelopes for the `.NET 10` backend.

---

## 1. Authentication & Mutating Request Headers

* **Session Cookie**: `__Host-vault-session=<opaque-256bit-base64url>; Path=/; Secure; HttpOnly; SameSite=Strict`
* **CSRF Header**: Every `POST`, `PUT`, and `DELETE` on authenticated routes must include `X-Vault-CSRF: 1`. Missing headers return `403 Forbidden`.

---

## 2. `GET /api/vault/canary`

* **Auth**: Public (per-IP rate limit: 30 req / min).
* **200 OK** when initialized, or **404 Not Found** (`{ "initialized": false }`) before initial setup:

```json
{
  "initialized": true,
  "formatVersion": 1,
  "vaultVersion": 1,
  "kdfParams": { "name": "PBKDF2-SHA256", "iterations": 600000 },
  "salt": "base64...",
  "wrappedDek": "base64...",
  "wrappedDekNonce": "base64...",
  "wrappedDekRecovery": "base64...",
  "wrappedDekRecoveryNonce": "base64...",
  "canaryCipher": "base64...",
  "canaryNonce": "base64..."
}
```

---

## 3. `POST /api/vault/init`

* **Required Header**: `X-Setup-Token: <VAULT_SETUP_TOKEN>`
* **Responses**:
  - `201 Created`: Vault persisted to Drive `vault.json` and local SQLite.
  - `401 Unauthorized`: Invalid setup token (compared via `FixedTimeEquals`).
  - `409 Conflict`: Vault already initialized.

---

## 4. `POST /api/vault/login`

* **Request Body**: `{ "authKey": "<base64-32-bytes>", "mode": "primary" | "recovery" }`
* **Responses**:
  - `200 OK`: Sets `__Host-vault-session` cookie and returns `{ "expiresAt": "..." }`.
  - `401 Unauthorized`: Auth hash mismatch.
  - `429 Too Many Requests`: Includes `Retry-After` seconds header.

---

## 5. `PUT /api/vault/credentials`

* **Headers**: `X-Vault-CSRF: 1`, `If-Match: "<vaultVersion>"`
* **Body**: Supplies `currentAuthKey` (primary or recovery), new `salt`, `kdfParams`, `wrappedDek`, `wrappedDekNonce`, and `newAuthHash`.
* **Responses**: `200 OK` (returns incremented `vaultVersion`), `401 Unauthorized`, or `412 Precondition Failed` / `409 Conflict`.

---

## 6. `GET /api/memories`

* **Query Params**: `cursor` (optional opaque token), `limit` (1..100, default `50`).
* **200 OK**:

```json
{
  "items": [
    {
      "memoryId": "550e8400-e29b-41d4-a716-446655440000",
      "version": 1,
      "createdAt": "2026-10-25T14:22:10Z",
      "hasThumb": true,
      "mediaCiphertextBytes": 8421902,
      "mediaChunkCount": 3,
      "encryptedMetaB64": "TVYwMQEDAEAA..."
    }
  ],
  "nextCursor": null
}
```

---

## 7. `POST /api/memories`

* **Headers**: `X-Vault-CSRF: 1`
* **201 Created**: `{ "memoryId": "<uuid>", "version": 1, "status": "Pending", "maxChunkPlaintextBytes": 4194304 }`
* **429 Too Many Requests**: Returned if session already has 3 active `Pending`/`Uploading` memories.

---

## 8. `PUT /api/memories/{id}/blobs/{role}/chunks/{n}`

* **Content-Type**: `application/octet-stream`
* **Validation**:
  - `role` in `thumb`, `media`, `meta`; `n >= 0`.
  - If `role == meta`, `n` must be `0` and body length `34 .. 65,536` bytes.
  - If `n == 0`, body length must be `34 .. 4,194,338` bytes and start with `MV01`.
  - If `n > 0`, body length must be `17 .. 4,194,320` bytes.

---

## 9. `GET /api/memories/{id}/blobs/{role}/chunks`

Returns `{ "role": "media", "stagedChunkIndices": [0, 1, 2], "totalStagedBytes": 12582978 }` so interrupted browser uploads can skip completed chunks.

---

## 10. `POST /api/memories/{id}/commit`

* **Request Body**:
```json
{
  "blobs": {
    "meta":  { "chunkCount": 1, "totalBytes": 412 },
    "thumb": { "chunkCount": 1, "totalBytes": 28410 },
    "media": { "chunkCount": 3, "totalBytes": 10485912 }
  }
}
```
* **Response**: `202 Accepted` `{ "memoryId": "...", "status": "Uploading" }`.

---

## 11. `GET /api/memories/{id}/status`

Returns `{ "memoryId": "...", "status": "Uploading", "uploadedRoles": ["thumb"] }`. Once `status == "Committed"`, also includes `version` and `createdAt`.

---

## 12. `DELETE /api/memories/{id}/abort`

Allowed only while `status == "Pending"`. Deletes all staged `.part` files on temp disk, removes the `Pending` row from SQLite, and returns `204 No Content`.

---

## 13. `GET /api/memories/{id}/blobs/{role}`

* Returns `application/octet-stream` with `X-Content-Type-Options: nosniff`.
* For `role == thumb`, sets `Cache-Control: private, max-age=31536000, immutable` and `ETag: "{id}-v{version}-thumb"`.
* For `role == media`, supports `Range: bytes=start-end` (`206 Partial Content`).

---

## 14. `PUT /api/memories/{id}`

* **Headers**: `X-Vault-CSRF: 1`, `If-Match: "<version>"`, `Content-Type: application/octet-stream`
* **Body**: Complete newly-encrypted `meta.bin` (`34 .. 65,536` bytes, fresh 8-byte nonce prefix).
* **Responses**: `200 OK` `{ "memoryId": "...", "version": 2 }` or `409 Conflict`.

---

## 15. `DELETE /api/memories/{id}`

* **Headers**: `X-Vault-CSRF: 1`, `If-Match: "<version>"`
* Moves Drive blobs to Trash, marks SQLite record `Trashed`, evicts cached thumbnail file, and returns `204 No Content`.

---

## 16. Standard Error Format (RFC 9457 `ProblemDetails`)

All `4xx` and `5xx` errors return `application/problem+json` without internal stack traces or sensitive values:

```json
{
  "type": "https://httpstatuses.com/409",
  "title": "Version conflict",
  "status": 409,
  "detail": "Memory was modified by another session. Refresh and retry."
}
```

### 16.1 Status Code Summary

| Code | Meaning in Vault API |
| :--- | :--- |
| `200` / `201` / `204` | Synchronous success |
| `202` | Commit accepted; Drive upload running in background |
| `206` | Ciphertext byte-range slice |
| `401` / `403` | Session expired, wrong `K_auth`, or missing `X-Vault-CSRF` |
| `409` | Concurrent edit version mismatch |
| `413` / `507` | Chunk/file cap exceeded or temp staging disk full |
