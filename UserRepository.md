# UserRepository

## Purpose

`UserRepository` is the data access layer for the `User` entity. It extends Spring Data JPA's
`JpaRepository`, which provides all standard CRUD operations out of the box. The custom methods
defined here support the specific lookup and existence checks needed by `UserServiceImpl` and
`UserDetailsServiceImpl`.

---

## Responsibilities

- Provides standard CRUD operations inherited from `JpaRepository`
- Exposes username and email lookups used during authentication and registration
- Exposes existence checks used to enforce uniqueness before saving a new user

---

## Interface Declaration

```java
@Repository
public interface UserRepository extends JpaRepository<User, UUID>
```

| Part | Purpose |
| --- | --- |
| `@Repository` | Marks this as a Spring-managed repository bean — also enables exception translation |
| `extends JpaRepository<User, UUID>` | `User` is the entity type, `UUID` is the primary key type |

---

## Inherited Methods (JpaRepository)

These are available without any additional code.

| Method | Description |
| --- | --- |
| `save(User user)` | Insert or update a user record |
| `findById(UUID id)` | Look up a user by primary key — returns `Optional<User>` |
| `findAll()` | Return all users |
| `deleteById(UUID id)` | Hard delete by primary key |
| `existsById(UUID id)` | Check existence by primary key |
| `count()` | Total number of user records |

> Hard deletes via `deleteById()` should be avoided in application code. Use
> `UserServiceImpl.deactivateUser()` instead to preserve audit history.

---

## Custom Methods

```java
Optional<User> findByUsername(String user_username);

Optional<User> findByUserEmail(String user_email);

boolean existsByUsername(String user_username);

boolean existsByUserEmail(String user_email);
```

### Method Reference

| Method | Returns | Used By | Purpose |
| --- | --- | --- | --- |
| `findByUsername(String)` | `Optional<User>` | `UserDetailsServiceImpl`, `UserServiceImpl` | Load a user by username for authentication or lookup |
| `findByUserEmail(String)` | `Optional<User>` | `UserServiceImpl` | Look up a user by email |
| `existsByUsername(String)` | `boolean` | `UserServiceImpl.registerUser()` | Check username uniqueness before registration |
| `existsByUserEmail(String)` | `boolean` | `UserServiceImpl.registerUser()`, `updateEmail()` | Check email uniqueness before registration or update |

---

## How Spring Data Resolves These Methods

Spring Data JPA derives the SQL query from the method name at startup. It maps method name
segments to entity properties via their getter names.

| Method | Getter Resolved | Generated SQL (approximate) |
| --- | --- | --- |
| `findByUsername` | `getUsername()` on `User` | `SELECT * FROM users WHERE user_username = ?` |
| `findByUserEmail` | `getUser_email()` on `User` | `SELECT * FROM users WHERE user_email = ?` |
| `existsByUsername` | `getUsername()` on `User` | `SELECT COUNT(*) > 0 FROM users WHERE user_username = ?` |
| `existsByUserEmail` | `getUser_email()` on `User` | `SELECT COUNT(*) > 0 FROM users WHERE user_email = ?` |

> Spring Data resolves `findByUsername` against `getUsername()` — the `UserDetails`
> method on `User` — which maps to the `user_username` column. If this method name
> ever causes a `PropertyReferenceException` at startup, verify that `getUsername()`
> is present and correctly returns `user_username`.

---

## Dependencies

| Depends On | Why |
| --- | --- |
| `User` | The entity this repository manages |
| `JpaRepository` | Provides all standard CRUD operations |

---

## Notes

> **`Optional<User>` return type** — all single-entity lookups return `Optional` rather
> than a raw `User`. Callers in `UserServiceImpl` and `UserDetailsServiceImpl` are
> responsible for handling the empty case via `.orElseThrow()`.

> **No `@Modifying` queries here** — all writes go through `save()`. Bulk deletes for
> refresh tokens use `@Modifying` in `RefreshTokenRepository`, not here.

> **No `@Transactional` here** — transaction boundaries are owned by the service layer
> (`UserServiceImpl`). Spring Data's default behaviour is to wrap each repository
> call in its own transaction if no outer transaction exists, which is sufficient for
> single-operation calls.
