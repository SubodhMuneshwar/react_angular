# Timeline — React 19 Frontend (`@react/`)

Primary client-side interface and local cryptographic engine for **Timeline**, built with **React 19.3.1** and **Vite 8.3.5**.

---

## 📁 Frontend Structure

* `src/components/`: Pure functional UI components (`Header`, `MemoryCard`, `MemoryModal`, `Toast`, `MilestonesRibbon`).
* `src/hooks/`: Custom state and API hooks (`useMemories`, `useDebounce`) with Web Crypto `AES-256-GCM` encryption.
* `src/App.jsx`: Root timeline layout and view orchestration.

---

## 🚀 Scripts

```powershell
# Start Vite dev server with HMR
npm.cmd run dev

# Run ESLint 10 (including React Hooks rules)
npm.cmd run lint

# Build production bundle
npm.cmd run build
```
