# 🎨 React 19 Crypto Web Worker & Media Pipeline

Architecture guide for keeping cryptographic keys isolated inside a dedicated Web Worker while delivering smooth gallery scrolling, HEIC conversion, and voice notes.

---

## 1. Why Cryptography Lives in a Dedicated Web Worker

1. **UI Responsiveness**: `600,000` PBKDF2 iterations and `4 MiB` AES-GCM chunk loops never block React rendering or scroll frames.
2. **Key Containment**: The non-extractable `DEK` `CryptoKey` and `K_auth` live inside worker module scope—UI components only send typed request messages and receive decrypted `ArrayBuffer` transfers.

---

## 2. Zero-Copy `postMessage` Protocol

All binary buffers crossing between React and `crypto.worker.js` use the `Transferable` list (`worker.postMessage(msg, [buffer])`) so `4 MiB` chunks transfer ownership in O(1) without cloning RAM.
