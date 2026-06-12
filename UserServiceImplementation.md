# UserServiceImplementation

## Purpose

`UserServiceImplementation` is the concrete implementation of the `UserService` interface. It owns
all user-related business logic — uniqueness validation, password hashing, persistence,
and account state management. It is the only class in the application that writes to the
`users` table directly through `UserRepository`.

---

## Responsibilities

- Implements every method defined in the `UserService` contract
- Enforces username and email uniqueness before any write operation
- Delegates password hashing to `PasswordEncoder` — never stores raw passwords
- Manages account state via `user_enabled` flag (soft disable/enable)
- Delegates all database access to `UserRepository`

---

## Class Declaration

```java
@Service
public class UserServiceImplementationimplements UserService
```

| Annotation | Purpose |
| --- | --- |
| `@Service` | Marks this as a Spring-managed service bean — enables component scanning and exception translation |

---

## Dependencies

```java
private final UserRepository userRepository;
private final PasswordEncoder passwordEncoder;
```

| Dependency | Injected From | Purpose |
| --- | --- | --- |
| `UserRepository` | Spring Data JPA | All reads and writes to the `users` table |
| `PasswordEncoder` | `SecurityConfig` bean | BCrypt hashing before any password is persisted |

Both are constructor-injected — no field injection, no `@Autowired`.

---

## Constructor

```java
public UserServiceImplementation(UserRepository userRepository, PasswordEncoder passwordEncoder) {
    this.userRepository  = userRepository;
    this.passwordEncoder = passwordEncoder;
}
```

Constructor injection makes this class fully testable without a Spring context — pass a
`NoOpPasswordEncoder` and an in-memory repository mock in unit tests.

---

## Method Implementations

### registerUser

```java
@Transactional
public User registerUser(String user_username, String user_email, String user_raw_password)
```

**Flow:**

```
1. existsByUsername()     → throw if username already taken
2. existsByUserEmail()    → throw if email already registered
3. new User(...)          → construct with hashed password + default role USER
4. userRepository.save()  → persist and return
```

| Step | Detail |
| --- | --- |
| Uniqueness check | Both username and email checked before any write |
| Password | Hashed via `passwordEncoder.encode()` before passing to constructor |
| Default role | Always `UserRole.USER` — role elevation is a separate admin operation |
| Transaction | `@Transactional` — rolls back if save fails after validation passes |

---

### getUserById

```java
@Transactional(readOnly = true)
public User getUserById(UUID id)
```

Delegates to `userRepository.findById()`. Throws `IllegalArgumentException` if not found.
`readOnly = true` signals no write lock is needed — gives the connection pool a
performance hint.

---

### getUserByUsername

```java
@Transactional(readOnly = true)
public User getUserByUsername(String user_username)
```

Delegates to `userRepository.findByUsername()`. Throws `IllegalArgumentException` if not
found. Used when resolving a user by username outside of the Spring Security auth flow.

> For authentication specifically, Spring Security calls
> `UserDetailsServiceImpl.loadUserByUsername()` directly — not this method.

---

### updateEmail

```java
@Transactional
public User updateEmail(UUID id, String user_email)
```

**Flow:**

```
1. existsByUserEmail()   → throw if new email already in use
2. getUserById()         → load existing user or throw
3. setUser_email()       → apply the change
4. userRepository.save() → persist — @PreUpdate fires, refreshing user_updated_at
```

---

### updatePassword

```java
@Transactional
public User updatePassword(UUID id, String user_raw_password)
```

**Flow:**

```
1. getUserById()                        → load existing user or throw
2. passwordEncoder.encode(raw)          → hash the new password
3. setUser_password(hashed)             → apply the change
4. userRepository.save()                → persist
```

The raw password never touches the database — only the BCrypt hash is stored.

---

### deactivateUser

```java
@Transactional
public void deactivateUser(UUID id)
```

Sets `user_enabled = false` and saves. From this point:

- `User.isEnabled()` returns `false`
- Spring Security rejects this user at the `UserDetailsService` load step
- Any new token validation for this user will fail

> Pair with `RefreshTokenService.revokeAllUserTokens()` to immediately kill
> active sessions rather than waiting for tokens to expire naturally.

---

### reactivateUser

```java
@Transactional
public void reactivateUser(UUID id)
```

Sets `user_enabled = true` and saves. The user can authenticate again immediately
on their next login attempt.

---

### changeRole

```java
@Transactional
public User changeRole(UUID id, UserRole user_role)
```

Assigns a new `UserRole` to an existing user and saves. The new authority set
takes effect on the user's **next login** — the current access token still carries
the old role in its JWT claims until it expires naturally.

> For immediate role enforcement, revoke all refresh tokens via
> `RefreshTokenService.revokeAllUserTokens()` to force re-authentication.

---

## Transaction Summary

| Method | Transaction | Reason |
| --- | --- | --- |
| `registerUser()` | `@Transactional` | Write — rolls back on failure |
| `getUserById()` | `@Transactional(readOnly = true)` | Read only — no write lock needed |
| `getUserByUsername()` | `@Transactional(readOnly = true)` | Read only — no write lock needed |
| `updateEmail()` | `@Transactional` | Write — rolls back on failure |
| `updatePassword()` | `@Transactional` | Write — rolls back on failure |
| `deactivateUser()` | `@Transactional` | Write — rolls back on failure |
| `reactivateUser()` | `@Transactional` | Write — rolls back on failure |
| `changeRole()` | `@Transactional` | Write — rolls back on failure |

---

## Error Handling

All not-found and conflict cases throw `IllegalArgumentException` with a descriptive
message. These propagate up to the controller layer.

| Scenario | Exception Message |
| --- | --- |
| Username already taken | `"Username already taken: {username}"` |
| Email already registered | `"Email already registered: {email}"` |
| User not found by ID | `"User not found: {id}"` |
| User not found by username | `"User not found: {username}"` |
| Email already in use on update | `"Email already in use: {email}"` |

> In a future iteration, replace `IllegalArgumentException` with custom domain
> exceptions and a `@ControllerAdvice` handler for clean HTTP error responses.
> See the [UserService](UserService) notes for more detail.

---

## Notes

> **`@Service` on the implementation, not the interface.** Spring instantiates
> `UserServiceImplementation` and injects it wherever `UserService` is declared. The interface
> itself has no Spring annotations.

> **`getUserById()` is reused internally.** `updateEmail()`, `updatePassword()`,
> `deactivateUser()`, `reactivateUser()`, and `changeRole()` all call `getUserById()`
> internally rather than duplicating the repository call and null check.

> **`@PreUpdate` owns `user_updated_at`.** None of the update methods set the timestamp
> manually — the JPA lifecycle hook on `User` handles it automatically on every save.
