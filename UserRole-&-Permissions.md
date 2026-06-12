# UserRole & Permission

## Purpose

`UserRole` and `Permission` work together to define the two-level authorization model in
Invenstar. `UserRole` is assigned to a user and determines which `Permission` values they
hold. `Permission` values are the fine-grained authorities checked at the individual
endpoint and service method level.

---

## Responsibilities

**`UserRole`**
- Defines the broad roles a user can hold (`USER`, `ADMIN`)
- Owns the mapping between a role and its set of permissions
- Exposes `getPermissions()` so `User.getAuthorities()` can resolve the full authority list

**`Permission`**
- Defines every discrete action a user can perform
- Grouped by domain — inventory operations and user management operations
- Used directly in `@PreAuthorize` annotations as `hasAuthority('PERMISSION_NAME')`

---

## UserRole

```java
public enum UserRole {

    USER(Set.of(
            Permission.INVENTORY_READ
    )),

    ADMIN(Set.of(
            Permission.INVENTORY_READ,
            Permission.INVENTORY_CREATE,
            Permission.INVENTORY_UPDATE,
            Permission.INVENTORY_DELETE,
            Permission.USER_READ,
            Permission.USER_CREATE,
            Permission.USER_UPDATE,
            Permission.USER_DELETE
    ));

    private final Set permissions;

    UserRole(Set permissions) {
        this.permissions = permissions;
    }

    public Set getPermissions() {
        return permissions;
    }
}
```

### Roles

| Role | Description |
| --- | --- |
| `USER` | Standard application user — read-only access to inventory |
| `ADMIN` | Full access — can manage all inventory items and all users |

---

## Permission

```java
public enum Permission {

    // Inventory permissions
    INVENTORY_READ,
    INVENTORY_CREATE,
    INVENTORY_UPDATE,
    INVENTORY_DELETE,

    // User management permissions
    USER_READ,
    USER_CREATE,
    USER_UPDATE,
    USER_DELETE
}
```

### Permission Reference

| Permission | Domain | `USER` | `ADMIN` | Typical Endpoint |
| --- | --- | --- | --- | --- |
| `INVENTORY_READ` | Inventory | ✅ | ✅ | `GET /api/v1/inventory/**` |
| `INVENTORY_CREATE` | Inventory | ❌ | ✅ | `POST /api/v1/inventory` |
| `INVENTORY_UPDATE` | Inventory | ❌ | ✅ | `PUT /api/v1/inventory/{id}` |
| `INVENTORY_DELETE` | Inventory | ❌ | ✅ | `DELETE /api/v1/inventory/{id}` |
| `USER_READ` | User Management | ❌ | ✅ | `GET /api/v1/admin/users` |
| `USER_CREATE` | User Management | ❌ | ✅ | `POST /api/v1/admin/users` |
| `USER_UPDATE` | User Management | ❌ | ✅ | `PUT /api/v1/admin/users/{id}` |
| `USER_DELETE` | User Management | ❌ | ✅ | `DELETE /api/v1/admin/users/{id}` |

---

## How They Connect

The chain from role → authorities works as follows:

```
UserRole.ADMIN
    └── getPermissions()
            └── [INVENTORY_READ, INVENTORY_CREATE, INVENTORY_UPDATE, INVENTORY_DELETE,
                 USER_READ, USER_CREATE, USER_UPDATE, USER_DELETE]
                    └── each mapped to SimpleGrantedAuthority(permission.name())
                            └── + SimpleGrantedAuthority("ROLE_ADMIN")
                                    └── full authority list returned by User.getAuthorities()
```

This happens inside `User.getAuthorities()` — see the [User](User) page for the
implementation detail.

---

## Usage in @PreAuthorize

Permissions are checked with `hasAuthority()`. Roles are checked with `hasRole()`.

```java
// Inventory controller examples
@GetMapping("/{id}")
@PreAuthorize("hasAuthority('INVENTORY_READ')")
public ResponseEntity getItem(@PathVariable UUID id) { ... }

@PostMapping
@PreAuthorize("hasAuthority('INVENTORY_CREATE')")
public ResponseEntity createItem(@RequestBody CreateItemRequest request) { ... }

@PutMapping("/{id}")
@PreAuthorize("hasAuthority('INVENTORY_UPDATE')")
public ResponseEntity updateItem(@PathVariable UUID id, ...) { ... }

@DeleteMapping("/{id}")
@PreAuthorize("hasAuthority('INVENTORY_DELETE')")
public ResponseEntity deleteItem(@PathVariable UUID id) { ... }

// User management controller examples
@GetMapping("/users")
@PreAuthorize("hasAuthority('USER_READ')")
public ResponseEntity<List> getAllUsers() { ... }

@DeleteMapping("/users/{id}")
@PreAuthorize("hasAuthority('USER_DELETE')")
public ResponseEntity deleteUser(@PathVariable UUID id) { ... }
```

> `@EnableMethodSecurity` must be present on `SecurityConfig` for `@PreAuthorize`
> to be active. See [SecurityConfig](SecurityConfig).

---

## Extending Roles or Permissions

### Adding a new permission

1. Add the value to `Permission`
2. Add it to the relevant role's `Set` in `UserRole`
3. Annotate the target endpoint or service method with `@PreAuthorize("hasAuthority('NEW_PERMISSION')")`

No other files need to change — `User.getAuthorities()` resolves permissions dynamically
from `UserRole.getPermissions()` at runtime.

### Adding a new role

1. Add the value to `UserRole` with its permission set
2. Assign the new role via `UserServiceImpl.changeRole()`
3. Add any new route-level rules to `SecurityConfig` if needed

---

## Notes

> **`Set.of()` is immutable.** The permission sets defined in `UserRole` cannot be
> modified at runtime. This is intentional — role definitions are a compile-time concern,
> not a runtime one.

> **`hasRole()` vs `hasAuthority()`** — `hasRole('ADMIN')` checks for `ROLE_ADMIN` in
> the authority list (the prefix is added automatically). `hasAuthority('INVENTORY_READ')`
> checks for the exact string. Use `hasRole()` in `SecurityConfig` for broad path rules,
> use `hasAuthority()` in `@PreAuthorize` for fine-grained method rules.

> **Adding a `MANAGER` role later** is straightforward — define its permission set in
> `UserRole`, and every endpoint already annotated with `@PreAuthorize` will
> automatically respect it with no further changes.