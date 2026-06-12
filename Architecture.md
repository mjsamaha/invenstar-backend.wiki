# Package Overview

**Date Created: 2026-06-11**

**Date Updated: **

---

```
│
├── User Package
│   ├── User                      ← entity + UserDetails breakdown
│   ├── UserRole & Permission     ← enum relationships
│   ├── UserRepository            ← query method reference
│   ├── UserService               ← interface contract
│   ├── UserServiceImpl           ← implementation decisions
│   ├── UserDetailsServiceImpl    ← Spring Security integration
│   ├── RefreshToken              ← entity breakdown
│   └── RefreshTokenRepository    ← query method reference
│
├── Auth Package
│   ├── AuthService               ← register/login/refresh/logout flows
│   ├── AuthController            ← endpoint reference (method, path, body, response)
│   ├── RefreshTokenService       ← token lifecycle (create/verify/rotate/revoke)
│   └── DTOs                      ← one page covering all 5 DTOs
│
├── Config Package
│   ├── JwtService                ← token generation + validation reference
│   ├── JwtAuthFilter             ← filter chain walkthrough
│   └── SecurityConfig            ← rules, CORS, beans
│
```