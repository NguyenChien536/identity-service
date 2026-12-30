# Identity Service

<p align="center">
  <strong>A Spring Boot identity and access-management service for user, role, permission and JWT workflows.</strong>
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-3.2.2-6DB33F?style=flat-square&logo=springboot">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Maven" src="https://img.shields.io/badge/Maven-Wrapper-C71A36?style=flat-square&logo=apachemaven">
</p>

## Overview

The service centralizes identity-related operations:

- User onboarding and profile updates.
- Authentication and JWT issuance.
- Token introspection, refresh and logout.
- Role and permission management.
- Invalidated-token persistence to support logout/revocation.

## Architecture

![Identity Service architecture](docs/architecture.svg)

The Spring MVC controllers expose REST endpoints, service classes coordinate business logic, Spring Data JPA repositories persist identity records, and Spring Security's resource-server support validates bearer JWTs on protected requests.

## API surface

| Area | Endpoint | Purpose |
|---|---|---|
| Authentication | `POST /auth/token` | Authenticate a user and issue a JWT |
| Authentication | `POST /auth/introspect` | Check token validity |
| Authentication | `POST /auth/refresh` | Verify a refreshable token and issue a replacement |
| Authentication | `POST /auth/logout` | Add the current token ID to the invalidated-token store |
| Users | `/users` | User management |
| Roles | `/roles` | Role management |
| Permissions | `/permissions` | Permission management |

The exact request and response contracts are available in the controller DTOs and the included Postman collection.

## Technology

- Java 21
- Spring Boot 3.2.2
- Spring Web
- Spring Security OAuth2 Resource Server
- Spring Data JPA and Hibernate
- MySQL Connector/J
- Nimbus JOSE + JWT (JWT implementation)
- BCrypt password hashing
- MapStruct and Lombok
- Maven Wrapper
- JUnit, Spring Security Test and Testcontainers dependencies

## Run locally

### Prerequisites

- JDK 21
- MySQL 8.x
- Docker (optional, if you prefer a containerized database)

### Configure the database and JWT settings

Review `src/main/resources/application.yaml` and configure the connection and JWT properties for your local MySQL instance. Keep real database passwords and JWT signing keys out of Git.

### Start the application

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

macOS / Linux:

```bash
./mvnw spring-boot:run
```

Build and test:

```bash
./mvnw clean verify
```

## Docker

Build the image:

```bash
docker build -t <your-dockerhub-user>/identity-service:latest .
```

The project Dockerfile is provided at the repository root. Configure the database URL and credentials through environment variables for the runtime environment; do not bake secrets into the image.

## Source layout

```text
src/main/java/com/devteria/identityservice/
├── configuration/   # Security and JWT configuration
├── constant/        # Predefined role constants
├── controller/      # REST endpoints
├── dto/             # Request and response models
├── entity/          # User, Role, Permission, InvalidatedToken
├── exception/       # Application errors and global handler
├── mapper/          # MapStruct mappers
├── repository/      # Spring Data JPA repositories
├── service/         # Authentication and user/role/permission logic
└── validator/       # Custom validation
```

## Security notes

- Passwords are checked using BCrypt.
- JWTs are signed using HS512 in the current implementation.
- Role and permission values are included in the token scope.
- Logout and refresh persist invalidated JWT IDs.
- Use a strong secret from a secure environment variable or secret manager in any shared deployment.
- This repository is an application project, not a substitute for a security review or production identity-provider hardening.

## API testing

Import `Identity Service.postman_collection.json` into Postman to explore the available requests.

## Author

**Nguyen Dinh Chien** · [GitHub](https://github.com/NguyenChien536)
