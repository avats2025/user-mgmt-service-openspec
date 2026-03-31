# Implementation Tasks: User Management Service

- [ ] Define User, Role, and UserRole data models (clarify field types/invariants as needed)
- [ ] Implement UserRepository and RoleRepository for PostgreSQL
- [ ] Create UserController with endpoints:
  - [ ] POST /api/users (register)
  - [ ] GET /api/users/me (fetch profile)
  - [ ] PUT /api/users/me (update profile)
- [ ] Create AuthController with endpoints:
  - [ ] POST /api/auth/login (OAuth2/OIDC login)
  - [ ] POST /api/auth/logout (logout)
- [ ] Create RoleController with endpoints:
  - [ ] GET /api/users/{id}/roles (get roles)
  - [ ] POST /api/users/{id}/roles (assign roles)
- [ ] Implement JWT-based authentication middleware
- [ ] Integrate OAuth2/OIDC client for external Identity Provider
- [ ] Implement RBAC middleware for role enforcement
- [ ] Add input validation and error handling for all endpoints
- [ ] Configure API Gateway routing for all endpoints
- [ ] Implement logging and basic metrics for authentication and role assignment flows
- [ ] Add retry logic for external Identity Provider integration (where appropriate)
- [ ] Write unit and integration tests for all controllers and services
- [ ] Document API endpoints and usage
- [ ] TODO: Clarify detailed data model fields and invariants with domain experts
- [ ] TODO: Add related feature IDs when available

---