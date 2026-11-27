# 📡 REST API Payload & Error Reference

Detailed request/response contracts, status codes, headers, and ProblemDetails error envelopes for the `.NET 10` backend.

---

## 1. Authentication & Mutating Request Headers

* **Session Cookie**: `__Host-vault-session=<opaque-256bit-base64url>; Path=/; Secure; HttpOnly; SameSite=Strict`
* **CSRF Header**: Every `POST`, `PUT`, and `DELETE` on authenticated routes must include `X-Vault-CSRF: 1`. Missing headers return `403 Forbidden`.
