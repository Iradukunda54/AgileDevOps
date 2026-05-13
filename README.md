# AgileDevOps — Blogging Platform

A Spring Boot REST and GraphQL blogging platform API built across two Agile sprints, demonstrating iterative delivery, CI/CD, JWT security, and Spring Data JPA optimisation.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Spring Boot 3.2.4 |
| Language | Java 17 |
| Database | PostgreSQL |
| Security | Spring Security + JWT (JJWT 0.11.5) |
| API | REST (Swagger UI) + GraphQL (GraphiQL) |
| Testing | JUnit 5 + Mockito |
| CI/CD | GitHub Actions |
| Monitoring | Spring Boot Actuator |

## Features

- **User management** — registration, CRUD, unique email/username validation
- **Post management** — CRUD, keyword search, pagination and sorting
- **Popular posts** — cached with `@Cacheable` / `@CacheEvict`
- **Comments & Reviews** — paginated per post
- **GraphQL API** — query exactly the fields you need
- **JWT Authentication** — stateless auth with token blacklist on logout
- **Security logging** — AOP aspect logs all auth events
- **Health endpoint** — `GET /actuator/health`

## Project Structure

```
src/
├── main/java/com/blog/
│   ├── config/          # Security, cache, OpenAPI, JWT filter
│   ├── controller/      # REST and GraphQL controllers
│   ├── dto/             # Request/response data transfer objects
│   ├── model/           # JPA entities (User, Post, Comment, Tag, Review)
│   ├── repository/      # Spring Data JPA repositories
│   ├── service/         # Business logic interfaces and implementations
│   ├── util/            # JwtUtils
│   └── validation/      # Custom constraint annotations
└── test/java/com/blog/
    └── service/impl/    # Unit tests (18 tests)
docs/
├── sprint0-planning.md      # Product vision, backlog, DoD, sprint plans
├── sprint1-review.md        # Sprint 1 delivered items and demo
├── sprint1-retrospective.md # Sprint 1 process improvements
├── sprint2-review.md        # Sprint 2 delivered items and demo
└── sprint2-retrospective.md # Final retrospective and lessons learned
```

## Setup

### Prerequisites
- Java 17
- Maven 3.9+
- PostgreSQL running on `localhost:5432` with a database named `Blogweb`

### Configuration
Create `src/main/resources/application-dev.yml` (git-ignored):
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/Blogweb
    username: YOUR_DB_USERNAME
    password: YOUR_DB_PASSWORD
```

### Run
```bash
mvn spring-boot:run
```

### Test
```bash
mvn test
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |
| GET | `/api/posts?page=0&size=10&sort=createdAt,desc` | Paginated posts |
| GET | `/api/posts/search?keyword=spring` | Keyword search |
| GET | `/api/posts/popular?limit=5` | Top posts (cached) |
| POST | `/api/comments` | Add a comment |
| GET | `/api/posts/{id}/comments` | Paginated comments |
| GET | `/actuator/health` | Application health status |

**Swagger UI:** `http://localhost:8080/swagger-ui.html`  
**GraphiQL:** `http://localhost:8080/graphiql`

## CI/CD

GitHub Actions runs `mvn test` on every push and pull request to `main`. Test reports are uploaded as artifacts on each run.
