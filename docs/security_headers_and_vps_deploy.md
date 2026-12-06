# 🛡️ Security Headers & Linux VPS Deployment Guide

Production deployment architecture for running the `.NET 10` single-origin application behind **Caddy** on an Ubuntu Linux VPS.

---

## 1. Minimal `Caddyfile` Configuration

```caddyfile
vault.example.com {
    encode zstd gzip
    request_body {
        max_size 10MB
    }
    reverse_proxy 127.0.0.1:5000
}
```

### 1.1 Localhost-Only Kestrel Binding

Kestrel binds strictly to `http://127.0.0.1:5000` (firewalled from public interfaces via `ufw` allowing only `80/tcp`, `443/tcp`, `443/udp`, and SSH). Configure `ForwardedHeadersOptions` trusting only `IPAddress.Loopback` so per-IP rate limiting reads the real client IP safely.

---

## 2. Content-Security-Policy (CSP) Breakdown

| Directive | Value | Security Purpose |
| :--- | :--- | :--- |
| `default-src` | `'self'` | Blocks external origins by default |
| `script-src` | `'self'` *(+ `'wasm-unsafe-eval'` only if HEIC WASM requires it)* | Blocks injected inline/third-party scripts |
| `img-src` | `'self' blob: data:` | Allows decrypted image `blob:` URLs |
| `media-src` | `'self' blob:` | Allows decrypted video & voice note `blob:` playback |
| `worker-src` | `'self' blob:` | Allows dedicated Web Crypto worker |
| `connect-src` | `'self'` | Prevents JS exfiltration to third-party domains |
| `object-src` | `'none'` | Disables legacy plugins |
| `frame-ancestors` | `'none'` | Prevents clickjacking embeds |

---

## 3. Why `__Host-vault-session` Is Used

Browsers enforce three strict invariants on any cookie prefixed with `__Host-`:
1. Must be set with the `Secure` attribute over HTTPS.
2. Must **not** include a `Domain` attribute (preventing subdomain cookie injection).
3. Must set `Path=/`.

---

## 4. Per-IP Rate Limiting Policy

* `/api/vault/login` & `/api/vault/init`: Token bucket / fixed window of `5 attempts per 5 minutes` per client IP.
* `/api/vault/canary`: `30 requests per minute` per client IP.
* Authenticated chunk uploads: `240 requests per minute` (supports fast multi-chunk uploads).

---

## 5. VPS Filesystem Layout & Permissions

```text
/opt/mocuto-vault/          # App binaries & wwwroot (owned by root, read-only)
/var/lib/mocuto-vault/      # SQLite WAL DB & encrypted thumb cache (0700 mocuto:mocuto)
/var/tmp/mocuto-staging/    # Staged incoming upload chunks (0700 mocuto:mocuto)
/etc/mocuto-vault/env       # Environment secrets (0600 root:root, EnvironmentFile=)
```

### 5.1 `systemd` Service Hardening

Include `NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectSystem=strict`, `ProtectHome=true`, and explicit `ReadWritePaths=/var/lib/mocuto-vault /var/tmp/mocuto-staging` in `mocuto-vault.service`.

---

## 6. Required Environment Variables

| Variable | Purpose |
| :--- | :--- |
| `VAULT_SETUP_TOKEN` | One-time high-entropy token for `POST /api/vault/init` (remove after setup) |
| `GOOGLE_CLIENT_ID` | OAuth 2.0 Desktop/App Client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth 2.0 Client Secret |
| `GOOGLE_REFRESH_TOKEN` | Long-lived `drive.file` refresh token |
| `VAULT_DATA_DIR` | Persistent SQLite + cache directory |
| `VAULT_STAGING_DIR` | Temp chunk staging directory |

Once `POST /api/vault/init` succeeds and `vault.json` is stored in Drive, remove `VAULT_SETUP_TOKEN` from `/etc/mocuto-vault/env` so the setup code path is disabled by both configuration and database state.

---

## 7. Zero-Secret Logging Rules

* Never log request bodies, `Cookie` headers, `X-Setup-Token`, `authKey`, or query tokens.
* Log only `memoryId`, `role`, `chunkIndex`, HTTP status code, elapsed ms, and sanitized error categories.

---

## 8. Supply-Chain Verification

* Production builds use `npm.cmd ci` (honoring exact versions in `package-lock.json`).
* Run `npm.cmd audit --omit=dev` and `dotnet list package --vulnerable` prior to every release deployment.

---

## 9. Pre-Launch Checklist

- [ ] HTTPS active with valid TLS certificate via Caddy.
- [ ] Browser DevTools confirms zero CSP violations during photo, HEIC, video, and voice-note flows.
- [ ] `__Host-vault-session` cookie shows `HttpOnly`, `Secure`, and `SameSite=Strict`.
- [ ] Step 6 Disaster Recovery wipe-and-restore drill passed.
