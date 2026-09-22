# Authentication & Role-Based Access

The backend utilizes **JSON Web Tokens (JWT)** for stateless, secure authentication.

## JWT Flow
1. User logs in with email/password.
2. Server validates credentials and returns a signed JWT token.
3. The client application stores this token and attaches it to the `Authorization: Bearer <token>` header of subsequent requests.
4. The server validates the token on each request before granting access.

## User Roles

Access to API endpoints is strictly controlled via Spring Security `@PreAuthorize` annotations based on these roles:

* **ADMIN**: Full system access, capable of user management.
* **CEO**: Strategic oversight and high-level consultation access.
* **PROJECT_MANAGER**: Can create and manage projects, tasks, and teams.
* **CLIENT**: Limited to viewing their assigned projects and approving requests.
* **SITE_ENGINEER**: Capable of reporting progress logs and raising site issues.
