# Agile & DevOps Lab — Final Submission

**Student:** Kevine Iradukunda  
**Repository:** https://github.com/Iradukunda54/AgileDevOps  
**Submission Date:** 13 May 2026

---

## Project Overview

**Product Vision:**  
A Spring Boot REST and GraphQL blogging platform API that enables users to create, share, and interact with blog posts securely, with optimized data access, caching, and JWT-based authentication.

**Technology Stack:**  
Java 17 · Spring Boot 3.2.4 · PostgreSQL · Spring Security · JWT · JUnit 5 · GitHub Actions · Spring Boot Actuator

---

## Deliverable Index

| # | Deliverable | Location |
|---|---|---|
| 1 | Backlog, sprint plans, user stories, estimates, DoD | [`docs/sprint0-planning.md`](sprint0-planning.md) |
| 2 | Codebase with full commit history | https://github.com/Iradukunda54/AgileDevOps/commits/main |
| 3 | CI/CD pipeline configuration | [`.github/workflows/main.yml`](../.github/workflows/main.yml) |
| 4 | CI/CD pipeline run logs | https://github.com/Iradukunda54/AgileDevOps/actions |
| 5 | Test files | [`src/test/java/com/blog/service/impl/`](../src/test/java/com/blog/service/impl/) |
| 6 | Test results (surefire reports) | [`docs/test-evidence/`](test-evidence/) |
| 7 | Sprint 1 Review | [`docs/sprint1-review.md`](sprint1-review.md) |
| 8 | Sprint 1 Retrospective | [`docs/sprint1-retrospective.md`](sprint1-retrospective.md) |
| 9 | Sprint 2 Review | [`docs/sprint2-review.md`](sprint2-review.md) |
| 10 | Sprint 2 Final Retrospective | [`docs/sprint2-retrospective.md`](sprint2-retrospective.md) |

---

## 1. Sprint 0 — Planning

Full detail: [`docs/sprint0-planning.md`](sprint0-planning.md)

### Product Vision
A Spring Boot REST and GraphQL blogging platform API that enables users to create, share, and interact with blog posts securely, with optimized data access, caching, and JWT-based authentication.

### Definition of Done
A story is Done when:
- Code compiles without errors
- Feature matches all acceptance criteria
- At least one unit test covers the new functionality
- All existing tests pass
- Commit uses conventional commit format (`feat:`, `fix:`, `perf:`, `chore:`)
- No sensitive credentials committed
- API changes visible in Swagger UI or GraphiQL

### Product Backlog Summary

| ID | User Story | Priority | Points |
|----|-----------|----------|--------|
| US-01 | As a blogger, I want to create a user account | High | 3 |
| US-02 | As a blogger, I want to create, update, and delete posts | High | 5 |
| US-03 | As a reader, I want to browse posts with pagination and sorting | High | 3 |
| US-04 | As a reader, I want to search posts by keyword | Medium | 2 |
| US-05 | As a reader, I want to view popular posts | Medium | 2 |
| US-06 | As a reader, I want to add and read comments | Medium | 3 |
| US-07 | As a reader, I want to submit ratings and reviews | Medium | 3 |
| US-08 | As a power user, I want to query via GraphQL | Low | 5 |
| US-09 | As a user, I want JWT-based login and logout | High | 8 |
| US-10 | As an admin, I want all auth events logged | Medium | 3 |

**Total: 37 story points across 10 user stories**

### Sprint Plans
- **Sprint 1:** US-01 through US-08 (26 points) — core data model, REST + GraphQL APIs, caching
- **Sprint 2:** US-09, US-10 + monitoring task (11 points) — JWT auth, security logging, Actuator

---

## 2. Codebase & Commit History

**Repository:** https://github.com/Iradukunda54/AgileDevOps  
**Branch:** `main`  
**Total commits:** 21

The commit history reflects incremental, iterative delivery — each layer was committed separately with no big-bang commits.

### Commit Timeline

| Date | Commits | What was delivered |
|------|---------|-------------------|
| Apr 27, 2026 | 5 commits | JPA entities → repositories → service layer → REST + GraphQL APIs → caching & validation |
| Apr 28, 2026 | 1 commit | Security baseline (.gitignore for sensitive config) |
| May 3, 2026 | 5 commits | JWT utils → token blacklist → security config → security logging aspect → LoginRequest DTO |
| May 13, 2026 | 10 commits | Fix missing deps → Actuator → unit tests (3 commits) → CI pipeline → docs → README → AuthController → test evidence |

---

## 3. CI/CD Pipeline

**Configuration file:** `.github/workflows/main.yml`  
**Pipeline runs:** https://github.com/Iradukunda54/AgileDevOps/actions

### Pipeline Configuration Summary
```yaml
Trigger:    push or pull_request to main
Runner:     ubuntu-latest
Java:       17 (Temurin)
Steps:      checkout → setup-java (with Maven cache) → mvn test → upload surefire reports
```

The pipeline:
- Runs on every push and pull request to `main`
- Downloads all Maven dependencies (cached after first run)
- Compiles the project and runs all 18 unit tests
- Uploads test reports as downloadable artifacts (7-day retention)
- Fails the build if any test fails, blocking a merge

> **Note:** Screenshots of pipeline runs are available under the Actions tab at the link above. Each run shows the full log including test output.

---

## 4. Testing Evidence

**Test files:** `src/test/java/com/blog/service/impl/`  
**Test reports:** `docs/test-evidence/`

### Test Summary

| Test Class | Tests | Passed | Failed | Time |
|---|---|---|---|---|
| `UserServiceImplTest` | 6 | 6 | 0 | 0.037s |
| `PostServiceImplTest` | 8 | 8 | 0 | 0.148s |
| `CommentServiceImplTest` | 4 | 4 | 0 | 1.880s |
| **Total** | **18** | **18** | **0** | |

