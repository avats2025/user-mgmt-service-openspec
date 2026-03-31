# Design: User Management Service

## Technical Approach
- **Node.js (Express)** is used for building RESTful APIs.
- **JWT** is used for stateless session management.
- **OAuth2/OIDC** is integrated for authentication via an external Identity Provider.
- **PostgreSQL** serves as the persistent data store for users and roles.

## Architecture Decisions
- Use of OAuth2/OIDC ensures compatibility with enterprise SSO and external IdPs.
- JWT tokens are used for stateless authentication and session management.
- RBAC is enforced at the API layer via middleware.
- All sensitive operations (registration, login, role assignment) are protected by input validation and error handling.

## Data Flow
- Registration and profile updates write to PostgreSQL.
- Authentication requests are proxied to the external Identity Provider; on success, JWTs are issued.
- Role assignments and queries interact with the roles and user-role tables in PostgreSQL.
- All API requests are routed through the API Gateway.

## APIs and File/Component Changes
- Implement controllers for each endpoint.
- Add middleware for JWT validation and RBAC enforcement.
- Create integration client for OAuth2/OIDC.
- Define repositories for user and role persistence.
- Update configuration for database and external IdP integration.

---