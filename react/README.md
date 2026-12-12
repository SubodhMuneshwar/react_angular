# GoBlu — React 19 Frontend (`@react/`)

Client-side interface and Web Crypto E2EE engine for **GoBlu**, built with **React 19.3.1** and **Vite 8.3.5**.

---

## 📁 Planned Frontend Structure

* `src/components/`: Pure functional UI components (`VaultLockScreen`, `Header`, `MemoryCard`, `MemoryModal`, `LightboxModal`, `Toast`).
* `src/crypto/`: Native Web Crypto worker & helpers (`PBKDF2`, `HKDF`, `AES-256-GCM` `MV01` chunking, `.heic` ➔ `JPEG` thumbnail normalization).
* `src/hooks/`: Custom state & transport hooks (`useVault`, `useMemories`, `useEncryptedAsset`, `useDebounce`).

---

## 🚀 Scripts

```powershell
npm.cmd run dev
npm.cmd run lint
npm.cmd run build
```
