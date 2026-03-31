# User Management Service — Specification

## Purpose
To provide secure, reliable, and standards-compliant user lifecycle management, including registration, authentication, session handling, profile management, and RBAC-based authorization.

---

### Requirement 1: User Registration
#### Scenario: Register a New User
**Given** a valid registration payload,  
**When** a POST request is made to `/api/users`,  
**Then** the service SHALL create a new user record in PostgreSQL and return a success response.

---

### Requirement 2: User Authentication (OAuth2/OIDC)
#### Scenario: Authenticate User
**Given** valid credentials and OAuth2/OIDC flow,  
**When** a POST request is made to `/api/auth/login`,  
**Then** the service SHALL authenticate the user via the external Identity Provider, issue a JWT, and establish a session.

---

### Requirement 3: Session Termination
#### Scenario: Logout User
**Given** a valid session,  
**When** a POST request is made to `/api/auth/logout`,  
**Then** the service SHALL invalidate the session and JWT.

---

### Requirement 4: Profile Management
#### Scenario: Fetch Current User Profile
**Given** a valid JWT,  
**When** a GET request is made to `/api/users/me`,  
**Then** the service SHALL return the authenticated user's profile.

#### Scenario: Update Current User Profile
**Given** a valid JWT and update payload,  
**When** a PUT request is made to `/api/users/me`,  
**Then** the service SHALL update the user's profile in PostgreSQL.

---

### Requirement 5: Role Management (RBAC)
#### Scenario: Get User Roles
**Given** a valid JWT and user ID,  
**When** a GET request is made to `/api/users/{id}/roles`,  
**Then** the service SHALL return the roles assigned to the specified user.

#### Scenario: Assign Roles to User
**Given** a valid JWT with admin privileges and a user ID,  
**When** a POST request is made to `/api/users/{id}/roles`,  
**Then** the service SHALL assign the specified roles to the user in PostgreSQL.

---

## Technologies and Runtime Stack
- Node.js (Express)
- JWT for session management
- OAuth2/OIDC for authentication
- PostgreSQL for persistent storage

---

## Components
- **Controllers/Handlers**: For each API endpoint.
- **Domain Services**: UserService, AuthService, RoleService.
- **Repositories**: UserRepository, RoleRepository (PostgreSQL).
- **Integration Clients**: OAuth2/OIDC client for external Identity Provider.
- **Middleware**: JWT validation, RBAC enforcement.

---

## APIs (Endpoints)
- `POST /api/users` — Register user (inputs: registration payload; outputs: user record or error)
- `POST /api/auth/login` — Authenticate user (inputs: credentials; outputs: JWT/session or error)
- `POST /api/auth/logout` — End session (inputs: JWT/session; outputs: success/failure)
- `GET /api/users/me` — Fetch current user profile (inputs: JWT; outputs: profile data)
- `PUT /api/users/me` — Update profile (inputs: JWT, update payload; outputs: updated profile)
- `GET /api/users/{id}/roles` — Get user roles (inputs: JWT, user ID; outputs: roles)
- `POST /api/users/{id}/roles` — Assign roles (inputs: JWT, user ID, roles; outputs: success/failure)

---

## Data Models (from context)
- **User**: id, username, email, password_hash, profile fields, created_at, updated_at
- **Role**: id, name, description
- **UserRole**: user_id, role_id

*Field types and invariants: TODO (to be clarified if needed)*

---

## Interactions with Dependencies
- **PostgreSQL**: CRUD operations for users, roles, and user-role mappings.
- **API Gateway**: All endpoints are exposed via the gateway.
- **External Identity Provider**: OAuth2/OIDC flows for authentication; error handling for failed logins or token issues.

---

## Key Flows

### User Registration Flow
1. Client submits registration data to `/api/users`.
2. Service validates input and checks for existing user.
3. Service hashes password and stores user in PostgreSQL.
4. Service returns success or error.

### Authentication Flow
1. Client submits credentials to `/api/auth/login`.
2. Service initiates OAuth2/OIDC flow with external provider.
3. On success, service issues JWT and creates session.
4. On failure, returns error.

### Role Assignment Flow
1. Admin submits role assignment to `/api/users/{id}/roles`.
2. Service validates admin privileges.
3. Service updates user-role mapping in PostgreSQL.
4. Service returns success or error.

---

## TODOs
- Clarify detailed data model field types and invariants.
- List related feature IDs when available.

---