# URL Shortener Service

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9.16-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Build Status](https://img.shields.io/github/actions/workflow/status/daniel-castilho/url-shortener-service/ci.yml?branch=main&label=Build&logo=github-actions&logoColor=white)
![Coverage](https://img.shields.io/badge/Coverage-70%25-brightgreen?logo=codecov&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

URL Shortener Service is a high-performance link-shortening API built with **Java 25**, **Spring Boot 4.1.1**
and a **Hexagonal Architecture (Ports & Adapters)**. Its business core (`core` package) is free of
framework and adapter dependencies — the shortening logic talks only to abstractions (ports), which
keeps the application testable, swappable and independent of the persistence, cache and web
technologies used by the `infra` layer.

## Table of Contents

- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Commands](#commands)
- [Testing](#testing)
- [API & Documentation](#api--documentation)
- [Current State](#current-state)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Language & Framework** | ![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=for-the-badge&logo=spring&logoColor=white) |
| **Web Server** | ![Tomcat](https://img.shields.io/badge/Tomcat-11-F8DC75?style=for-the-badge&logo=apache&logoColor=black) ![Virtual Threads](https://img.shields.io/badge/Virtual_Threads_(Loom)-00C4CC?style=for-the-badge) |
| **Build & Dependencies** | ![Maven](https://img.shields.io/badge/Maven_Wrapper-3.9.16-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white) |
| **Database** | ![MongoDB](https://img.shields.io/badge/MongoDB_6.0-47A248?style=for-the-badge&logo=mongodb&logoColor=white) |
| **Cache** | ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Redisson](https://img.shields.io/badge/Redisson-4A90E2?style=for-the-badge) ![Caffeine](https://img.shields.io/badge/Caffeine-DA5B0B?style=for-the-badge) |
| **Security** | ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white) |
| **Resilience** | ![Resilience4j](https://img.shields.io/badge/Resilience4j-008282?style=for-the-badge) |
| **Observability** | ![Micrometer](https://img.shields.io/badge/Micrometer-0067B8?style=for-the-badge) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) |
| **API Docs** | ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black) |
| **Testing** | ![JUnit 5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white) ![Mockito](https://img.shields.io/badge/Mockito-D43A2A?style=for-the-badge&logo=mockito&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-262261?style=for-the-badge&logo=testcontainers&logoColor=white) ![RestAssured](https://img.shields.io/badge/REST_Assured-000000?style=for-the-badge&logo=rest-assured&logoColor=white) |

- **Web:** Spring Web + **Tomcat 11** with **Virtual Threads** enabled.
- **Data:** Spring Data MongoDB (`auto-index-creation: false`; schema managed by versioned in-code
  migrations via `MongoSchemaMigrator`) and Spring Data Redis.
- **Cache:** **Caffeine** local (L1, default 100 items / 5s TTL — configurable via `app.cache.l1-*`)
  → **Redis** (L2, 24h TTL + jitter) →
  MongoDB. A **Redisson Bloom Filter** short-circuits the Redis `get` for codes that certainly do not
  exist; a bloom-negative is treated as a lightweight cache-miss and resolved by `findById` (Policy B).
  The Bloom filter short-circuits **only the Redis `get`**, not the MongoDB lookup.
- **Scale-out:** stateless instances behind nginx (`deploy/proxy/nginx.conf` weighted upstream +
  systemd template `deploy/url-shortener@.service`); per-IP rate limiting is **global** via a Redis
  token bucket shared across instances; L1 staleness bounded ≤5s. Decisions recorded in
  `docs/adr/0001-0004`; horizontal scale validated with 2 instances + LB under 2× load
  (`tasks/epic-6/epic-6-dod.md`).
- **ID generation (locked identity model):** cryptographically random **Base62** codes
  (`SecureRandom`, alphabet `0-9A-Za-z`, default length **7** via `app.shortener.code-length`).
  Collisions retry on the unique `_id`. **No Hashids, no Redis counter, no sequential codes.**
  The same original URL may be shortened many times (no unique index on `originalUrl`).
  `409 Conflict` means only “custom alias already exists”. See `docs/data-model-decisions.md`.
- **Resilience:** Resilience4j circuit breakers for the rate limiter / ID generator and the database.
- **Security:** Spring Security + **jjwt** 0.12 (HS256, access + refresh tokens), **BCrypt** hashing.
  Stateless bearer auth stays first-class (mobile/CLI); **additively** (ADR 0010) login/register/
  refresh also set an **HttpOnly cookie pair** for the same-origin SPA (`access_token` `Path=/`
  replay, `refresh_token` limited to `Path=/api/v1/auth/refresh`; `Secure; SameSite=Lax`), with
  `GET /api/v1/auth/me` and `POST /api/v1/auth/logout` for the SPA lifecycle.
- **API docs:** springdoc-openapi (Swagger UI) + **Actuator** (`health`, `metrics`, `prometheus`,
  `circuitbreakers`).

## Architecture

The application follows a hexagonal (Ports & Adapters) layout with a strict inward dependency rule:

```
src/main/java/com/example/urlshortener/
├── Application.java                      # Spring Boot entry point
├── core/                                 # 🧠 DOMAIN — pure business logic
│   ├── exception/                        # Domain exceptions (UrlNotFound, AliasExists, QuotaExceeded)
│   ├── idgeneration/                     # UrlIdGenerator + strategies (random / vanity) — composite
│   ├── model/                            # Entities & value objects (ShortUrl, Url, User, ClickEvent…)
│   ├── ports/
│   │   ├── incoming/                     # Use-case contracts (ShortenUrlUseCase, GetUrlUseCase)
│   │   └── outgoing/                     # Outbound ports (Repository, Cache, Metrics, Analytics, RateLimiter…)
│   ├── service/                          # Use-case orchestration (UrlShortenerService, QuotaService)
│   └── validation/                       # ReservedWordsValidator
└── infra/                                # ⚙️ ADAPTERS — framework & cloud
    ├── adapter/
    │   ├── input/rest/                   # REST controllers, DTOs, GlobalExceptionHandler
    │   └── output/
    │       ├── analytics/                # Async click-event queue + batched worker
    │       ├── persistence/              # Mongo repositories, entities & mappers
    │       └── redis/                    # Redis cache, bloom filter, rate limiter
    ├── config/                           # Spring beans, security, Tomcat, OpenAPI, native hints
    ├── observability/                    # Micrometer metrics service & adapter
    └── security/                         # JWT filter, token provider, UserDetailsService
```

**Boundary rules:**

- `core/` must never import `ca.tyny.urlshortener.infra.*` nor any framework adapter. It depends
  only on its own models, ports and services.
- `core/` services depend on **outbound ports** (interfaces) — not on concrete implementations — so
  Mongo, Redis and the cache are swappable behind those ports.
- `infra/` implements the outbound ports and exposes them through `config` beans.

> **Known exception (tracked in the roadmap):** `core/service/UserService` currently imports
> `infra` classes directly (`MongoUserRepository`, `JwtTokenProvider`, REST DTOs) and `core/` mixes
> in a few Spring annotations. The intended boundary is enforced for the URL-shortening flow; the
> user-service layer is the remaining piece to refactor.

## Requirements

- JDK 25
- Maven 3.9.16 (via the bundled **`./mvnw`** wrapper)
- Docker and Docker Compose

## Getting Started

### 1. Start the external services

With Docker running, start MongoDB and Redis via Docker Compose:

```sh
docker-compose up -d
```

This starts `mongo:6.0` and `redis:alpine`. MongoDB indexes are managed on startup by the
application's versioned schema migrations (`MongoSchemaMigrator`, versions `V1`–`V9`, recorded in the
`schema_migrations` history; `auto-index-creation` is off).

### 2. Run the application

```sh
./mvnw spring-boot:run
```

Also available as a container (multi-stage `Dockerfile`, non-root user, healthcheck):

```sh
docker build -t url-shortener-service .
docker run --network url-shortener-url-shortener-net -p 8080:8080 url-shortener-service
```

**Disposable backend for frontend E2E / staging** (`docker-compose.e2e.yaml`): a single-command
Mongo + Redis + API stack with no local JVM needed, plus a seed script and a readiness
checklist:

```sh
docker compose -f docker-compose.e2e.yaml up --build
bash scripts/seed-e2e.sh
```

See `docs/e2e-backend.md` (how it works, admin via `APP_ADMIN_EMAILS`, rate-limit knobs) and
`docs/staging-readiness.md` (version/health/auth/cookie checks).

The application is available at `http://localhost:8080` (Swagger UI, see below).

> The default config in `src/main/resources/application.yaml` points MongoDB and Redis at
> `localhost` and ships a **dev-only** `APP_JWT_SECRET`. Override it via environment variables in
> production — the JWT provider validates the secret at startup and warns when the bundled default
> is used. Short codes do **not** use a salt.

## Commands

| Purpose | Command |
| :--- | :--- |
| Run the dev server | `./mvnw spring-boot:run` |
| Run unit tests (no Docker needed) | `./mvnw test` |
| Run the integration suite (needs Docker + Testcontainers) | `./mvnw test -Dtest='*IT'` |
| Full gate (unit + IT + jar) | `./mvnw verify` |
| Build the jar | `./mvnw clean package` |
| Build the GraalVM native binary | `./mvnw clean package -Pnative` |
| Start external services (Mongo + Redis) | `docker-compose up -d` |
| Stop external services | `docker-compose down` |

## Testing

- **Unit tests** — exercise the `core` layer (models, ID generation, services, quota) with JUnit 5 +
  Mockito, no Spring context, no I/O. Run with `./mvnw test`.
- **Integration tests** — use **Testcontainers** to boot real MongoDB and Redis in Docker and validate
  persistence, cache, rate limiting and the redirect path. Target naming is `*IT` (run with
  `./mvnw test -Dtest='*IT'` or `./mvnw verify`).

## API & Documentation

### Interactive documentation (Swagger UI)

Swagger is **on by default in dev/staging and off only in `prod`** (`app.security.swagger.enabled`;
override anywhere with `APP_SECURITY_SWAGGER_ENABLED`). The `prod` profile boots fail-closed —
`ProdConfigValidator` aborts if Swagger is ever enabled there, even via env. With the application
running, open the API docs:

- **URL:** [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- **Raw spec:** [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)

### Endpoint summary

| Domain | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/v1/auth/register` | Register a new user (name, e-mail, password ≥ 6 chars) and return an access + refresh token + an **HttpOnly cookie pair** (`access_token`, `refresh_token`). Fails `400` if the e-mail is already in use. |
| | `POST` | `/api/v1/auth/login` | Authenticate and return an access + refresh token + the **HttpOnly cookie pair** (`access_token` `Path=/`; `refresh_token` `Path=/api/v1/auth/refresh`; both `Secure; SameSite=Lax`; Max-Age = JWT TTLs). `429` on per-IP rate limit (AUTH scope). |
| | `POST` | `/api/v1/auth/refresh` | Exchange a valid refresh token (JSON body **or** the `refresh_token` cookie) for a new access token; re-sets the cookie pair. `401` if neither is provided; `429` on per-IP rate limit (AUTH scope). |
| | `GET` | `/api/v1/auth/me` | Return the authenticated caller's `{userId, email, role, name}` — works with a `Bearer` header **or** the `access_token` cookie. `401` when anonymous. |
| | `POST` | `/api/v1/auth/logout` | Clear both auth cookies (idempotent, `204` even for anonymous callers). |
| **URLs** | `POST` | `/api/v1/urls` | Shorten a URL. Anonymous allowed; `customAlias` (vanity, `^[a-zA-Z0-9-_]*$`, **max 64 chars**) requires authentication; optional `ttlSeconds` (bounded by `app.shortener.max-ttl-seconds`, default 1 year, `null` = never expires). `429` on rate limit. The `shortUrl` field is the **canonical public URL** (see `docs/backend-frontend-contract.md`). |
| | `GET` | `/api/v1/urls` | List the **caller's** links (archived included), newest first, cursor-paginated (`?limit=&cursor=`; `limit` capped at 100, malformed cursor → `400`). Requires authentication. |
| | `GET` | `/api/v1/urls/{id}` | Get one link's details (owner only; `403` for non-owner, `404` unknown). |
| | `PATCH` | `/api/v1/urls/{id}` | Partially update a link — only **supplied** fields change; `expiresAt`/`utm` present-and-`null` clears. Owner only. Archived links are immutable (`400`). |
| | `DELETE` | `/api/v1/urls/{id}` | **Soft-delete** (archives) a link; idempotent; owner only. The redirect then returns `404`. |
| **Redirect** | `GET` | `/{id}` | Resolve a short code and redirect (`302`) to the original URL. `404` if unknown or archived, `410 Gone` if expired, and never blocks on analytics. |

### Monitoring endpoints (Actuator)

- **Health:** `GET /actuator/health` (status + details)
- **Metrics:** `GET /actuator/metrics` and `GET /actuator/prometheus` (Micrometer / Prometheus)
- **Circuit breakers:** `GET /actuator/circuitbreakers` (Resilience4j state)

Custom business metrics exposed via Micrometer form a **frozen contract** enforced by
`scripts/check-metrics-frozen.sh` (bound at `verify` + CI; see `docs/observability.md` for the
full table): shorten/redirect counters and timers (`urls.shortened.total`, `redirects.total`,
`shorten.latency`, `redirect.latency`), cache (`cache.hits.total` / `cache.misses.total`,
`bloomfilter.rejections.total`), retrieval and ID-generation timing (`url.retrieval.duration`,
`id.generation.duration`, p50/p95/p99), `urls.expired.total`, `security.ssrf.blocked.total`,
`schema.migrations.*`, and the analytics pipeline series (`analytics.events.*`,
`analytics.queue.depth`, `analytics.rollup.*`, `analytics.retention.*`). Every request carries a
`request_id` MDC correlation id echoed as `X-Request-Id` (`RequestCorrelationFilter`).
Security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
`Referrer-Policy: strict-origin-when-cross-origin`) are applied globally via Spring Security.

## Current State

**Latest tagged release: `v0.18.0`** (Continuous Deploy to the Compose production target —
GHCR image promotion, `deploy.yml` + self-hosted runner, metrics-gated canary hardening /
Epic 25 + auth refresh / custom-domain TLS, 2026-10-06) · see
[CHANGELOG.md](CHANGELOG.md) for the full version history.

Implemented on `main`:

- **Cookie auth (ADR 0010) with terminal refresh** — Bearer and cookie transport both work
  (Bearer wins); cookie-mode refresh answers `200` + rotates the access cookie, and any refresh
  failure (`401`) clears both auth cookies with `Max-Age=0` (scoped to the refresh path only —
  `login`/`me` never touch cookies), enabling the frontend's single-flight coordinator to hard
  logout. `GET /actuator/info` is public and exposes the `build.version` baked in at build time
  for staging/version checks. Full contract: `docs/backend-frontend-contract.md`.
  Disposable E2E backend: `docs/e2e-backend.md` + `docker-compose.e2e.yaml` + `scripts/seed-e2e.sh`;
  staging checklist: `docs/staging-readiness.md`.

- **URL shortening & redirection** — `POST /api/v1/urls` creates a short code; `GET /{id}` performs a
  `302` redirect. URL input is validated against a value object (requires `http://`/`https://`).
  The same long URL may be shortened repeatedly; each call yields a **distinct** code.
- **Canonical public URLs** — every `shortUrl` in API responses (shorten, list, detail, PATCH,
  admin) is built by a single resolver: custom-domain links resolve to `https://<domain>`, others
  to `app.shortener.public-base-url` (`APP_PUBLIC_BASE_URL`; required with `https://` in the prod
  profile), falling back to the request origin when unset. `X-Forwarded-*` is never trusted
  implicitly. Full contract: `docs/backend-frontend-contract.md`. Custom aliases are capped at
  **64 characters** (DTO + business layer + OpenAPI).
- **Custom domains with automated TLS** — claimed domains are TXT-verified, links bind to them
  and resolve to `https://<domain>`; the supported edge is **Caddy on-demand TLS** gated by the
  app's ACTIVE-domain registry (`/internal/edge/domain-ask`, shared `EDGE_ASK_TOKEN`) — one
  certificate per customer domain, provisioned and renewed automatically via ACME; revoked
  domains are refused by both the edge (ask → 404) and the app (host matching → 404). Full
  architecture and lifecycle: `docs/custom-domain-edge.md`.
- **ID generation (locked model)** — random **Base62** (`SecureRandom`), default length 7, bounded
  retry on `_id` collision. Generated codes and vanity aliases are namespace-isolated (length /
  alphabet / reserved words). `409` is **only** “custom alias already exists”.
  No URL dedup: the same long URL may be shortened repeatedly, each call yielding a **distinct**
  code.
- **Link expiry (TTL) — landed.** Optional `ttlSeconds` on `POST /api/v1/urls` (positive, server-capped
  via `app.shortener.max-ttl-seconds`, `null` = never expires) becomes an `expiresAt` `Instant` on the
  short URL. The redirect path checks expiry **eagerly** (application logic is the source of truth): an
  expired link returns **`410 Gone`**, an unknown code `404`, a valid code `302`. Expired links are
  never served from cache: the cache value carries `expiresAt` and the Redis TTL is capped at the
  remaining time. A **MongoDB TTL index** on `expiresAt` (migration `V5`) purges expired rows on the
  database side (~60 s cadence). Schema is now managed by a **versioned in-code migration runner**
  (`MongoSchemaMigrator`, `schema_migrations` history, checksummed, fail-fast) — `IndexMigration` is
  retired.
- **Custom aliases (vanity URLs)** — authenticated users can create custom slugs; blocked reserved
  words, plan-minimum alias length, and quota enforcement per subscription plan (`FREE`/`SILVER`/
  `GOLD`/`DIAMOND`).
- **Multi-level caching** — Caffeine L1 → Redis L2 with **TTL jitter** (anti-stampede) and a Redisson
  **Bloom filter** to short-circuit lookups of non-existent codes.
- **Async click tracking** — redirects enqueue click events fire-and-forget onto a **durable Redis
  Stream** (bounded, survives restarts); a self-healing worker persists them to a `click_events`
  collection and increments the per-link `clickCount` atomically (`$inc`). Analytics failure never
  blocks or fails a redirect (fail-open).
- **Rate limiting** — per-IP token-bucket over Redis on **shorten, redirect and auth endpoints**, independent scopes (SHORTEN/REDIRECT/AUTH), configurable via `rate-limiter.limit` / `rate-limiter.window`, `rate-limiter.redirect-limit` / `rate-limiter.redirect-window` and `rate-limiter.auth-limit` (default 10) / `rate-limiter.auth-window` (default PT1M). The AUTH scope protects `POST /api/v1/auth/login` (brute-force) and `POST /api/v1/auth/refresh` (token harvesting) per IP. Trusted-proxy CIDR IP resolution; fails open (does not block) if Redis is unavailable. 429 responses include `Retry-After`, `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` headers.
- **Security hardening** — Actuator endpoints tiered: liveness/readiness/info public; health detail requires ADMIN; metrics/prometheus require ADMIN or METRICS_VIEWER; other actuator endpoints require ADMIN. Swagger enabled by default in dev/staging, disabled (and fail-closed) in prod. Health detail defaults to `when-authorized`. Swagger conditionally loaded via `@ConditionalOnProperty`. **SSRF protection** rejects destinations resolving to private/internal/link-local/metadata IPs — including IPv6 literals (`[::1]`) — with a `security.ssrf.blocked.total` metric; blocked destinations log **host + reason**, never the full URL (CWE-117 sink sanitizer in every client-controlled log site). **Security headers** (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`) applied globally via Spring Security. **OWASP Dependency-Check** gate bound to `verify` (fail CVSS ≥ 7), with the NVD data primed from the ODC-maintained nightly mirror (`nvdDatafeedUrl`, `DependencyCheck_Builder`) so cold CI syncs take ~2 min instead of the NVD API's hour-long retry storms. The suppression file is not empty by policy accident: `org.webjars:swagger-ui` is pinned to 5.36.0 (DOMPurify 3.4.17) to clear CVE-2026-116803/CVE-2026-116804, with `springdoc.swagger-ui.version` kept in lockstep in `application.yaml`, and only CVE-2026-144292 (no upstream fix bundled yet) carries a dated reachability suppression (AGENTS.md debt 43). `scripts/check-security.sh` (+ self-test) enforces the invariants in CI (`security-check` job).
- **Branded domains (Phase C) — landed.** Authenticated users can **claim** a custom domain, prove ownership via a DNS TXT record (`verify`), and the domain is **activated** once verified. Shortening under a claimed domain (`POST /api/v1/urls` with `domain` or `PATCH /api/v1/urls/{id}`) is allowed only for the owner; the redirect path enforces a **strict mirror**: a link bound to `brand.example.com` resolves **only** when the `Host` header matches that domain — never under the default host, never under another user's domain. Links without a custom domain still resolve under the default host. Owner-scoped CRUD on `/api/v1/urls` supports setting/clearing the `domain` field. See `docs/data-model-decisions.md` → *Branded Domains*.
- **Rich click analytics (Phase C) — landed.** Click events capture `referrer`, `device` (mobile/desktop/tablet/bot) and `country` (GeoIP2, opt-in via `app.analytics.geo.enabled`). A scheduled **`click_daily` rollup** (migration V9) pre-aggregates per `(shortCode, UTC day)` with clicks, breakdown maps (device/country/referrer value counts) and **approximate unique visitors** via Redis HyperLogLog (PFADD in worker, PFCOUNT in query, on by default). The endpoint `GET /api/v1/urls/{id}/clicks?unit=day|hour&from=&to=` returns a time series + breakdown, owner-guarded (401/403/404). Hourly series derives from raw events (bounded to 30 days). All enrichment is worker-side; the redirect path stays fast (no enrichment, no HLL). See `docs/data-model-decisions.md` → *Analytics*.
- **Fault tolerance** — Resilience4j circuit breakers (`databaseCb` fail-fast for Mongo,
  `rateLimiterCb` fail-open for the rate limiter / ID generator), exposed via Actuator.
- **Reliability contract (Epic 7)** — failure modes are contracted per dependency
  (`docs/reliability.md` matrix 7.1, ADR 0005 fail-open Redis/analytics, ADR 0006 at-least-once):
  Redis-down keeps the redirect path green with elevated latency, Mongo-down fast-fails (biased open)
  with automatic recovery. The analytics worker's Redis-stream **PEL is genuinely reclaimed** on
  crash-recovery (drain before `lastConsumed()`), and a DR drill with real numbers (dump/restore via
  `scripts/backup-mongodb.sh`/`restore-mongodb.sh`, fault injections) is documented with runbooks in
  `docs/release-runbook.md` §5b.
- **Auth & users** — stateless JWT (HS256, access + refresh), BCrypt password hashing, `FREE` plan by
  default. Bearer tokens are the documented API contract; cookie-based transport (HttpOnly dual-write,
  ADR 0010) is an **additive** convenience for same-origin SPAs — bearer and cookie are the same JWT
  bytes, and Bearer wins when both reach a request.
- **Observability (four pillars)** — Micrometer metrics + Prometheus endpoint with latency
  percentiles and the `id.generation.duration` / `url.retrieval.duration` timers; OpenTelemetry
  tracing via Spring Boot auto-instrumentation (`micrometer-tracing-bridge-otel`) exported through
  OTLP/HTTP with 10% head sampling and collector **tail-sampling that always keeps ERROR traces**
  (`deploy/otel/otel-collector-config.yml`); `traceId`/`spanId` MDC in logs; **SLOs** — availability
  99.9%, latency p99 < 200 ms, error rate < 0.1% (`docs/slos.md`, Prometheus recording rules +
  burn-rate alerts under `deploy/monitoring/`); Grafana dashboards (`dashboards/`); k6 load tests
  (`load-tests/`, manual dispatch via `.github/workflows/load-test.yml`) and baselines
  (`docs/load-test-baseline.md`). Tracing is fail-open, proven by `TracingFailOpenIT`. See
  `docs/observability.md`.
- **Links as Resource — landed.** Authenticated, owner-scoped link management under `/api/v1/urls`:
  cursor-paginated **list** of the caller's links (archived included, `deletedAt` exposed; order
  `createdAt DESC, _id DESC`; opaque Base64url cursor; `limit` capped at 100; malformed cursor → 400),
  **get** details (owner only, 403 otherwise), **PATCH** partial update applying **only supplied
  fields** (`@JsonAnySetter` presence capture; `expiresAt`/`utm` present-and-`null` clears; archived
  links immutable) and **DELETE = soft delete** (`deletedAt`, idempotent; the `GET /{id}` redirect
  returns `404` for archived codes). Mutations **evict** the Redis/L1 cache entries so no stale
  destination is ever served. Unauthenticated → `401`; non-owner → `403` (application-layer, both
  tested). See `docs/data-model-decisions.md` → *Links as Resource*.
- **API docs** — springdoc OpenAPI / Swagger UI, bean validation and structured error responses via a
  global exception handler.
 - **Quality gates** — `./mvnw verify` enforces JaCoCo coverage (LINE ≥ 60%, BRANCH ≥ 60%), SpotBugs
   static analysis (effort Max, threshold High), integration/E2E suites via Testcontainers, and an
   architecture boundary check with self-test. `core/` is framework-free: no Spring/Lombok
   annotations; beans are wired explicitly in `infra/config`. **Living specifications:** every
  Business Component declares its EARS requirements in `package-info.java` — all six are
  spec-complete (RateLimiting, Cache, Auth, Analytics, Persistence, UrlShortener; 35 requirements,
  34 traced, 97%); tests link to requirements via `@TracesRequirement` and
  `scripts/check-living-spec.sh` (+ self-test) enforces ≥ 90% traceability in CI and at tag time.
- **Release engineering (Epic 8) — landed.** `v0.14.0` is an end-to-end released artifact: build
  identity via `<revision>` + flatten-maven-plugin; the **`release.yml`** pipeline gates every tag
  (verify + bash gates + promtool/amtool + CHANGELOG) then runs k6, 8-leg runtime smoke,
  restore drill (RTO ≤ budget) and publishes a GitHub Release with jar + `SHA256SUMS` + CycloneDX
  SBOM after **Trivy HIGH/CRITICAL** and non-root image gates. Blue-green bare-metal cutover
  (`scripts/deploy.sh`, canary 10→30→100, fail-closed abort naming the step) and rollback
  (`scripts/rollback.sh`) follow ADR 0007/0008; scheduled verified backups
  (`scripts/backup-mongodb.sh` + systemd timer, manifest with per-collection counts,
  `restore-mongodb.sh --verify`). See `docs/release-engineering.md`.
- **Docker Compose production stack (`deploy/compose/`) — landed.** Single-host deployment used
  on the deploy host: Caddy TLS edge (`tyny.ca` → `www.tyny.ca`), Mongo/Redis/App/Prometheus
  bound to loopback or the internal network, operator-BasicAuth Prometheus scrape, OTel
  collector, and daily verified Mongo backups via user crontab. First run:
  `cp deploy/compose/.env.example .env && chmod 600 .env && bash deploy/compose/bootstrap.sh`
  (bootstrap renders the git-ignored `prometheus/operator_password` fail-closed; secrets are
  never committed). Runbook: `docs/release-runbook.md` §1 → *Docker Compose deployment*;
  local guide: `deploy/compose/README.md`. Continuous Deploy is wired end-to-end and live:
  GHCR image from `release.yml`, manual `deploy.yml` dispatch (environment approval, smoke via
  `scripts/smoke-compose.sh`, fail-closed rollback) on the self-hosted `prod-host` runner —
  production runs the `v0.18.0` GHCR image. Remaining CD work (staging + metrics-canary wiring
  on this target) is tracked in `AGENTS.md` debt 41.

> **Scope note adapted from the original README:** earlier revisions of this README overclaimed
> (e.g. "invalid IDs never reach the database", persisted analytics). The documentation now reflects
> the code as it stands, and remaining gaps are listed in the Roadmap and in `AGENTS.md` (debt matrix).

## Roadmap

Deliberately not implemented yet (candidate backlog, in priority order):

- **Refactor `core/service/UserService`** — the remaining architectural exception: it still imports
  `infra` classes directly (`MongoUserRepository`, `JwtTokenProvider`, REST DTOs). See the "Known
  exception" note in the [Architecture](#architecture) section.
- **Fix the GraalVM native build** — correct the `mainClass` in the `native` profile, and verify the
  documented startup/memory targets under load.
- **Promote the k6 redirect gate to blocking** — the `p95 < 200 ms` / `error < 0.1%` threshold is
  currently a consultative baseline; it becomes a blocking CI gate after 2–3 calibration runs
  (`.github/workflows/load-test.yml`).

> Everything previously tracked here has **landed** — Links as Resource, real analytics persistence,
> redirect-path rate limiting, TTL/link expiry, the locked identity model, framework-free `core`,
> destination validation, operational-exposure tightening, observability (four pillars), operational
> excellence, and the maintainability/security/observability/performance/scalability/reliability
> hardening of Epics 1–7. See [CHANGELOG.md](CHANGELOG.md) for the per-version history.

## Documentation

| Document | Purpose |
| :--- | :--- |
| `README.md` | This file — overview, architecture, setup and testing |
| `AGENTS.md` | Contributor/agent rules, architecture, debt matrix |
| `CHANGELOG.md` | Release history (Keep a Changelog) |
| `docs/data-model-decisions.md` | Locked identity model (Base62, no URL dedup, namespace isolation) |
| `docs/backend-frontend-contract.md` | Backend ↔ frontend integration contract (canonical URLs, alias rules, pagination, 429, cookies, proxies, Swagger) |
| `docs/custom-domain-edge.md` | Custom-domain edge: on-demand TLS provisioning/renewal, ask endpoint, domain lifecycle, revocation |
| `docs/coding-standards.md` | Day-to-day Java/Spring conventions |
| `docs/testing-playbook.md` | How to design, run and maintain tests |
| `docs/twelve-factor.md` | Twelve-factor compliance |
| `docs/observability.md` | Metrics, tracing, SLOs, dashboards and runbooks |
| `docs/slos.md` | SLO definitions, error budgets, burn-rate alerting |
| `docs/load-test-baseline.md` | k6 load-test baselines (p50/p95/p99 vs SLOs) |
| `docs/performance-profiling.md` | JFR profiling of the hot path (GC, allocation, lock contention) |
| `docs/reliability.md` | Failure-mode matrix (fail-open / fail-closed) and incident playbooks |
| `docs/release-engineering.md` | Release contract: artifact promotion, blue-green, verified backups |
| `docs/spec-driven-development-report.md` | Living-spec adoption report (historical analysis, now implemented) |
| `docs/handoff-dod.md` | Definition of done for release handoffs |
| `docs/release-runbook.md` | Operate and release the service |
| `docs/lessons.md` | Durable engineering lessons |
| `MONGODB_ARCHITECTURE.md` | MongoDB layering and data-model notes |
| `docker-compose.yaml` | MongoDB + Redis for local development |
| `pom.xml` | Dependency, build and native-image configuration |

## Contributing

The URL Shortener Service is developed solo/AI-assisted. Before contributing, read
[AGENTS.md](AGENTS.md) (binding rules for both humans and agents — architecture boundaries, the
Base62 ID-generation standard, no-URL-dedup, redirect-path integrity), the
[coding standards](docs/coding-standards.md) and the [testing playbook](docs/testing-playbook.md).
**All code, configuration, and documentation must be in English** — this includes comments, commit
messages, documentation, DTOs, and error codes. Keep the full gate green (`./mvnw verify`) and
update `README.md` / `AGENTS.md` / `CHANGELOG.md` in the same change set (AGENTS.md rule 10).

## License

[MIT](LICENSE) © 2026 Daniel Castilho (https://tyny.ca).
