# RefreshToken

## Purpose

`RefreshToken` is a JPA entity that represents a long-lived token stored in the database,
used to issue new access tokens after the short-lived JWT access token expires. Unlike the
access token which is stateless and self-contained, the refresh token's validity is
entirely controlled server-side — it can be revoked, rotated, or expired at any time
without waiting for a JWT to naturally expire.

---

## Responsibilities

- Persists refresh token records to the `refresh_tokens` table
- Stores only the SHA-256 hash of the raw token — never the raw token itself
- Tracks expiry and revocation state for every issued refresh token
- Maintains a foreign key relationship to the owning `User`
- Exposes convenience methods to check token validity without external logic

---

## Class Declaration

```java
@Entity
@Table(name = "refresh_tokens")
public class RefreshToken
```

| Annotation | Purpose |
| --- | --- |
| `@Entity` | Marks this class as a JPA-managed database entity |
| `@Table(name = "refresh_tokens")` | Maps explicitly to the `refresh_tokens` table |

---

## Fields

| Field | Column | Type | Constraints | Notes |
| --- | --- | --- | --- | --- |
| `id` | `id` | `UUID` | PK, not updatable, not null | Auto-generated via `GenerationType.UUID` |
| `token` | `token` | `String` | Not null, unique, max 255 | SHA-256 hash of the raw token — never the raw value |
| `user` | `user_id` | `User` | Not null, FK → `users.user_id` | The user this token belongs to |
| `expiresAt` | `expires_at` | `LocalDateTime` | Not null | Point in time after which the token is no longer valid |
| `isRevoked` | `is_revoked` | `boolean` | Not null, default false | Explicitly invalidated tokens — set on logout or rotation |
| `createdAt` | `created_at` | `LocalDateTime` | Not updatable | Set once on first persist via `@PrePersist` |

---

## Constructors

### Default Constructor

```java
public RefreshToken()
```

Required by JPA. Never call this manually in application code — use the parameterized
constructor.

### Parameterized Constructor

```java
public RefreshToken(String token, User user, LocalDateTime expiresAt)
```

Used by `RefreshTokenService.createRefreshToken()` when persisting a new token.
`isRevoked` defaults to `false` and `createdAt` is set automatically via `@PrePersist`.

---

## Lifecycle Hook

```java
@PrePersist
protected void onCreate()
```

| Hook | Fires When | What It Does |
| --- | --- | --- |
| `@PrePersist` | Before first `INSERT` | Sets `createdAt` to `LocalDateTime.now()` |

`createdAt` is never set manually — the hook owns it entirely.

---

## Convenience Methods

These methods keep validity logic self-contained on the entity, so service
layer code stays readable.

### isExpired

```java
public boolean isExpired() {
    return LocalDateTime.now().isAfter(expiresAt);
}
```

| | |
| --- | --- |
| **Returns** | `true` if the current time is past `expiresAt` |
| **Used By** | `isValid()`, `RefreshTokenService.verifyRefreshToken()` |

---

### isValid

```java
public boolean isValid() {
    return !isRevoked && !isExpired();
}
```

| | |
| --- | --- |
| **Returns** | `true` only if the token is neither revoked nor expired |
| **Used By** | `RefreshTokenService.verifyRefreshToken()` |

This single method replaces a repeated two-condition check across the service layer.
Instead of scattering `!token.isRevoked() && !token.isExpired()` everywhere,
callers simply call `token.isValid()`.

---

## Relationship to User

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id", nullable = false)
private User user;
```

| Decision | Reason |
| --- | --- |
| `@ManyToOne` | One user can have multiple refresh tokens across devices or sessions |
| `FetchType.LAZY` | The full `User` object is not always needed when loading a token — lazy loading avoids an unnecessary JOIN |
| `@JoinColumn(name = "user_id")` | Maps the FK column explicitly to `user_id` in the `refresh_tokens` table |

---

## Token Security Model

The raw token is **never stored in the database**. The flow is:

```
RefreshTokenService.createRefreshToken()
    └── UUID.randomUUID()              → raw token (returned to client)
            └── SHA-256 hash           → stored in refresh_tokens.token
                    └── client stores raw, DB stores hash
```

On verification:

```
RefreshTokenService.verifyRefreshToken(rawToken)
    └── SHA-256 hash(rawToken)
            └── findByToken(hash)      → lookup in DB
                    └── isValid()      → expiry + revocation check
```

If the database is ever breached, the attacker gets only hashes — useless without
the raw tokens that only the client holds.

---

## Relationship to Other Classes

| Class | Relationship |
| --- | --- |
| `User` | Many-to-one — each token belongs to exactly one user |
| `RefreshTokenRepository` | Persists, looks up, and deletes `RefreshToken` records |
| `RefreshTokenService` | Owns the full token lifecycle — create, verify, rotate, revoke |

---

## Notes

> **`isRevoked` vs expired** — these are two distinct invalid states. Expired tokens
> failed passively due to time. Revoked tokens were actively invalidated — on logout,
> on token rotation, or when an admin disables a user. Both are checked together
> by `isValid()`.

> **Why not store the raw token?** Refresh tokens are long-lived and high value. If
> the database were compromised, raw tokens would give an attacker persistent access
> to every active session. Storing only the SHA-256 hash means the DB records are
> useless without the raw values held only by clients.

> **`FetchType.LAZY` on `user`** — the `User` entity is only loaded from the database
> when `getUser()` is explicitly called. In `RefreshTokenService.verifyRefreshToken()`
> the user is accessed to build the response, so the extra query fires there — but
> not in revocation flows where the user object is never needed.

> **No `@PreUpdate` hook** — refresh tokens are never updated after creation except
> for the `isRevoked` flag. There is no `updatedAt` field because the only meaningful
> state change is revocation, which is tracked by `isRevoked` directly.
