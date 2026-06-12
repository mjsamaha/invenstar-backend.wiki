# User


**Date Created: 2026-05-11**

**Date Updated:**

---

## Purpose

The `User` class is the central domain entity of Invenstar. It represents an application user
persisted in the `users` database table, and simultaneously acts as the security principal that
Spring Security uses to authenticate and authorize every request by implementing `UserDetails`.

---

## Responsibilities

- Defines and persists all user-related fields to the database via JPA
- Implements Spring Security's `UserDetails` interface so the entity can be used directly in the security filter chain
- Exposes role and permission-based authorities for both route-level and method-level authorization
- Automatically manages `user_created_at` and `user_updated_at` timestamps via JPA lifecycle hooks

---

## Class Declaration

```java
@Entity
@Table(name = "users")
public class User implements UserDetails
```

| Annotation | Purpose |
| --- | --- |
| `@Entity` | Marks this class as a JPA-managed database entity |
| `@Table(name = "users")` | Maps to the `users` table explicitly, avoids naming conflicts |
| `implements UserDetails` | Allows Spring Security to use `User` directly as its security principal |

---

## Fields

| Field | Column | Type | Constraints | Notes |
| --- | --- | --- | --- | --- |
| `user_id` | `user_id` | `UUID` | PK, not updatable, not null | Auto-generated via `GenerationType.UUID` |
| `user_username` | `user_username` | `String` | Unique, not null, max 50 | Used as the Spring Security identity key |
| `user_email` | `user_email` | `String` | Unique, not null, max 100 | |
| `user_password` | `user_password` | `String` | Not null | Always stored BCrypt-hashed, never raw |
| `user_role` | `user_role` | `UserRole` | Not null, stored as String | Drives both role and permission authorities |
| `user_enabled` | `user_enabled` | `boolean` | Not null | Controls `isEnabled()` — false blocks all auth |
| `user_created_at` | `user_created_at` | `LocalDateTime` | Not updatable | Set once on first persist via `@PrePersist` |
| `user_updated_at` | `user_updated_at` | `LocalDateTime` | Not null | Refreshed on every update via `@PreUpdate` |

---

## Constructors

### Default Constructor

```java
public User()
```

Required by JPA. Never call this manually in application code — use the parameterized constructor.

### Parameterized Constructor

```java
public User(String user_username, String user_email, String user_password, UserRole user_role)
```

Used by `UserServiceImpl.registerUser()` when creating a new user. `user_enabled` defaults
to `false` unless explicitly set — make sure to set it to `true` on registration if you want
the account immediately active.

---

## Lifecycle Hooks

```java
@PrePersist
protected void onCreate()

@PreUpdate
protected void onUpdate()
```

| Hook | Fires When | What It Does |
| --- | --- | --- |
| `@PrePersist` | Before first `INSERT` | Sets both `user_created_at` and `user_updated_at` to `LocalDateTime.now()` |
| `@PreUpdate` | Before every `UPDATE` | Refreshes `user_updated_at` to `LocalDateTime.now()` |

Timestamps are never set manually in service code — the hooks own them entirely.

---

## UserDetails Implementation

These methods are called by Spring Security internally — you never call them directly in
application code.

| Method | Returns | Notes |
| --- | --- | --- |
| `getAuthorities()` | Role + all permissions as `GrantedAuthority` | See breakdown below |
| `getUsername()` | `user_username` | Spring uses this as the unique identity key |
| `getPassword()` | `user_password` | BCrypt hash — compared by `DaoAuthenticationProvider` |
| `isEnabled()` | `user_enabled` | `false` blocks this user at the `UserDetailsService` load step |
| `isAccountNonExpired()` | `true` | Hardcoded — extend later if account expiry is needed |
| `isAccountNonLocked()` | `true` | Hardcoded — extend later for login-attempt lockout |
| `isCredentialsNonExpired()` | `true` | Hardcoded — extend later for password rotation policies |

---

## getAuthorities() Detail

```java
@Override
public Collection getAuthorities() {
    List authorities = new ArrayList<>(
        user_role.getPermissions().stream()
            .map(permission -> new SimpleGrantedAuthority(permission.name()))
            .toList()
    );
    authorities.add(new SimpleGrantedAuthority("ROLE_" + user_role.name()));
    return authorities;
}
```

---

## Dependencies

This class has no injected dependencies. It is a pure JPA entity and `UserDetails`
implementation — all logic is self-contained.

| Depends On | Why |
| --- | --- |
| `UserRole` | Drives `getAuthorities()` and role-based access |
| `Permission` | Resolved transitively through `UserRole.getPermissions()` |

---

## Notes

> **Never store a raw password.** `user_password` must always be set via
> `passwordEncoder.encode()` in `UserServiceImpl` before the entity is saved.

> **Disabling a user** is done by setting `user_enabled = false`. Spring Security's
> `isEnabled()` check will reject this user on the next request. The refresh token should
> also be revoked manually via `RefreshTokenService.revokeAllUserTokens()`.

> **`user_id` has no setter.** The primary key is assigned once by JPA on insert
> and must never be changed.
