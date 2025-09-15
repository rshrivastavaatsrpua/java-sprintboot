# POS Gateway (Spring Boot 3 JWT Auth)

Minimal guide for running and testing this backend.

## 1. Prerequisites

Install / verify:

- JDK 17 (`java -version`)
- MySQL 8+ running locally
- Maven 3.9+ (only needed because the Maven wrapper folder `.mvn/` is missing in this repo). If you prefer the wrapper, regenerate it later with `mvn -N wrapper`.

## 2. Database Setup

Create the database (tables auto-create via JPA):

```sql
CREATE DATABASE jwtSecurity CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Ensure credentials in `application.yml` match (currently `root` / `root`). Change if needed.

## 3. Config Highlights (`application.yml`)

- Access token expiry: 60,000 ms (1 minute) → will expire quickly while testing.
- Refresh token expiry: 7 days.
- Secret key: Base64 string already provided.

To extend access token lifetime, increase `spring.application.security.jwt.expiration` (e.g. `300000` for 5 min).

## 4. Build & Run

Because the wrapper directory is missing, use a locally installed Maven:

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

Server default port: `8080`.

Optional: regenerate wrapper (after installing Maven) then commit the generated `.mvn` folder:

```bash
mvn -N wrapper
```

After that you can use `./mvnw spring-boot:run` (Linux/macOS) or `mvnw.cmd` (Windows CMD/PowerShell).

## 5. Authentication Flow

1. Register user → receive access + refresh tokens.
2. Use access token (`Authorization: Bearer <token>`) to call secured endpoints.
3. When access token expires, call refresh endpoint with refresh token to get a new access token.
4. Logout revokes the presented access token.

Tokens are stored in DB table `token`. Previous active tokens are revoked when a new one is issued.

## 6. REST Endpoints

Public (no auth):

- POST `/auth/register`
- POST `/auth/login`
- POST `/auth/refresh-token` (requires refresh token in Authorization header)
- POST `/auth/validateToken`

Secured:

- GET `/demo` (needs valid access token)
- POST `/auth/logout` (needs valid access token; revokes it)

### 6.1 Payloads

Register (`/auth/register`):

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "Passw0rd!",
  "role": "USER" // or ADMIN
}
```

Login (`/auth/login`):

```json
{
  "email": "john@example.com",
  "password": "Passw0rd!"
}
```

Response (register/login):

```json
{
  "accessToken": "<JWT>",
  "refreshToken": "<JWT>"
}
```

Validate Token (`/auth/validateToken`):

```json
{ "email": "john@example.com", "token": "<access-or-refresh-token>" }
```

### 6.2 Refresh Flow

POST `/auth/refresh-token` with header:

```
Authorization: Bearer <refreshToken>
```

Returns new JSON body (written directly to response) with fresh access token; refresh token stays the same.

## 7. cURL Examples

Register:

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"firstName":"John","lastName":"Doe","email":"john@example.com","password":"Passw0rd!","role":"USER"}'
```

Login:

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"Passw0rd!"}'
```

Access secured endpoint:

```bash
curl http://localhost:8080/demo -H "Authorization: Bearer <accessToken>"
```

Refresh:

```bash
curl -X POST http://localhost:8080/auth/refresh-token \
  -H "Authorization: Bearer <refreshToken>"
```

Logout:

```bash
curl -X POST http://localhost:8080/auth/logout \
  -H "Authorization: Bearer <accessToken>"
```

## 8. Swagger / OpenAPI

Springdoc dependency is included. Try:

- http://localhost:8080/swagger-ui/index.html
- http://localhost:8080/v3/api-docs

## 9. Common Issues

- Build fails: install Maven and ensure JAVA_HOME points to JDK 17.
- DB connection error: verify MySQL running and credentials / port.
- Token expires too fast: raise `expiration` value.
- 403 on `/demo`: missing or expired access token header.

## 10. Next Improvements (Optional)

- Add role-based endpoint restrictions.
- Add unit/integration tests for auth flow.
- Persist refresh tokens separately or add rotation.

---

Quick start recap:

1. Create DB
2. `mvn spring-boot:run`
3. Register → copy tokens
4. Call `/demo` with access token
5. Refresh when expired

Enjoy.
