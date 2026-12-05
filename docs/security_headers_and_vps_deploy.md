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
