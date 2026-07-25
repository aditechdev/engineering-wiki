---
title: JSON Web Tokens (JWT)
tags: [backend, auth, security, interview-favorite]
status: revised
last_revised: 2026-07-25
related: []
---

# JWT

## Problem
Stateless auth: server client ki request verify kaise kare bina session store ke?
Solution: client ek signed, self-contained token le jaata hai.

## Prerequisites
- HMAC vs asymmetric signing
- Base64 encoding

## Theory
JWT hota hai `header.payload.signature`, base64url-encoded, dot-separated.
Signature compute hota hai header+payload par HMAC secret (HS256) ya private key (RS256) se —
verify karne ke liye sirf secret/public key chahiye, DB hit nahi.
`exp` claim expiry batata hai — client-trusted lekin server pe MUST re-check hona chahiye.

## Diagram
```mermaid
sequenceDiagram
    Client->>Auth Server: POST /login
    Auth Server->>Client: JWT (signed)
    Client->>API: Authorization: Bearer <JWT>
    API->>API: Verify signature + exp
    API->>Client: 200 OK
```

## Code
```typescript
const payload = jwtService.verify(token, { secret: process.env.JWT_SECRET });
if (payload.exp < Date.now() / 1000) throw new UnauthorizedException();
```

## Real Example
GoKhana ke ONDC order service mein short-lived JWTs (15 min) use kiye internal services ke beech,
refresh token httpOnly cookie mein — blast radius limit karne ke liye agar access token leak ho.

## Interview Questions
**Q: Redis session vs JWT?**
A: JWT stateless hai (DB hit nahi), Redis session revoke karna easy hai. JWT revocation ke liye
denylist chahiye — jo state reintroduce kar deta hai.

## Mistakes / Gotchas
- `exp` server-side check nahi kiya ek baar — client ke clock pe trust kiya. Dobara nahi.

## References
- RFC 7519

## Revision Log
- 2026-07-25: First written
