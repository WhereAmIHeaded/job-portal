# Job Portal

## Project Overview

Job Portal is a Spring Boot project for browsing companies and job listings, submitting contact requests, and practicing database-backed authentication. Development began in summer 2026 alongside an Eazy Bytes Spring Boot course.

**Stack:** Java 21, Spring Boot, Spring MVC, Spring Security, Spring Data JPA, MySQL, Docker Compose. The [React frontend](https://github.com/WhereAmIHeaded/job-portal-ui) is maintained separately.

## Core Features

- Browse companies and their associated job listings through a versioned REST API.
- Validate contact requests and persist them in MySQL.
- Register and sign in through account endpoints that use BCrypt password hashing and issue a JWT after authentication.

## System Architecture

~~~text
React client → Spring Security → Spring MVC controllers → Services → JPA → MySQL
~~~

Response DTOs separate the API contract from database entities. The company response includes its associated jobs.

## Development Milestones

| Milestone | Scope |
| --- | --- |
| P0 — Listings and contact APIs | Company and job data, contact persistence, and request validation |
| P1 — Account security | Registration and login endpoints, an authentication provider, JWT validation, and CSRF configuration |
| P2 — Verification and expansion | Verify the login flow with the separate frontend and expand job posting and application workflows |

## Engineering Highlights

- **API design:** Versioned endpoints, DTO mapping, and centralized error handling.
- **Security:** Public and authenticated routes, BCrypt, a JWT validation filter, and cookie-backed CSRF protection configured in Spring Security.
- **Persistence:** JPA relationships for company and job data, with MySQL storage for contact requests.

## Testing & Reliability

Run `./mvnw test` with the required local configuration. For a manual smoke check, browse listings, submit a contact request, and verify registration, login, and access to a protected route.

## Limitations

The backend includes the account endpoints and security configuration. The complete frontend-to-backend login flow still needs end-to-end verification.

## Getting Started

1. Install JDK 21 and Docker with Docker Compose. If using the bundled MySQL service, update the host volume path in `compose.yaml` for your machine and make sure port `3306` is available.
2. Set `MYSQL_ROOT_PASSWORD`, `DATABASE_PASSWORD`, and a private random `JWT_SECRET` of at least 32 bytes in the environment that launches the app. Use matching database passwords for the default root setup. Keep credentials out of Git.
3. Run `./mvnw spring-boot:run` from the repository root. The backend defaults to port `8080`. Review schema and sample data in `src/main/resources/sql/` before loading them. They are not imported automatically.
4. Follow the [frontend setup](https://github.com/WhereAmIHeaded/job-portal-ui#run-locally). Use `http://localhost:5173` as the local frontend origin allowed by the backend.
