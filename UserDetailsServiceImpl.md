# UserDetailsServiceImpl

## Purpose

`UserDetailsServiceImpl` is the bridge between Spring Security's authentication mechanism
and the Invenstar user database. Spring Security calls `loadUserByUsername()` during two
distinct moments — when verifying login credentials, and on every incoming request when
`JwtAuthFilter` validates a token. This class is responsible for fulfilling both lookups.

---

## Responsibilities

- Implements Spring Security's `UserDetailsService` interface
- Provides the single point of entry for loading a user from the database by username
- Returns the `User` entity directly since it already implements `UserDetails`
- Throws `UsernameNotFoundException` when no matching user is found — Spring Security
  handles this as an authentication failure automatically

---

## Class Declaration

```java
@Service
public class UserDetailsServiceImpl implements UserDetailsService
```

| Annotation | Purpose |
| --- | --- |
| `@Service` | Marks this as a Spring-managed bean available for injection into `SecurityConfig` |
| `implements UserDetailsService` | Satisfies the contract Spring Security requires to perform credential verification |

---

## Dependencies

```java
private final UserRepository userRepository;
```

| Dependency | Injected From | Purpose |
| --- | --- | --- |
| `UserRepository` | Spring Data JPA | Fetches the `User` entity by username from the database |

Constructor-injected — no field injection, no `@Autowired`.

---

## Constructor

```java
public UserDetailsServiceImplementation(UserRepository userRepository) {
    this.userRepository = userRepository;
}
```

---

## Methods

### loadUserByUsername

```java
@Override
@Transactional(readOnly = true)
public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException
```

| | |
| --- | --- |
| **Purpose** | Load a `User` from the database by username and return it as a `UserDetails` object |
| **Called By** | `DaoAuthenticationProvider` during login, `JwtAuthenticationFilter` on every authenticated request |
| **Returns** | The matching `User` entity — which implements `UserDetails` directly |
| **Throws** | `UsernameNotFoundException` if no user exists with the given username |

**Implementation:**

```java
return userRepository.findByUsername(username)
        .orElseThrow(() -> new UsernameNotFoundException(
                "No user found with username: " + username
        ));
```

**Why `readOnly = true`** — this method only ever reads from the database. Marking it
read-only signals to the connection pool that no write lock is needed, which is a
meaningful performance hint given how frequently this method is called.

---

## When Spring Calls This Method

This method is called in two distinct flows:

### Flow 1 — Login (credential verification)

```
POST /api/v1/auth/login
    └── AuthService.login()
            └── AuthenticationManager.authenticate()
                    └── DaoAuthenticationProvider
                            └── loadUserByUsername(username)   ← called here
                                    └── BCrypt.matches(raw, hashed)
                                            └── authentication success or failure
```

### Flow 2 — Every authenticated request (token validation)

```
Incoming request with Authorization: Bearer <token>
    └── JwtAuthenticationFilter.doFilterInternal()
            └── jwtService.extractUsername(token)
                    └── userDetailsService.loadUserByUsername(username)  ← called here
                            └── jwtService.isTokenValid(token, userDetails)
                                    └── SecurityContextHolder.setAuthentication()
```

---

## Relationship to Other Classes

| Class | Relationship |
| --- | --- |
| `UserRepository` | Called to fetch the `User` entity by username |
| `User` | Returned directly — implements `UserDetails` so no wrapping is needed |
| `DaoAuthenticationProvider` | Calls this during login via `AuthenticationManager` |
| `JwtAuthenticationFilter` | Calls this on every request to validate a JWT |
| `SecurityConfig` | Wires this into `DaoAuthenticationProvider` via `authenticationProvider()` bean |

---

## Notes

> **Why not use `UserService.getUserByUsername()` here?** `UserDetailsServiceImpl`
> depends only on `UserRepository` for a deliberate reason — it is a Spring Security
> infrastructure class, not a business logic class. Injecting `UserService` would
> create a layering violation and risk a circular dependency with `SecurityConfig`,
> which already depends on `UserDetailsServiceImpl`.

> **`UsernameNotFoundException` vs `IllegalArgumentException`** — this class throws
> `UsernameNotFoundException` (a Spring Security type) rather than
> `IllegalArgumentException` (used elsewhere in the user package). This is intentional
> — Spring Security catches `UsernameNotFoundException` internally and maps it to a
> proper `401 Unauthorized` response. Using the wrong exception type here would cause
> Spring to mishandle the authentication failure.

> **Single responsibility.** This class does exactly one thing — load a user by
> username. All business logic (uniqueness checks, password hashing, role changes)
> lives in `UserServiceImplementation`. Keeping these concerns separate makes both classes
> easier to test and reason about independently.
