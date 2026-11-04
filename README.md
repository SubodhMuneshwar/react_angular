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
- [ ] **Phase 1 — React UI & Hooks**: Build `Header`, `MemoryCard`, `MemoryModal`, `useMemories`, and `useDebounce`.
- [ ] **Phase 2 — Client-Side E2EE**: Implement Web Crypto `PBKDF2` key derivation and `AES-256-GCM` media encryption/decryption.
- [ ] **Phase 3 — .NET 10 API & Google Drive Storage**: Build `MemoriesController`, `MemoryService`, and Google Drive v3 `IStorageProvider`.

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
*Building step-by-step from scratch.*
