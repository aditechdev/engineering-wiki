---
title: JSON Web Tokens (JWT)
tags: [backend, auth, security, interview-favorite]
status: revised
last_revised: 2026-07-25
related: []
---

# 🔐 JWT

## ❓ Problem
Stateless auth: how does a server verify a request without a session store?
Solution: the client carries a signed, self-contained token.

## 📋 Prerequisites
- HMAC vs asymmetric signing
- Base64 encoding

## 🧠 Theory
A JWT is `header.payload.signature`, base64url-encoded and dot-separated.
The signature is computed over header+payload using an HMAC secret (HS256) or a
private key (RS256) — verification only needs the secret or public key, no DB hit.
The `exp` claim carries expiry — it's client-supplied but MUST be re-checked server-side.

## 🗺️ Diagram
```mermaid
sequenceDiagram
    Client->>Auth Server: POST /login
    Auth Server->>Client: JWT (signed)
    Client->>API: Authorization: Bearer <JWT>
    API->>API: Verify signature + exp
    API->>Client: 200 OK
```

## 💻 Code
```typescript
const payload = jwtService.verify(token, { secret: process.env.JWT_SECRET });
if (payload.exp < Date.now() / 1000) throw new UnauthorizedException();
```

## 🏗️ Real Example
At GoKhana's ONDC order service, we used short-lived JWTs (15 min) between internal
services, with a refresh token in an httpOnly cookie — this limits blast radius if
an access token leaks.

## 🎯 Interview Questions
**Q: Redis session vs JWT?**
A: JWT is stateless (no DB hit), Redis sessions are easy to revoke instantly. JWT
revocation needs a denylist — which reintroduces state anyway.

## ⚠️ Mistakes / Gotchas
- Forgot to check `exp` server-side once — trusted the client's clock instead. Never again.

## 📚 References
- RFC 7519

## 🔁 Revision Log
- 2026-07-25: First written
