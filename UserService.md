# UserService

## Purpose

`UserService` is the interface that defines the contract for all user-related business
operations in Invenstar. It acts as the boundary between the auth layer and the user
domain — callers depend on this interface, never on the implementation directly.

---

## Responsibilities

- Defines the public API for user registration, lookup, update, and deactivation
- Enforces the dependency inversion principle — callers program to the interface,
  not to `UserServiceImpl`
- Keeps the auth layer decoupled from persistence details

---

## Interface Declaration

```java
public interface UserService
```

No Spring annotations belong on the interface itself. `@Service` lives on
`UserServiceImpl` — the interface is a pure contract.

---

## Method Contract

### registerUser

```java
User registerUser(String user_username, String user_email, String user_raw_password);
```

| | |
| --- | --- |
| **Purpose** | Validates uniqueness, hashes the password, and persists a new user |
| **Called By** | `AuthService.register()` |
| **Returns** | The saved `User` entity |
| **Throws** | `IllegalArgumentException` if username or email is already taken |

---

### getUserById

```java
User getUserById(UUID id);
```

| | |
| --- | --- |
| **Purpose** | Fetches a single user by their primary key |
| **Called By** | Any service or controller that needs to resolve a user by ID |
| **Returns** | The matching `User` entity |
| **Throws** | `IllegalArgumentException` if no user exists with that ID |

---

### getUserByUsername

```java
User getUserByUsername(String user_username);
```

| | |
| --- | --- |
| **Purpose** | Fetches a single user by their username |
| **Called By** | Any service or controller that needs to resolve a user by username |
| **Returns** | The matching `User` entity |
| **Throws** | `IllegalArgumentException` if no user exists with that username |

---

### updateEmail

```java
User updateEmail(UUID id, String user_email);
```

| | |
| --- | --- |
| **Purpose** | Updates the email address for an existing user after checking uniqueness |
| **Called By** | User profile update flows |
| **Returns** | The updated `User` entity |
| **Throws** | `IllegalArgumentException` if the new email is already in use |

---

### updatePassword

```java
User updatePassword(UUID id, String user_raw_password);
```

| | |
| --- | --- |
| **Purpose** | Hashes and replaces the password for an existing user |
| **Called By** | Password change flows |
| **Returns** | The updated `User` entity |
| **Throws** | `IllegalArgumentException` if no user exists with that ID |

> The raw password is never stored. Hashing is handled inside `UserServiceImpl`
> via `PasswordEncoder` before the entity is saved.

---

### deactivateUser

```java
void deactivateUser(UUID id);
```

| | |
| --- | --- |
| **Purpose** | Sets `user_enabled = false`, blocking all future authentication for this user |
| **Called By** | Admin user management flows |
| **Returns** | `void` |
| **Throws** | `IllegalArgumentException` if no user exists with that ID |

> This is a soft disable — the user record is never deleted. Spring Security's
> `isEnabled()` check will reject the user on their next request automatically.
> Pair this with `RefreshTokenService.revokeAllUserTokens()` to immediately
> invalidate active sessions.

---

### reactivateUser

```java
void reactivateUser(UUID id);
```

| | |
| --- | --- |
| **Purpose** | Sets `user_enabled = true`, restoring authentication access for this user |
| **Called By** | Admin user management flows |
| **Returns** | `void` |
| **Throws** | `IllegalArgumentException` if no user exists with that ID |

---

### changeRole

```java
User changeRole(UUID id, UserRole user_role);
```

| | |
| --- | --- |
| **Purpose** | Assigns a new role to an existing user, changing their authority set |
| **Called By** | Admin role management flows |
| **Returns** | The updated `User` entity |
| **Throws** | `IllegalArgumentException` if no user exists with that ID |

> Role changes take effect on the user's **next login**. The current access token
> still carries the old role in its claims until it expires. If immediate effect is
> needed, also call `RefreshTokenService.revokeAllUserTokens()` to force
> re-authentication.

---

## Method Summary

| Method | Returns | Throws | Called By |
| --- | --- | --- | --- |
| `registerUser()` | `User` | `IllegalArgumentException` | `AuthService` |
| `getUserById()` | `User` | `IllegalArgumentException` | Service / Controller layer |
| `getUserByUsername()` | `User` | `IllegalArgumentException` | Service / Controller layer |
| `updateEmail()` | `User` | `IllegalArgumentException` | Profile update flows |
| `updatePassword()` | `User` | `IllegalArgumentException` | Password change flows |
| `deactivateUser()` | `void` | `IllegalArgumentException` | Admin flows |
| `reactivateUser()` | `void` | `IllegalArgumentException` | Admin flows |
| `changeRole()` | `User` | `IllegalArgumentException` | Admin flows |

---

## Dependencies

| Depends On | Why |
| --- | --- |
| `User` | Return type for all read and write operations |
| `UserRole` | Parameter type for `changeRole()` |

---

## Notes

> **Program to the interface.** Any class that needs user operations should inject
> `UserService`, never `UserServiceImpl` directly. This keeps the dependency graph
> clean and makes the implementation swappable without touching callers.

> **Error handling strategy.** All methods throw `IllegalArgumentException` for not-found
> or conflict cases. In a future iteration these should be replaced with custom
> domain exceptions (e.g. `UserNotFoundException`, `EmailAlreadyInUseException`) for
> cleaner HTTP error mapping in a `@ControllerAdvice` handler.
