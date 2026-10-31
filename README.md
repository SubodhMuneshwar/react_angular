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
*Building step-by-step from scratch.*
