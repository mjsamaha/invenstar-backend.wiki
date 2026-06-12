# RefreshTokenRepository

## Purpose

`RefreshTokenRepository` is the data access layer for the `RefreshToken` entity. It extends
Spring Data JPA's `JpaRepository` for standard CRUD operations and defines two custom
methods that support the token lookup and bulk deletion operations needed by
`RefreshTokenService`.

---

## Responsibilities

- Provides standard CRUD operations inherited from `JpaRepository`
- Exposes a token hash lookup used during refresh token verification
- Exposes a bulk delete operation used during logout and token rotation cleanup

---

## Interface Declaration

```java
@Repository
public interface RefreshTokenRepository extends JpaRepository<RefreshToken, UUID>
```

| Part | Purpose |
| --- | --- |
| `@Repository` | Marks this as a Spring-managed repository bean — also enables exception translation |
| `extends JpaRepository<RefreshToken, UUID>` | `RefreshToken` is the entity type, `UUID` is the primary key type |

---

## Inherited Methods (JpaRepository)

These are available without any additional code.

| Method | Description |
| --- | --- |
| `save(RefreshToken token)` | Insert or update a refresh token record |
| `findById(UUID id)` | Look up a token by primary key — returns `Optional<RefreshToken>` |
| `delete(RefreshToken token)` | Delete a specific token record |
| `deleteById(UUID id)` | Delete a token record by primary key |
| `existsById(UUID id)` | Check existence by primary key |
| `count()` | Total number of refresh token records |

---

## Custom Methods

```java
Optional<RefreshToken> findByToken(String token);

@Modifying
@Query("DELETE FROM RefreshToken rt WHERE rt.user = :user")
void deleteByUser(User user);
```

---

### findByToken

```java
Optional<RefreshToken> findByToken(String token);
```

| | |
| --- | --- |
| **Purpose** | Look up a refresh token record by its stored SHA-256 hash |
| **Called By** | `RefreshTokenService.verifyRefreshToken()`, `RefreshTokenService.revokeRefreshToken()` |
| **Parameter** | The SHA-256 hash of the raw token — never the raw token itself |
| **Returns** | `Optional<RefreshToken>` — empty if no matching hash exists in the database |

> The caller always passes the **hash** of the raw token, never the raw token.
> Hashing is handled by `RefreshTokenService.hash()` before this method is called.
> See [RefreshToken](RefreshToken) for the full security model.

---

### deleteByUser

```java
@Modifying
@Query("DELETE FROM RefreshToken rt WHERE rt.user = :user")
void deleteByUser(User user);
```

| | |
| --- | --- |
| **Purpose** | Bulk delete all refresh token records belonging to a given user |
| **Called By** | `RefreshTokenService.revokeAllUserTokens()` |
| **Parameter** | The `User` entity whose tokens should be deleted |
| **Returns** | `void` |

**Why `@Modifying`** — Spring Data requires this annotation on any `@Query` that
performs a write operation (INSERT, UPDATE, DELETE). Without it, Spring throws an
exception at runtime because it expects read-only behaviour from `@Query` by default.

**Why JPQL instead of a derived method name** — a derived method name like
`deleteByUser(User user)` would cause Spring Data to first fetch every matching
token record, then delete them one by one. The explicit JPQL `DELETE` query issues
a single `DELETE` statement to the database regardless of how many records exist,
which is significantly more efficient on logout.

---

## How Spring Data Resolves findByToken

Spring Data JPA derives the SQL query from the method name at startup. It maps the
`Token` segment to the `token` field on `RefreshToken`.

| Method | Field Resolved | Generated SQL (approximate) |
| --- | --- | --- |
| `findByToken` | `token` on `RefreshToken` | `SELECT * FROM refresh_tokens WHERE token = ?` |

Since `token` is marked `unique` in the database, this query will always return
at most one result.

---

## Relationship to Other Classes

| Class | Relationship |
| --- | --- |
| `RefreshToken` | The entity this repository manages |
| `RefreshTokenService` | The only class that calls this repository directly |
| `User` | Used as a parameter in `deleteByUser()` to scope the bulk delete |

---

## Dependencies

| Depends On | Why |
| --- | --- |
| `RefreshToken` | The entity type this repository manages |
| `User` | Parameter type for `deleteByUser()` |
| `JpaRepository` | Provides all standard CRUD operations |

---

## Notes

> **`findByToken` receives a hash, never a raw token.** The hashing step happens in
> `RefreshTokenService.hash()` before this method is ever called. This repository has
> no knowledge of raw tokens and should never be passed one directly.

> **`deleteByUser` vs `save()` with `isRevoked = true`** — bulk deletion is used
> here rather than marking tokens revoked because `revokeAllUserTokens()` is called
> on logout and user deactivation, where the records have no further use. Deleting
> keeps the `refresh_tokens` table clean. For single-token invalidation (rotation,
> individual logout), `isRevoked` is set to `true` via `save()` instead — this
> preserves the record for potential audit purposes.

> **No `@Transactional` here** — transaction boundaries are owned by
> `RefreshTokenService`. The `@Modifying` annotation on `deleteByUser` requires an
> active transaction to already exist at the point of call, which `RefreshTokenService`
> provides via its own `@Transactional` annotation.