### What is Tested

**UserServiceImplTest (6 tests)**
- `createUser` — saves user, maps to DTO, password not leaked in response
- `getUserById` — returns DTO when found, throws `RuntimeException` when not found
- `getAllUsers` — returns list of all user DTOs
- `updateUser` — updates fields and returns updated DTO
- `deleteUser` — delegates to `userRepository.deleteById()`

**PostServiceImplTest (8 tests)**
- `createPost` — resolves author by ID, persists post, returns DTO
- `createPost` (author not found) — throws `RuntimeException`
- `getPostById` — returns DTO and increments view count
- `getPostById` (not found) — throws `RuntimeException`
- `getAllPosts` — returns paginated page of DTOs
- `searchPosts` — returns matching posts by keyword
- `updatePost` — updates title and content, returns updated DTO
- `deletePost` — delegates to `postRepository.deleteById()`

**CommentServiceImplTest (4 tests)**
- `addComment` — resolves post and author, persists comment, returns DTO with author name
- `addComment` (post not found) — throws, repository never called
- `addComment` (author not found) — throws, repository never called
- `getCommentsByPost` — returns paginated page of comment DTOs

All tests use `@ExtendWith(MockitoExtension.class)` with mocked repositories — no Spring context or database required.

---

## 5. Sprint 1 Review

Full detail: [`docs/sprint1-review.md`](sprint1-review.md)

**Sprint dates:** April 27–28, 2026  
**Stories delivered:** US-01 through US-08 (all 8 planned stories, 26 points)

### Key Deliverables
| Layer | What was built |
|---|---|
| Data model | 5 JPA entities: `User`, `Post`, `Comment`, `Tag`, `Review` mapped to PostgreSQL |
| Repositories | Spring Data JPA repos with derived queries, custom JPQL, native SQL, and `Pageable` support |
| Services | `UserService`, `PostService`, `CommentService`, `ReviewService` — all `@Transactional` |
| REST API | 3 controllers, 15 endpoints — full CRUD for users, posts, comments, reviews |
| Caching | `@Cacheable` on popular posts, `@CacheEvict` on writes |
| GraphQL | `BlogGraphQlController` at `/graphql`, explorer at `/graphiql` |
| Docs | Swagger UI at `/swagger-ui.html` via Springdoc OpenAPI |

### Working Endpoints (Sprint 1)
- `GET /api/posts?page=0&size=10&sort=createdAt,desc` — paginated posts
- `GET /api/posts/popular?limit=5` — cached popular posts
- `GET /api/posts/search?keyword=spring` — keyword search
- `GET /api/posts/author/{username}` — posts by author
- `GET /api/posts/{id}/comments` — paginated comments per post

---

## 6. Sprint 1 Retrospective

Full detail: [`docs/sprint1-retrospective.md`](sprint1-retrospective.md)

### What Went Well
- Incremental delivery: each architectural layer committed separately
- API fully documented via Swagger UI from day one
- Sensitive config excluded from version control from the start

### Improvements Identified

| # | Problem | Action for Sprint 2 |
|---|---------|-------------------|
| 1 | No unit tests written in Sprint 1 | Write JUnit 5 tests for all service implementations before marking stories Done |
| 2 | No CI pipeline — broken code could be merged undetected | Set up GitHub Actions to run `mvn test` on every push |

---

## 7. Sprint 2 Review

Full detail: [`docs/sprint2-review.md`](sprint2-review.md)

**Sprint dates:** May 3, 2026  
**Stories delivered:** US-09 (JWT auth), US-10 (security logging) + monitoring task

### Key Deliverables
| Feature | Detail |
|---|---|
| `JwtUtils` | Generates and validates HMAC-SHA256 signed tokens with configurable expiry |
| `LoginRequest` DTO | Accepts `username` + `password` for authentication |
| `AuthController` | `POST /api/auth/login` returns JWT · `POST /api/auth/logout` blacklists token |
| `TokenBlacklistService` | In-memory `ConcurrentHashMap` prevents reuse of invalidated tokens |
| `SecurityConfig` | Stateless filter chain — public auth routes, all others require valid Bearer token |
| `SecurityLoggingAspect` | AOP aspect logs successful and failed auth events with timestamp |
| `GET /actuator/health` | Returns `{"status":"UP"}` with database connectivity check |

### Process Improvements Applied (from Sprint 1 Retro)
| Improvement | Applied |
|---|---|
| Unit tests | 18 tests written across 3 service classes — all passing |
| CI pipeline | GitHub Actions configured — `mvn test` runs on every push |

---

## 8. Sprint 2 Final Retrospective

Full detail: [`docs/sprint2-retrospective.md`](sprint2-retrospective.md)

### What Went Well
- Both Sprint 1 retrospective action items were delivered in Sprint 2
- JWT security was additive — zero changes to existing business logic
- Actuator health endpoint is production-ready with DB connectivity check
- Incremental commit discipline maintained throughout Sprint 2

### What Could Be Improved
1. **Tests added too late** — enforcing the DoD from Sprint 1 would have caught this gap earlier
2. **Token blacklist is in-memory only** — would not survive a restart or scale to multiple instances; Redis would be the production solution
3. **No integration tests** — unit tests cover service logic but not the full HTTP request lifecycle

### Key Lessons Learned
1. Commit discipline pays off — 21 commits mapping each logical change made the history easy to audit
2. CI is a forcing function — once the pipeline existed, the cost of cutting corners became immediate and visible
3. Agile ceremonies produce real artifacts — retrospectives turned gaps into tracked action items that were actually resolved
4. Security is easier to design in early — the layered architecture meant JWT could be added without touching business logic
