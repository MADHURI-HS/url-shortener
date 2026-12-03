# URL Shortener

A URL shortening service built with **Java 21, Spring Boot 3.5, MySQL 8 and Redis**. Users register, log in (JWT), create short links, list their own links and delete them. Anyone can follow a short link; redirects are served through a Redis cache-aside layer in front of MySQL.

> **Status:** not hosted anywhere. Run it locally with Docker (see [Running locally](#running-locally)). Interactive API docs are served at `/swagger-ui.html`.

---

## Contents

- [Problem this project solves](#problem-this-project-solves)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [API reference](#api-reference)
- [Running locally](#running-locally)
- [Configuration](#configuration)
- [Testing](#testing)
- [Performance](#performance)
- [Design decisions](#design-decisions)
- [Known limitations](#known-limitations)
- [What I learned](#what-i-learned)
- [Roadmap](#roadmap)
- [Project structure](#project-structure)

---

## Problem this project solves

Long URLs are awkward to share, and a short-link service has to get four things right at once:

1. **Compact, unique codes without coordination.** Random codes need collision checks, and an in-memory counter breaks on restart or with more than one instance. Here the code comes from the database's auto-increment id (`Base62(100000 + id)`), so uniqueness is guaranteed by MySQL and holds across restarts and instances.
2. **Fast redirects.** Redirects are the hot path (far more reads than writes), so they go through a Redis cache-aside layer. Deleted links are evicted immediately and "not found" is never cached, so removing a link takes effect at once and a newly created code is never hidden.
3. **Links that belong to people.** Every link has an owner. JWT-authenticated users can only list and delete their own links, and ownership is enforced in the query itself, so another user's code looks the same as a missing one (`404`).
4. **Basic protection of the write path.** Link creation is rate limited per client IP (Bucket4j), and input is validated for scheme and length.

It also had to be **correct for case-sensitive codes**: MySQL's default collation is case-insensitive, which made distinct Base62 codes such as `q1a` and `q1A` collide on the unique index. Switching `short_code` and `long_url` to binary collations fixed it (see [Design decisions](#design-decisions)).

## Features

- **Authentication:** register and log in with email and password. Passwords are hashed with BCrypt (8–72 characters, matching BCrypt's 72-byte limit). Login returns a signed JWT that expires after 15 minutes.
- **Per-user link management:** list and delete only your own links. Deleting a link you do not own returns `404`.
- **Base62 short codes:** the code is `Base62(100000 + database id)`, so codes are unique across restarts and across multiple app instances without a separate counter service.
- **Duplicate handling:** shortening the same URL again as the same user returns the existing code instead of creating a new row.
- **Redis cache-aside for redirects:** 24-hour TTL. "Not found" results are never cached, and deleting a link evicts its cache entry.
- **Rate limiting:** Bucket4j allows 5 `POST /api/shorten` requests per minute per client IP and answers `429` beyond that.
- **Validation:** long URLs must match `http://` or `https://` and be at most 2048 characters; validation errors return field-level messages.
- **Consistent responses:** JSON endpoints return `{ "success", "message", "data" }`.
- **Case-sensitive storage:** `short_code` and `long_url` use binary collations on MySQL so `q1a` and `q1A` are different codes (see [Design decisions](#design-decisions)).
- **Swagger / OpenAPI** with a Bearer-token "Authorize" button.
- **Minimal web UI:** register, login and dashboard pages (plain HTML/JS). Output is HTML-escaped before it is inserted into the page.
- **Containerized:** multi-stage Dockerfile and a Docker Compose file for MySQL, Redis and the app.

## Tech stack

| Layer | Technology |
|---|---|
| Language / runtime | Java 21 |
| Framework | Spring Boot 3.5 (Web, Validation, Data JPA, Cache, Security) |
| Database | MySQL 8.4 via Spring Data JPA / Hibernate |
| Cache | Redis 7 (Spring Cache + Spring Data Redis) |
| Auth | Spring Security, JWT (jjwt 0.12.7), BCrypt |
| Rate limiting | Bucket4j 7.6 (in-memory) |
| API docs | springdoc-openapi 2.8 |
| Testing | JUnit 5, Mockito, Spring Boot Test, MockMvc, H2 (tests only) |
| Build / packaging | Maven (wrapper included), Docker, Docker Compose |

## How it works

```
Browser / API client
        │
        ▼
Spring Security filter chain
   └── JwtAuthenticationFilter  (reads Bearer token, loads the user from MySQL by email)
        │
        ▼
Controllers
   ├── AuthController      POST /auth/register, /auth/login
   ├── UrlController       POST /api/shorten (+ rate limiter), GET /api/urls, DELETE /api/urls/{code}
   └── RedirectController  GET /{code}
        │
        ▼
Services
   ├── AuthService
   ├── UrlService  ──► Redis cache "urls" (key = code, TTL 24h) ──miss──► MySQL
   └── RateLimiterService (Bucket4j, in-memory map keyed by client IP)
```

### Creating a short link

1. `POST /api/shorten` is authenticated, then rate limited per client IP.
2. If this user already shortened this exact URL, the existing code is returned.
3. Otherwise a row is inserted with a temporary random placeholder as `short_code` (the column is `NOT NULL` and unique), which gives the auto-increment `id`.
4. The final code `Base62(100000 + id)` replaces the placeholder in the same transaction. For example, id `1` becomes `q0V` and id `3` becomes `q0X`.

### Following a short link

1. `GET /{code}` (public, `[a-zA-Z0-9]+`) calls `UrlService.getLongUrl`.
2. A cache hit returns immediately; a miss reads MySQL and stores the result in Redis.
3. The response is `302` with a `Location` header, or `404` if the code is unknown.

### Authentication flow

- The JWT carries the email as `sub`, a `role` claim, and a 15-minute expiry. It is signed with `jwt.secret` (at least 32 characters).
- On every request with a `Bearer` token the filter validates the token and loads the user from MySQL by email. A malformed, expired or tampered token is treated as unauthenticated, so protected endpoints answer `401` instead of `500`.
- The dashboard stores the token in `localStorage` and redirects to the login page on any `401`.

## API reference

Base URL locally: `http://localhost:8080`

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | public | Create an account (`name`, `email`, `password` of 8–72 characters) |
| POST | `/auth/login` | public | Returns a JWT in `data.token` |
| POST | `/api/shorten` | Bearer | Create (or reuse) a short URL for `longUrl` |
| GET | `/api/urls` | Bearer | List the caller's links (not paginated) |
| DELETE | `/api/urls/{shortCode}` | Bearer | Delete one of the caller's links |
| GET | `/{code}` | public | `302` redirect to the original URL, or `404` with an empty body |

**Status codes:** `200` success · `400` validation error · `401` missing/invalid/expired token or wrong credentials · `404` unknown code, or link not owned by the caller · `409` email already registered · `429` rate limit exceeded.

**Example**

```bash
# register and log in
curl -X POST localhost:8080/auth/register -H "Content-Type: application/json" \
  -d '{"name":"Jane","email":"jane@example.com","password":"secret123"}'

TOKEN=$(curl -s -X POST localhost:8080/auth/login -H "Content-Type: application/json" \
  -d '{"email":"jane@example.com","password":"secret123"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['token'])")

# shorten a URL (the first link on a fresh database gets the code q0V)
curl -X POST localhost:8080/api/shorten -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" -d '{"longUrl":"https://example.com"}'
# -> {"success":true,"message":"Short URL created successfully","data":{"shortUrl":"http://localhost:8080/q0V","longUrl":"https://example.com"}}

# follow the short link
curl -i localhost:8080/q0V     # HTTP/1.1 302, Location: https://example.com
```

## Running locally

### Prerequisites
- Java 21+
- Docker (for MySQL and Redis)

### App on your machine, databases in Docker

```bash
git clone https://github.com/MADHURI-HS/url-shortener.git
cd url-shortener

docker compose up -d mysql redis     # the "urlshortener" database is created automatically
./mvnw spring-boot:run               # uses the "local" profile by default
```

Open `http://localhost:8080` (web UI) or `http://localhost:8080/swagger-ui.html` (API docs).

The `local` profile has development defaults (MySQL `root`/`root` and a development-only JWT secret), so no environment variables are required. Override them with `LOCAL_DB_USERNAME`, `LOCAL_DB_PASSWORD` or `JWT_SECRET`.

### Everything in Docker

```bash
docker compose up --build
```

Starts MySQL, Redis and the app together using the `docker` profile.

> The Compose file is for development: it publishes MySQL (3306) and Redis (6379, no password), uses `root`/`root`, and sets a development-only `JWT_SECRET`. Do not reuse these values anywhere public.

## Configuration

Profiles: `local` (default), `docker`, `prod`, and `test` (test sources only).

| Variable | Used by | Description |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | all | `local` (default), `docker` or `prod` |
| `JWT_SECRET` | docker, prod | Signing secret, **at least 32 characters**. Required: there is no default outside the `local` profile |
| `SPRING_DATASOURCE_URL` | docker, prod | e.g. `jdbc:mysql://HOST:3306/DB?useSSL=true&serverTimezone=UTC` |
| `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` | docker, prod | Database credentials |
| `REDIS_HOST` / `REDIS_PORT` | docker | Redis location in Compose |
| `REDIS_URL` | prod | e.g. `rediss://default:PASSWORD@HOST:6379` |
| `APP_BASE_URL` | docker, prod | Public URL used to build short links |
| `PORT` | optional | HTTP port, default 8080 |

Fixed in `application.properties`: JWT expiry 15 minutes (`jwt.expiration=900000`), cache TTL 24 hours, `spring.jpa.hibernate.ddl-auto=update`, `spring.jpa.open-in-view=false`.

## Testing

```bash
./mvnw test
```

**60 automated tests.** No MySQL or Redis is needed:

| Area | Tests |
|---|---|
| `UrlService` (unit, Mockito) | 9 |
| `AuthService` (unit) | 5 |
| `JwtService` (unit) | 5 |
| `RateLimiterService` (unit) | 2 |
| `Base62Encoder` | 4 |
| Request validation (`ShortenRequest`) | 5 |
| Controllers: auth, URL management, redirect (MockMvc and direct, services mocked) | 18 |
| Cache behaviour (in-memory cache manager standing in for Redis, mocked repository) | 3 |
| End-to-end flow on H2 through the real Spring context and security chain (register, login, shorten, redirect, list, delete, 401s, rate limit, 404) | 8 |
| Context loads | 1 |

**What the tests do not cover:** they run on H2 and in-memory caching, so MySQL-specific behaviour (including the binary-collation fix) and real Redis behaviour are not exercised automatically. Testcontainers is the planned next step.

## Performance

A local benchmark on one laptop (MySQL and Redis in Docker, 50 `curl` requests after warm-up): median redirect about **3.0 ms with the Redis cache** versus about **4.5 ms without it** (`--spring.cache.type=none`).

Treat this as indicative only: `curl` process and connection overhead is part of each measurement, the sample is small, and MySQL on the same machine has a warm buffer pool. A load tool (wrk, hey or k6) with p95/p99 would be a better measurement.

## Design decisions

- **Short codes from the database id** instead of random strings or an in-memory counter: no collisions and no coordination between instances. Trade-off: codes are sequential, so they can be enumerated (see limitations).
- **302, not 301**, so every click reaches the server, deletion takes effect immediately, and click analytics remain possible.
- **Cache-aside with explicit eviction** on delete and no caching of misses, so a deleted link stops working immediately and a newly created code is never hidden by a cached "not found".
- **Binary collation on `short_code` and `long_url`.** MySQL's default collation (`utf8mb4_0900_ai_ci`) is case-insensitive, which made distinct Base62 codes such as `q1a` and `q1A` collide on the unique index. `src/main/resources/schema-mysql.sql` switches the two columns to `ascii_bin` / `utf8mb4_bin` after Hibernate creates the tables (`spring.jpa.defer-datasource-initialization=true`). It runs at startup for the `local`, `docker` and `prod` profiles.
- **Ownership enforced in the query:** delete uses `findByShortCodeAndUser`, so another user's code is indistinguishable from a missing one (`404`).
- **Security rule order:** `/api/**` is matched as authenticated before the blanket public `GET /**` rule (needed for the redirect route), so `GET /api/urls` is protected.
- **Rate limiting only on link creation**, the write path; client IP is read from `CF-Connecting-IP`, then the first `X-Forwarded-For` entry, then the remote address.

## Known limitations

These are deliberate scope limits of a learning project, listed so the behaviour is clear.

**Security**
- Short codes are sequential (`Base62(100000 + id)`), so every link in the system can be enumerated.
- URL validation only checks the `http(s)://` prefix and length. It does not block private or loopback hosts, the service's own host (redirect loops), or known-malicious sites, and there is no email verification.
- The rate limiter's `CF-Connecting-IP` / `X-Forwarded-For` handling trusts client-supplied headers when the app is not behind a proxy that sets them, so the limit can be bypassed or its memory use inflated.
- Rate-limit buckets live in an in-memory map and are never evicted; they are per instance and not shared. Login, registration and redirects are not rate limited. 5 requests/minute per IP is strict for shared networks.
- Tokens last 15 minutes with no refresh or revocation, and are stored in `localStorage`. The filter also reads the user from MySQL on every authenticated request.
- Concurrent registration of the same email can surface as a `500` (no handler for the unique-constraint violation); emails are not normalised on the server.
- Swagger UI is public in every profile, including `prod`.

**Reliability and data**
- Redis is a hard dependency for redirects: no cache error handler is configured, so there is no fallback to MySQL if Redis is unavailable. Unknown codes are never cached, so repeated misses always reach MySQL.
- Schema is created with `ddl-auto=update` and the collation script re-runs on every startup; there are no migrations (Flyway/Liquibase).
- Duplicate detection (`findByLongUrlAndUser`) scans `long_url` without an index and has no uniqueness guarantee under concurrency.
- `GET /api/urls` is not paginated.

**Operations**
- No CI pipeline; tests are run manually.
- No health endpoint or metrics.
- The container runs as root; the Compose file publishes the database ports with default credentials.

## What I learned

- **Database defaults can break application logic.** The case-insensitive MySQL collation silently merged distinct short codes. I learned to check how the database compares strings, not just what my Java code does, and that a column's collation is part of the data model.
- **Tests can only prove what their environment can.** My unit and end-to-end tests ran green on H2, which is case-sensitive, so none of them could have caught the collation bug. That is why Testcontainers against real MySQL and Redis is the next step.
- **Caching is mostly about invalidation.** Adding `@Cacheable` was the easy part. The real work was deciding what must never be cached (misses), what must be evicted (deleted links), and what happens when the cache is unavailable (still an open gap).
- **Spring Security rule order matters.** `GET /**` is public so redirects work, so `/api/**` has to be matched as authenticated first. Before that fix, `GET /api/urls` was reachable without a token. A malformed or expired JWT must also be treated as "not authenticated" (`401`) rather than crashing with a `500`.
- **Generating IDs is a trade-off.** Deriving codes from the database id gives uniqueness for free across instances, but makes codes guessable. I now see ID design as a choice between simplicity, uniqueness and privacy.
- **Small details in auth are real constraints.** BCrypt only uses the first 72 bytes, so the password limit is 8 to 72 characters. Using the same error for unknown email and wrong password avoids confirming which emails exist.
- **Honest documentation beats polished documentation.** Writing the limitations (in-memory rate limiter, no migrations, no CI, trusted headers) forced me to understand where the design is weak, which is the best preparation for explaining it.
- **Measure properly before claiming speed-ups.** A 50-request `curl` timing is a rough signal, not a benchmark. Next time I will use a load tool and report percentiles.

## Roadmap

- Flyway migrations and Testcontainers tests (MySQL collation, Redis) in CI
- Non-sequential short codes
- Redis-backed, evicting rate limiter; limits on login and registration; trusted-proxy handling
- Cache error handler with DB fallback, short-TTL negative cache, `sync = true` on the cache lookup
- Stronger URL validation and abuse checks
- Click analytics, custom aliases, link expiry
- Actuator health/metrics, non-root container image, GitHub Actions pipeline

## Project structure

```
src/main/java/com/urlshortener
├── config/        Swagger / OpenAPI configuration
├── controller/    Auth, URL management, redirect and home controllers
├── dto/           Request/response objects with validation
├── exception/     Custom exceptions and the global handler
├── model/         JPA entities (User, Url)
├── repository/    Spring Data repositories
├── security/      JWT service, authentication filter, security configuration
├── service/       Auth, URL and rate-limiter services
└── util/          Base62 encoder
src/main/resources
├── application*.properties   common + local / docker / prod profiles
├── schema-mysql.sql          case-sensitive columns for MySQL
└── static/                   web UI (HTML, CSS, JavaScript)
src/test                      unit, controller, cache and end-to-end tests
Dockerfile, docker-compose.yml
```

## License

Open source, for learning and reference.

## Author

**Madhuri H S** · [LinkedIn](https://www.linkedin.com/in/madhuri-h-s/) · [GitHub](https://github.com/MADHURI-HS)
