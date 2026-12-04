# 🎨 React 19 Crypto Web Worker & Media Pipeline

Architecture guide for keeping cryptographic keys isolated inside a dedicated Web Worker while delivering smooth gallery scrolling, HEIC conversion, and voice notes.

---

## 1. Why Cryptography Lives in a Dedicated Web Worker

1. **UI Responsiveness**: `600,000` PBKDF2 iterations and `4 MiB` AES-GCM chunk loops never block React rendering or scroll frames.
2. **Key Containment**: The non-extractable `DEK` `CryptoKey` and `K_auth` live inside worker module scope—UI components only send typed request messages and receive decrypted `ArrayBuffer` transfers.

---

## 2. Zero-Copy `postMessage` Protocol

All binary buffers crossing between React and `crypto.worker.js` use the `Transferable` list (`worker.postMessage(msg, [buffer])`) so `4 MiB` chunks transfer ownership in O(1) without cloning RAM.

### 2.1 Worker Command Actions

| Action | Inputs | Worker Output |
| :--- | :--- | :--- |
| `INIT_VAULT` | `passphrase` | Wrapped DEKs, `canary`, hashes, grouped Base32 Recovery Key |
| `UNLOCK_VAULT` | `passphraseOrRecovery`, `canaryPayload` | Unlocks worker `DEK`, returns one-time `K_auth` for `/login` |
| `ENCRYPT_CHUNK` | `memoryId`, `role`, `chunkIndex`, `isFinal`, `buffer` | `MV01` encrypted chunk `ArrayBuffer` |
| `DECRYPT_BLOB` | `memoryId`, `role`, `cipherBuffer` | Verified plaintext `ArrayBuffer` |
| `LOCK_NOW` | *none* | Drops key references & closes worker |

---

## 3. Gallery Lazy Decrypt Queue (`IntersectionObserver`)

* Cards observe viewport entry with `rootMargin: '250px'`.
* A FIFO/LIFO priority queue caps active thumbnail fetches + worker decryptions at **`4` concurrent tasks**.
* If a user scrolls rapidly past a card before its fetch starts, its queued task is aborted via `AbortController`.

---

## 4. `URL.createObjectURL` Lifecycle Rules

```jsx
useEffect(() => {
  let activeUrl = null;
  // after worker decrypts bytes -> Blob:
  // activeUrl = URL.createObjectURL(new Blob([plainBuffer], { type: mimeType }));
  return () => {
    if (activeUrl) URL.revokeObjectURL(activeUrl);
  };
}, [memoryId, version]);
```

---

## 5. iPhone `.heic` Upload Normalization

When `file.type === 'image/heic' || /\.heic$/i.test(file.name)`, the upload pipeline executes `const { default: heic2any } = await import('heic2any')` and converts the image to `image/jpeg` (`quality: 0.92`) prior to thumbnail generation and encryption.

---

## 6. Thumbnail Generation (`createImageBitmap` + `<canvas>`)

* Uses `createImageBitmap(file, { imageOrientation: 'from-image' })` so portrait phone photos preserve upright EXIF orientation.
* Scales down proportionally to max `480px` longest edge and encodes as `image/jpeg` (`quality: 0.82`, typically `18–35 KB`).

### 6.1 Video Poster Frame Extraction

Loads the local video `File` into an offscreen `<video muted playsInline preload="metadata">`, seeks to `Math.min(1.0, duration * 0.1)`, draws the frame onto `<canvas>`, and immediately revokes the temporary local `blob:` URL.

### 6.2 Video Size Guardrail (`150–200 MB`)

Before slicing or uploading a video, the UI checks `file.size <= MAX_VIDEO_BYTES`. Oversized files show a friendly inline explanation suggesting trimming or 1080p export rather than failing mid-upload.

---

## 7. Voice Note Recorder (`MediaRecorder`)

Runtime MIME negotiation checks `MediaRecorder.isTypeSupported` in order:

1. `audio/mp4` (plays natively across iOS Safari, macOS Safari, and modern Chromium/Windows)
2. `audio/webm;codecs=opus` (Chromium & Firefox fallback)

The selected MIME string is saved in `meta.bin` so `<audio>` binds the exact `Blob` type.

Whenever recording finishes or the upload modal closes, `stream.getTracks().forEach(t => t.stop())` runs immediately so the browser's red microphone indicator turns off right away.

---

## 8. 15-Minute Inactivity Auto-Lock

* Throttled listeners on `pointerdown`, `keydown`, and `touchstart` reset an idle deadline timestamp (`Date.now() + 15 * 60_000`).
* Also checks elapsed time on `visibilitychange` (essential on mobile phones where background timers pause while the screen is locked!).

When the deadline expires:
1. Send `LOCK_NOW` and call `worker.terminate()`.
2. Clear React decrypted metadata state and revoke all active `blob:` URLs.
3. Fire `POST /api/vault/logout` (`X-Vault-CSRF: 1`) and render `<VaultLockScreen />`.

---

## 9. In-Memory Search & Filtering

Decrypted metadata objects stay only in React state while unlocked. `useDebounce(query, 180)` feeds a `useMemo` filter matching `title`, `story`, `author`, and `tags` case-insensitively without network round-trips.

---

## 10. Upload Progress & Resume UX

`MemoryModal.jsx` tracks per-chunk progress (`chunk n / N`). If a network drop occurs, clicking **Retry** queries `GET .../chunks` and resumes encrypting/uploading from the first missing chunk index.
