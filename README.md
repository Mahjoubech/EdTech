# Authentication Service and API Gateway

Secure authentication and authorization built with a microservices architecture, using Spring Boot and Domain-Driven Design (DDD).

## Features

- User registration with email verification
- Login with JWT access tokens (RS256) and a JWKS endpoint
- Refresh token rotation with reuse detection
- Forgot, reset and change password
- Role and permission based access control (`ADMIN`, `STUDENT`)
- Temporary account lock after 5 failed login attempts
- API Gateway with JWT validation, CORS and rate limiting

## Architecture

| Service | Port | Responsibility |
| --- | --- | --- |
| `api-gateway` | 8080 | Routing, security, rate limiting, logging |
| `auth-service` | 8081 | Users, roles, permissions and tokens |

AuthService follows a layered DDD structure:

- `domain`: entities, enums, business rules, repository interfaces
- `application`: use cases, DTOs, ports
- `infrastructure`: persistence, security, email
- `presentation`: REST controllers, exception handling

## Class Diagram

![Class diagram](uml/authDg.png)

## Tech Stack

- Java 17, Spring Boot 4.x, Spring Security, Spring Cloud Gateway
- PostgreSQL, Spring Data JPA, Flyway
- Redis
- Docker Compose, Jenkins
- JUnit, Testcontainers, JaCoCo

## Main Endpoints

Base path: `/api/v1/auth`

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/register` | Public |
| POST | `/verify-email` | Public |
| POST | `/resend-verification` | Public |
| POST | `/login` | Public |
| POST | `/refresh` | Refresh cookie |
| POST | `/logout` | Refresh cookie |
| POST | `/forgot-password` | Public |
| POST | `/reset-password` | Public |
| POST | `/change-password` | Authenticated |
| GET | `/me` | Authenticated |
| POST | `/users/{id}/roles` | `role:assign` permission |

## Getting Started

Requirements: Java 17, Docker, OpenSSL.

```bash
# Database, cache and test mail server
docker run -d -p 5432:5432 -e POSTGRES_DB=auth -e POSTGRES_USER=auth -e POSTGRES_PASSWORD=auth_dev postgres:17
docker run -d -p 6379:6379 redis:7
docker run -d -p 1025:1025 -p 8025:8025 axllent/mailpit

# RSA keys (never commit them)
cd auth-service
mkdir keys
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out keys/private.pem
openssl pkey -in keys/private.pem -pubout -out keys/public.pem

# Run AuthService
./mvnw spring-boot:run

# Run the gateway (in another terminal, from the project root)
cd api-gateway
./mvnw spring-boot:run
```

## Team

- Developer 1: project setup, login and tokens, profile, passwords, gateway routing and security
- Developer 2: domain model, registration, roles, audit, rate limiting, Docker and CI