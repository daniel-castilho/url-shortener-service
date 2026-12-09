# Changelog

All notable changes to URL Shortener Service will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project
intends to follow [Semantic Versioning](https://semver.org/) starting from its first tag.

## [Unreleased]

### Fixed
- **Architecture boundary gate fixed** — `scripts/check-boundaries.sh` now excludes Spring Data `*__*` generated classes (`QuotaUsage__Accessor`, `QuotaUsage__Instantiator`) via `grep -v "/\*__"`, passing with 0 violations.
- **Doc-impact gate no longer fails on a rewritten `main`** — after a force-push or re-merge, the push event's `before` SHA can be a dangling commit that `actions/checkout` never fetches, so `git diff before..after` aborted with `Invalid revision range` and turned CI red on a valid tree. The gate now recovers the base with `git fetch origin <sha>` (`--fetch-base-remote`, CI passes `origin`) and, if the object is truly gone, SKIPs with an explicit message (exit 2) instead of failing. Proven by two new self-test cases (recovered dangling base → evaluated; unknown base → SKIP).

### Added
- **Edge preparation for the static frontend (same-origin `/api`)** — the Compose Caddy edge
  now implements the routing law of `url-shortener-web/docs/deploy.md`: `/api*` and
  short-code/alias paths (`^/[A-Za-z0-9_-]{1,64}$`, SPA exclusions) proxy to the Java app
  preserving `Host`/`X-Forwarded-*` and every backend status (`302/404/410/429`), while `/`,
  `/login`, `/register`, `/links/*`, `/admin/*` and assets serve the SPA from
  `${FRONTEND_DIR}/current` (read-only bind mount, `try_files → index.html` fallback with
  SPA-only security headers). `scripts/deploy-frontend.sh` deploys/rolls back the
  frontend artifact independently (GitHub Release download + `sha256sum -c` fail-closed +
  atomic `current` symlink flip; `--placeholder`, `--rollback`, `--current`, `--self-test`
  6/6) — no rebuild, no Caddy reload, no backend touch. Its canonical copy lives in
  `url-shortener-web`; the transitional backend copy was removed with the web CD launch. Runbook gained the edge diagram,
  route table, owners matrix, DNS records (`tyny.ca` A → `<OWNER-PROVIDED-PUBLIC-IP>`, `www` CNAME,
  no AAAA) and read-only verification legs; ACME e-mail set to the operational address.

### Changed
- **CI actions moved to Node.js 24 runtimes** — GitHub now forces `node20` actions onto
  Node.js 24 and warns on every run. `actions/cache` 4.2.0 → 6, `actions/upload-artifact`
  4 → 7 and `actions/download-artifact` 4 → 8 (all `node24`; `checkout@v7` and
  `setup-java@v6` already were). The artifact majors keep the inputs this repo uses
  (`name`/`path`/`run-id`/`github-token`), and `download-artifact@v8` only adds the
  secure-by-default `digest-mismatch: error`; no workflow logic changed.
- **Actuator exposure narrowed at the edge (owner-approved deviation from the web law)** —
  only `/actuator/health/liveness`, `/actuator/health/readiness` and `/actuator/info` are
  proxied publicly; any other `/actuator*` path answers `404` at the edge. Prometheus keeps
  scraping `app:8080` over the compose network and operator endpoints stay on loopback, so
  metrics/health-details are never published (`url-shortener-web/docs/deploy.md` law
  amended to match).
- **HSTS aligned to the routing law** — `Strict-Transport-Security:
  max-age=31536000; includeSubDomains; preload`, now gated by `@tls protocol https`
  (never sent on plain-HTTP `308` apex redirects), matching
  `url-shortener-web/docs/deploy.md` and the Java API values.

### Fixed
- **Security Gate red on every branch: vulnerable DOMPurify inside swagger-ui** — the nightly NVD
  mirror flagged CVE-2026-116803, CVE-2026-116804 and CVE-2026-144292 (DOM XSS /
  `SAFE_FOR_TEMPLATES` bypass, CVSS 10.0) in DOMPurify 3.4.13, bundled by swagger-ui 5.32.14
  (springdoc 3.1.1). `org.webjars:swagger-ui` is now pinned to **5.36.0** (DOMPurify 3.4.17),
  clearing 116803/116804; CVE-2026-144292 has no upstream swagger-ui bundle yet (needs DOMPurify
  ≥ 3.5.0) and is suppressed with a dated reachability rationale (prod disables Swagger UI and
  fail-fasts if enabled; the edge never proxies `/swagger-ui*`). Owner approval 2026-12-09.
- **Doc-impact gate no longer fails on a rewritten `main`** — after a force-push or re-merge, the
  push event's `before` SHA can be a dangling commit that `actions/checkout` never fetches, so
  `git diff before..after` aborted with `Invalid revision range` and turned CI red on a valid tree.
  The gate now recovers the base with `git fetch origin <sha>` (`--fetch-base-remote`, CI passes
  `origin`) and, if the object is truly gone, SKIPs with an explicit message (exit 2) instead of
  failing. Proven by two new self-test cases (recovered dangling base → evaluated; unknown base →
  SKIP).
- **Documentation drift sweep (Rule 8 / Rule 10)** — `docs/spec-driven-development-report.md` was
  Portuguese-only and is now in English (flagged as a historical report; the living-spec conventions
  it proposes are implemented); `AGENTS.md` no longer points at the non-existent
  `/home/user` audit paths (`ROADMAP_CORRECOES.md` is versioned, the audit report is not);
  `docs/twelve-factor.md` moved its two already-shipped TODOs to "resolved" (GraalVM `mainClass`,
  `analytics.queue.depth` gauge); `README.md` describes `MONGODB_ARCHITECTURE.md` as English and
  lists the missing performance/reliability/release documents; `docs/slos.md` and
  `docs/observability.md` describe `analytics.queue.depth` as the Redis-Stream `XLEN` (not the
  consumer-group pending count); the release-runbook footer and a literal `\n` in
  `docs/handoff-dod.md` are corrected.

## [0.18.0] - 2026-10-06

### Fixed
- **Prometheus could not read its operator password (Compose production)** — the rendered
  `prometheus/operator_password` was mode `0600` owned by the deploy user (uid 1000) while the
  Prometheus container runs as uid 65534, so every scrape failed with
  `unable to read basic auth password` and the `url-shortener` target stayed down.
  `bootstrap.sh` now renders the file `0640` and fail-closes unless `PROM_GID` in `.env`
  matches `id -g`; the Compose `prometheus` service gains `group_add: ["${PROM_GID}"]`.
- **Container runtime fixes in `Dockerfile`** — the runtime stage now creates a writable
  `/app/logs` owned by the non-root `spring` user (logback's FILE appender aborted the JVM at
  boot with `Failed to create parent directories for [/app/logs/application.log]`) and the
  healthcheck uses busybox `wget` instead of `curl`, which is not present in the Alpine base
  image (the previous check never succeeded).
- **Terminal refresh failure is a 401 that clears the session (Epic 14 Request 1)** — a refresh
  with a missing, invalid or expired token now answers `401` (previously `400` via an
  `IllegalArgumentException` mapper) and clears **both** auth cookies with `Max-Age=0` and their
  exact paths — scoped to the refresh path only, so `login`/`me` 401s never touch cookies.
  Success stays `200` + dual-write (JSON + cookies, ADR 0010). New `InvalidRefreshTokenException`
  in `core`; `5` new `AuthCookieIT` cases; REQ-AUTH-009 and `docs/backend-frontend-contract.md`
  synced.

### Added
- **Continuous Deploy to the Compose production target (CD Phase 3)** — new `deploy.yml`
  workflow: manual dispatch of a GHCR semver, gated by the `production` environment
  (required reviewer) and serialized by a `deploy-production` concurrency group, runs only on
  the self-hosted `prod-host` runner (never on `pull_request`, public-repo hardening). It
  fail-closes on a dirty/non-`main` host checkout, invalid `.env` or missing GHCR tag, pins
  `APP_IMAGE_TAG`, recreates the app with `compose up --wait`, verifies with the new
  `scripts/smoke-compose.sh` (8 business legs with Host mirror + host-mirror negative + Prometheus
  target + image identity via `--expect-image`) and automatically rolls back to the previous
  tag if anything after the pin fails (run stays red either way). `smoke.sh` gained an optional
  third argument (Host header) for the loopback/mirror legs; `actionlint` config registers the
  `prod-host` runner label; docs synced (`release-runbook.md` §Continuous Deploy,
  `release-engineering.md`, `deploy/compose/README.md`).
- **Release image published to GHCR (CD Phase 2)** — the `release.yml` `release` job now pushes
  the exact image it verified (embedded jar == candidate, non-root gate, Trivy-clean, SBOM'd) to
  `ghcr.io/<owner>/<repo>:<semver>` right after the scan gates, with `packages: write`, semver tag
  only (`latest` never used) and the GHCR reference/digest recorded in the Release body. The
  Compose production stack (`deploy/compose/`) now **pulls** that image (`pull_policy: always`,
  `APP_IMAGE_TAG` required = release semver, fail-closed) and no longer builds locally, closing
  the single-build promotion loop for containers (ADR 0008).
- **Docker Compose production stack (`deploy/compose/`)** — committed single-host deployment for
  the deploy host (Docker Desktop/WSL2): Caddy TLS edge with `tyny.ca` → `www.tyny.ca` redirect,
  Mongo/Redis/App/Prometheus bound to loopback or the internal `172.28.0.0/16` network,
  operator-BasicAuth Prometheus scrape, OTel collector and daily verified Mongo backups via user
  crontab. Ships a committed `.env.example` (placeholders) and an idempotent `bootstrap.sh` that
  renders the git-ignored `prometheus/operator_password` fail-closed — real secrets stay out of
  git. Documented in `docs/release-runbook.md` §1 → *Docker Compose deployment*,
  `deploy/compose/README.md`, `README.md` (Current State) and `AGENTS.md` debt 41
  (Continuous Deploy tracking).
- **Swagger on by default in dev/staging, disabled only in `prod`** — base `application.yaml`
  enables it (`${APP_SECURITY_SWAGGER_ENABLED:true}`), the new `application-prod.yaml` sets the
  prod default to `false`, and `ProdConfigValidator` makes prod boot **fail-closed** if Swagger is
  ever enabled there (even via env). Fixed an Ant matcher bug where the exact `/v3/api-docs` path
  fell through to the authenticated default instead of the Swagger authorization manager.
- **Public `build.version` on `GET /actuator/info` (Epic 14 Request 3)** — `spring-boot-maven-plugin`
  `build-info` goal bakes `<revision>` + build time into the jar; frontends/staging can read
  `build.version` to match the running backend (`ProductionLockdownIT` asserts artifact + version).
- **Disposable E2E backend (Epic 14 Request 2)** — `docker-compose.e2e.yaml` (Mongo + Redis +
  the app image, healthchecked), `scripts/seed-e2e.sh` (demo user + admin + sample links),
  `docs/e2e-backend.md` and `docs/staging-readiness.md`. No reset endpoint: tear down with
  `-v` and re-seed.
- **Custom-domain TLS automation (Caddy on-demand TLS, architect review)** — the supported
  production edge for custom domains provisions and renews one ACME certificate per customer
  domain automatically, gated per issuance by the app's ACTIVE-domain registry:
  - New edge ask endpoint `GET /internal/edge/domain-ask` (Caddy `domain` param contract): 200 =
    the host is ours (configured public host or an ACTIVE custom domain), 404 = not ours,
    401 = wrong/missing shared token (`EDGE_ASK_TOKEN`, constant-time compare, fail-closed
    when unset). The token is the authentication (permitAll in the chain).
  - `deploy/proxy/Caddyfile` extended: global `on_demand_tls { ask … }` + catch-all `https://`
    block for custom domains; the public host keeps its static block. NGINX remains for
    single-host deployments only (decision documented).
  - Domain lifecycle defined and validated: unknown/PENDING hosts are refused by the edge and
    never produce URLs; the customer DNS step (CNAME/A to the edge) is the only manual part;
    revoked domains are refused by the edge for new issuance AND by the app for every link
    (data-plane defense in depth — measured end-to-end). Cached certificates keep terminating
    TLS after a deny (Caddy semantics) — documented in `docs/custom-domain-edge.md`.
- **Canonical public `shortUrl` (frontend-integration fix)** — every API response that carries a
  `shortUrl` (shorten, list, detail, PATCH, admin) now resolves through a single
  `ShortLinkBaseUrlResolver`:
  - A custom-domain binding always wins → `https://<domain>/<id>` (short links are HTTPS-only).
  - Otherwise the new `app.shortener.public-base-url` (`APP_PUBLIC_BASE_URL`) origin — **required
    with `https://` in the `prod` profile** (`ProdConfigValidator` fails fast). Before this fix,
    list/detail/PATCH and admin hardcoded `http://localhost` and shorten leaked the bind origin
    (`http://127.0.0.1:8080/...`) behind a proxy.
  - `X-Forwarded-*` headers are never trusted implicitly; the trusted-proxy recipe
    (`server.forward-headers-strategy: native` + Tomcat internal-proxies restricted to the edge)
    is documented for operators who prefer request-derived origins.
- **Custom alias cap of 64 characters** — enforced at the DTO (`@Size` → 400), the business layer
  (`AliasPolicy` in the shorten use case, traced to REQ-SHORT-002) and the OpenAPI schema
  (`maxLength: 64`); tests cover 64 accepted / 65 rejected end-to-end. The same cap must be
  mirrored by the frontend and the edge (documented).
- **`docs/backend-frontend-contract.md`** — the backend↔frontend integration contract
  (canonical URLs, alias rules, endpoints/statuses, nullable `nextCursor`, 429 semantics,
  cookie behavior incl. the dual-transport JSON tokens, trusted proxies, Swagger access), now a
  required target of the `API-CONTRACT` documentation change-impact rule.

- **Metrics-gated blue-green canary (Epic 25 / ADR 0012)** — production canary deployments
  now run a Prometheus-backed gate per stage (10→30→100) instead of fixed dwell:
  - Per-color Prometheus scrape config (`deploy/monitoring/prometheus.yml`) with
    `color=blue/green` labels, `application=url-shortener`, `environment` rendered from a
    REQUIRED `--environment` flag (never defaulted to prod), Operator BasicAuth via
    `password_file`, 15s scrape interval. The template carries `${PROM_*}` render tokens:
    Prometheus does NOT expand env vars in `basic_auth` fields, so the installer renders
    concrete values into `/etc/prometheus/prometheus.yml` (promtool-validated).
  - Hardened systemd unit (`deploy/systemd/prometheus.service`) on loopback 127.0.0.1:9090,
    retention 30d + 8GiB, no admin API / lifecycle, `prometheus` user, `ProtectSystem=strict`.
  - Pinned Prometheus 3.3.0 install script (`scripts/install-prometheus.sh`) with sha256
    verification, free-disk assert (8GiB), scrape password scaffold (root:prometheus 0640),
    config render + promtool validation of the rendered form, `/api/v1/targets` post-start
    verification, `--render-config` offline subcommand, self-test.
  - Canary gate (`scripts/canary-gate.sh`) evaluates 6 signals over the stage window:
    `up==1`, successful scrapes ≥2 (`sum_over_time(up[W])` — failed scrapes do NOT count,
    unlike `count_over_time`), source freshness ≤45s, 5xx ratio <0.001, latency ratio ≥0.99,
    volume ≥1. Sticky FAIL: a measured breach can never be downgraded to NO-EVIDENCE by a
    later non-numeric signal in the same evaluation. Bounded retry (configurable evals,
    standalone capability), fail-closed on measured breach, NO-EVIDENCE on indeterminate.
    Fixed timestamp arithmetic bug: Prometheus returns float-second timestamps
    (e.g. `1790965152.964`); gate computes age in seconds with awk float-safe math and
    allows 2s clock skew.
  - Ephemeral Prometheus e2e test (`scripts/canary-prometheus-e2e.sh`) spins up pinned
    `prom/prometheus:v3.3.0` + mock Actuator endpoints, validates healthy pass,
    broken fail-closed, auth'd scrape, anonymous NO-EVIDENCE.
  - New CI job `canary-gate-e2e` (pinned images; gate/installer/e2e self-tests + the real
    ephemeral run) and a rendered-form `promtool check config` step in the observability job.
  - Deploy contract: `METRICS_WINDOW_SECONDS` (default 90s) is the total per-stage wait
    containing the former 30s dwell (not additive); after window: smoke probe + gate with
    `--max-evals 1` (single evaluation — the window IS the bounded wait; multi-eval is a
    standalone gate capability, never used from deploy); any non-zero gate aborts
    fail-closed naming the step (asserted by `deploy.sh --self-test`).

### Changed
- **Prometheus 3.x flag syntax fix** — `--web.enable-admin-api=false` crashes;
  replaced with `--no-web.enable-admin-api` / `--no-web.enable-lifecycle` in systemd
  unit and install script self-test.
- `GET /api/v1/auth/me` documentation now reflects the actual payload
  (`{userId, email, role, name}`) and `POST /api/v1/urls` rows document the alias cap and the
  canonical `shortUrl` semantics.

## [0.17.0] - 2026-10-02

### Added

- **Documentation Change-Impact Gate (Epic 23)** — CI now enforces that changes to high-impact areas (HTTP API, runtime configuration, MongoDB persistence, release process) must either update the expected documentation or declare an explicit, reviewable no-impact rationale:
  - **Impact map**: `docs/documentation-impact-map.json` (versioned, JSON) maps source globs to required documentation targets for four areas.
  - **Checker**: `scripts/check-doc-impact.sh` (thin wrapper) + `scripts/doc_impact.py` (Python 3 stdlib engine) evaluates Git changes against the map using NUL-delimited diffs, handles renames/deletions, validates rationale syntax.
  - **Rationale contract**: `Docs-Impact: none - <specific reason>` in PR body or commit trailer; generic/empty values rejected; rationale surfaced as exception, not documentation update.
  - **CI integration**: runs on both pull_request and push events; zero `before` SHA skips cleanly; required gate (not advisory).
  - **Self-test**: `--self-test` plants violations in temp fixtures and proves missing-doc fail, valid-doc pass, valid-rationale exception, invalid-rationale fail, docs-only no-op, rename/delete handling, multi-rule evaluation, unmapped in-scope path detection, map coverage validation.

- **Production Deploy Hardening (Epic 24)** — release artifact validation gate integrated into the deploy path, canary argument safety, runbook reconciliation:
  - **verify-release-artifact.sh --validate-release**: full artifact chain validation from GitHub Release before any host mutation — exact JAR filename (`url-shortener-service-<semver>.jar`), SHA256SUMS with `sha256sum -c`, RELEASE-PROVENANCE.txt, RELEASE-EVIDENCE.json against committed schema, cross-checks repository/tag/source_commit/JAR filename/JAR SHA-256/image hash/SBOM subject; `--check` plan-only mode.
  - **deploy.sh**: canary argument validation (comma-separated integers 1–100, strictly increasing, final=100), unknown/malformed args rejected before any host mutation, `--self-test` extended with CLI-path negative cases; precondition 1 calls `verify-release-artifact.sh --validate-release`.
  - **Runbook reconciliation**: `scripts/deploy.sh <tag>` documented as sole production deployment path; local Maven builds / `target/*.jar` marked development-only; manual canary instructions in §12.2 deprecated and clearly distinguished from release deployment.

## [0.16.0] - 2026-10-01

### Added

- **Machine-generated release evidence (Epic 22)** — every release now ships a canonical,
  verifiable record of what the pipeline actually built and trusted, closing epics/reviews by
  citing the report instead of hand-transcribed hashes:
  - **Canonical record** — `schemas/release-evidence.schema.json` (versioned, `$ref`-driven) and
    `scripts/release_evidence.py` (stdlib generator/validator/renderer; `generate`, `validate`,
    `render`, `self-test`). `RELEASE-EVIDENCE.json` records repository/tag/semver/annotated-tag
    object type/source commit, originating workflow run (id, attempt, number, URL, event),
    authoritative conclusion + completion time (from the Actions jobs API — never guessed),
    job conclusions, candidate + consumer SHA-256, release asset hashes, image id +
    image-embedded JAR hash, and the CycloneDX SBOM subject. Populated **observed-facts-only**;
    UTC `Z`; no self-hash. `RELEASE-EVIDENCE.md` is rendered solely from the JSON.
  - **Same-run receipts (story 22.2)** — `scripts/write-release-receipt.sh` emits a receipt in
    every pipeline job (gates, k6-gate, runtime-smoke, restore-drill, release); each consumer
    records the exact candidate bytes (repository/tag/semver/commit/run id/attempt/filename/
    sha256) it verified immediately before use. Uploaded as `receipt-*` artifacts under the run
    (90-day retention), fetched only by exact run id.
  - **Draft-first, machine-finalized release (story 22.3)** — the `Release` workflow now creates a
    **draft**; `.github/workflows/release-finalizer.yml` (new `workflow_run` workflow) verifies the
    annotated tag peels to the originating commit, checks out the tag, runs
    `scripts/finalize-release-evidence.sh`, which re-verifies run/job/receipts/draft assets/
    provenance/sha256sums/SBOM from authoritative data, generates + validates the evidence report,
    attaches it, and publishes **only after all checks pass** (publish is the last action).
    Any `EV-*` failure leaves the release unpublished; already-finalized release = idempotent no-op.
  - **Verification gates** — `scripts/verify-release-artifact.sh` gained `--tag-resolves
    <tag> <sha>` (annotated tag required, peels to the expected commit); self-tests extended.
    Finalizer self-test harness (`finalize-release-evidence-self-test.py`, 22 acceptance/rejection
    cases) driven by `finalize-release-evidence.sh --self-test`. All generator/receipt/verify
    self-tests wired into `ci.yml` and the release gates.
  - **Docs** — `docs/release-runbook.md` §"Draft → finalizer → publish" describes the flow,
    evidence fields, failure behavior, report retrieval, and the no-manual-duplication rule;
    Epic 22 DoD gained a requirement → implementation/gate → test → generated-evidence
    traceability matrix (§7). Tag-update/deletion protection remains an owner-verified
    repository-control (not claimed by this epic).

  Tests & gates: generator self-test 25/25; receipt self-test 7/7 (incl. the
  CLI contract — value-consuming flags cannot leak into the next parse pass); finalizer
  (acceptance + 19 security/reliability cases) 22/22; `verify-release-artifact.sh` self-test 17/17;
  actionlint clean on `release.yml` + `release-finalizer.yml`.

## [0.15.0] - 2026-10-01

### Added

- **Release artifact identity & promotion (Epic 21, ADR 0008 — fully enforced)** — the release
  pipeline now proves, at every hop, that the bytes tested are the bytes published and deployed.
  `scripts/verify-release-artifact.sh` (with `--self-test`, wired into `ci.yml` and the release
  gates): `--peel <tag>` fails unless `refs/tags/<tag>^{commit}` equals the job's checkout HEAD
  (source identity — every release job runs it); `--strict-single` rejects absent/ambiguous release
  candidates; `--jar/--manifest` verifies a candidate against its provenance manifest.
  The `gates` `./mvnw verify -Drevision=<semver>` run is now the **only** build; k6-gate,
  runtime-smoke, restore-drill and release download the same-run `release-candidate` artifact and
  re-verify `repository`/`tag`/`semver`/`commit`/`run_id`/`run_attempt`/`jar`/`sha256`
  (`RELEASE-PROVENANCE.txt` + `SHA256SUMS`, relative-path format so `sha256sum -c` and
  `deploy.sh`'s grep both work). The release image is packaged from the downloaded candidate via
  single-stage `Dockerfile.release` (no Maven); the embedded JAR is extracted and hash-compared to
  the candidate before the non-root gate + Trivy HIGH/CRITICAL + CycloneDX SBOM; the image
  digest/id and a provenance table are recorded in the GitHub Release body, whose assets are now
  jar + `SHA256SUMS` + `RELEASE-PROVENANCE.txt` + SBOM. `latest` is dropped as release identity.
  Tests: gate script self-test (14 assertions). Docs reconciled: `docs/release-engineering.md`,
  `docs/release-runbook.md` (§"Release artifacts & promotion"), ADR 0008.

- **Product administration surface for blocked accounts + user listing (ADR 0011 D3/D4)** —
  `GET /api/v1/admin/users` (ADMIN only): cursor-paginated user list (stable `createdAt DESC,
  id DESC`, limit capped at 100), optional email-prefix filter `?q=`, items expose
  `{userId, email, name, role, blocked, createdAt}` with `role` = live env-list truth.
  `POST /api/v1/admin/users/{userId}/block` and `.../unblock`: **idempotent 204**, missing user →
  404, self-block → 400. A blocked account loses `login` and `refresh` (403 `"Account blocked."`)
  after credential validation — the 401/403 order guarantees no information leaks in either
  direction. `User` record gains `blocked` (after `name`); `UserEntity` gains the flag
  (absent → false, expand-only, no migration). `UserRepositoryPort` gains `findPage`,
  `findPageByEmailPrefix` (`Pattern.quote`, case-insensitive) and `setBlocked` (targeted
  `updateOne`). `core/` stays annotation-free behind new ports (`UserAdminItem`,
  `AdminListUsersUseCase`, `AdminBlockUserUseCase`, `AdminUnblockUserUseCase`); new non-gated
  packages per D3 — no new living-spec requirements, no new meters (metrics-frozen gate green).
  Tests: `AdminUsersIT` (10 outside the gate), `UserServiceTest` +2 blocked 403 cases,
  `UserEntityTest` extended (blocked both directions), all `new User(`/`new UserEntity(` sites
  updated. Blocked on red/purple vanity alias: write-path check lands with force-archive (story
  10.4).

- **Admin read-only link inspection (ADR 0011, story 10.3)** — `GET /api/v1/admin/users/{userId}/
  urls` lists any user's links with the owner-list contract (stable `createdAt DESC, id DESC` cursor
  pagination, limit capped at 100), **including archived** links (`deletedAt` visible in
  `ShortUrlResponse`); unknown user → 404. `GET /api/v1/admin/urls?code=` resolves any short code
  globally (the code **is** the document id — reuses `LinkQueryPort.findById`, no new repository
  method) and returns the link plus `ownerUserId` and `ownerEmail` (`ownerEmail` **nullable** when
  the owner document no longer exists). New non-gated use cases `AdminListUserUrlsUseCase` /
  `AdminLookupUrlUseCase` and the `AdminUrlLookup` domain result; ADMIN enforced at the application
  layer (403); anonymous → 401. Tests: `AdminInspectIT` (7 outside the gate): archived item shows
  `deletedAt`, pagination without overlap, 404 unknown user, lookup with ownership, 404 unknown
  code, lookup with missing owner document → `ownerEmail` null, non-admin 403 / anonymous 401.
  No new meters (metrics-frozen gate green).

- **Admin force archive + write-path block check (ADR 0011, story 10.4)** —
  `DELETE /api/v1/admin/urls/{id}` force-archives any link (owner archive's `deletedAt`
  semantics + cache eviction), **idempotent 204** on an already-archived link, 404 when the link
  does not exist. After: the public redirect answers 404 while the owner keeps seeing the item with
  `deletedAt` set. A **blocked account cannot write**: `POST /api/v1/urls` with a session (Bearer or
  cookie) raises **403 `"Account blocked."` before any validation or side effect** (nothing written,
  nothing counted against quota); anonymous shortening stays allowed — the block is per-account, not
  per-IP (documented in OpenAPI). Reads remain open for blocked accounts in v1 (tokens live until
  expiry; revocation/denylist is a registered follow-up). New non-gated
  `AdminForceArchiveLinkUseCase`; block check lives in `UrlShortenerService.shorten`. Tests:
  `AdminArchiveIT` (4), `UrlShortenerServiceTest` +2 (blocked reject without side effects, anonymous
  bypass). No new meters (metrics-frozen gate green).

### Fixed

- **Wrong-credential login answered 500 instead of 401** — `AuthenticationException`(s) thrown by
  `AuthenticationAdapter.authenticate` fell into the `GlobalExceptionHandler` catch-all. Now mapped
  to `401 Invalid credentials` (identity of the response is stable, no message leak). This closes
  the ADR 0011 D3 ordering contract end-to-end: wrong credential → 401, blocked account with valid
  credential → 403 `"Account blocked."`. Tests: `AuthControllerTest` +2 (401 on bad credentials,
  403 on blocked account).

- **Product ADMIN role from env list (REQ-AUTH-011, REQ-AUTH-012, ADR 0011)** — `POST
  /api/v1/auth/register|login|refresh` and `GET /api/v1/auth/me` now expose a `role` field:
  `ADMIN` when the email belongs to the configured admin list (`app.admin-emails` /
  `APP_ADMIN_EMAILS`, comma-separated, empty = no admin), `USER` otherwise. The role claim lives
  **only in the access token** (JWT `role` claim); the refresh token carries no claim (minimal
  surface). A legacy token issued without the claim is authenticated with authority `ROLE_USER`
  (documented + tested). `MeResponse` gains `role`; `AuthResponse` gains `role`. The new outbound
  port `AdminEmailPort` keeps `core/` annotation-free (Rule 1). D1–D4 decisions and revisit
  triggers: ADR 0011. Tests: `UserServiceTest` +2 (role USER/ADMIN in AuthResult), new
  `JwtTokenAdapterTest` (2), new `JwtAuthenticationFilterTest` (3 authority cases), new
  `AdminBootstrapIT` (3: admin→ADMIN, user→USER, legacy token→USER). Living spec: Auth now
  12/12 (100%), gate 43/44 traced (97%).

- **Auth rate limiting (REQ-AUTH-010, REQ-RATE-006)** — `POST /api/v1/auth/login` and
  `POST /api/v1/auth/refresh` are now rate-limited **per IP** through a new `AUTH` scope in the
  shared Redis token bucket (default `rate-limiter.auth-limit=10` / `auth-window=PT1M`; env
  `RATE_LIMITER_AUTH_LIMIT`/`RATE_LIMITER_AUTH_WINDOW`). Same fail-open policy, headers
  (`Retry-After`, `RateLimit-*`) and single-429-egress meter (``rate.limit.exceeded.total``) as
  the shorten/redirect paths; the check runs before the use case, so brute-force on login and
  token-harvesting on refresh never reach credential validation. The AUTH bucket is structurally
  independent (exhausting it never blocks SHORTEN/REDIRECT or vice-versa). Register, logout and
  /me are intentionally not limited (email-uniqueness/quota and idempotency already bound abuse).
  Tests: `AuthControllerTest` +2 (429 on login/refresh, use case never invoked), new `AuthRateLimitIT`
  (4, real Redis: login-after-capacity → 429, refresh 429, register unlimited, scope isolation).
  Living spec now 41/42 requirements traced (98%); Auth 10/10 and RateLimiting 6/6 (100%).
  Follow-up from ADR 0010 commit — rate limiting on auth endpoints is now closed.

- **Cookie-based auth for the same-origin SPA (additive; ADR 0010)** — login, register and refresh
  now also set an **HttpOnly cookie pair** (`access_token` `Path=/`, `refresh_token`
  `Path=/api/v1/auth/refresh`; both `Secure; SameSite=Lax`; Max-Age mirrors the JWT TTLs: 86400 s /
  604800 s) alongside the unchanged JSON bodies (`token`, `refreshToken`, `userId`, `email`,
  `name`) — the dual-write is **permanent, not transitional**. The JWT filter authenticates from
  the `access_token` cookie as a fallback (Bearer header still wins when both are present).
  **New `GET /api/v1/auth/me`** returns `{userId, email, name}` for any authenticated principal
  (bearer or cookie) and `401` when anonymous; **new `POST /api/v1/auth/logout`** is `204`,
  clears both cookies (Max-Age=0, exact paths) and is idempotent for anonymous callers. All four
  auth responses carry `Cache-Control: no-store`. CSRF control is `SameSite=Lax` with the existing
  `csrf.disable()` kept (ADR 0010 records the revisit trigger: cross-origin-with-credentials →
  double-submit token). Auth living spec extended to **9 EARS requirements** (REQ-AUTH-005..009:
  cookie-only authenticates, Bearer wins, /me identity + 401 anonymous, logout clears both + 204
  idempotent, refresh-via-cookie rotates access + keeps refresh value + 401-without-both) — Auth
  target traced at **100% (9/9)**. Tests: `AuthControllerTest` (9, WebMvc slice incl. cookie
  attribute/max-age/clear assertions) and new `AuthCookieIT` (15, Testcontainers end-to-end incl.
  red-cookieless redirect regression, operator-BasicAuth coexistence, dual-write body checks).
  Follow-up flagged in the commit: rate limiting on the auth endpoints (refresh especially) remains
  out of scope.
  spec-complete component (`@spec-complete true` in the redis `package-info.java`, sharing the
  file with RateLimiting via the multi-component block format): 5 EARS requirements
  (REQ-CACHE-001..005) covering shape-versioned keys, bloom-negative penetration guard,
  L1/L2 read-through, eviction and TTL semantics, all traced to tests (gate: 10/10 across both
  redis components, 100%). The living-spec gate and JSON extractor now parse multiple components
  per `package-info.java` (a `# Component:` line opens a block), and `release.yml` runs the
  living-spec gate at tag time (parity with CI).

- **Auth living spec complete (epic 9 story 9.2)** — the Auth Business Component is the third
  spec-complete component (spec in `infra/security/package-info.java`): 4 EARS requirements
  (REQ-AUTH-001..004) covering registration (happy + duplicate email), login, token refresh
  (happy + invalid) and registration input validation — all traced to the 9 existing tests
  (`AuthControllerTest`, `UserServiceTest`); no new tests needed. Gate: 14/14 across the three
  gated components, 100%.

- **Analytics living spec complete (epic 9 story 9.3)** — the Analytics Business Component is the
  fourth spec-complete component (spec in `infra/adapter/output/analytics/package-info.java`):
  6 EARS requirements (REQ-ANALYTICS-001..006) covering fire-and-forget tracking with fail-open
  queue, worker-side enrichment + bulk persist + atomic `$inc`, at-least-once PEL redelivery with
  poison-batch finalization, idempotent daily rollups with HyperLogLog uniques, bounded-batch
  retention purge, and **payload-shape compatibility across a release cycle** — the blue/green
  cutover window requirement, promoted from checklist rule to EARS. 26 existing tests annotated;
  one new test class added where none observed the behavior (`ClickEventsRetentionPurgeTest`,
  4 cases). Gate: 20/20 across four components, 100%.

- **Persistence living spec complete (epic 9 story 9.4)** — the Persistence Business Component is
  the fifth spec-complete component (spec in `infra/adapter/output/persistence/package-info.java`):
  8 EARS requirements (REQ-PERSIST-001..008) covering ordered/idempotent recorded migrations,
  fail-fast on checksum drift/duplicate version/throwing migration, **expand-only migrations**
  (the release rule promoted to EARS — forward-looking discipline enforced at review, the first
  component to exercise the 90% threshold as designed: 27/28 = 96% PASS with REQ-PERSIST-003
  above-threshold-missing), atomic `$inc` click counters, storage-level email uniqueness,
  owner-scoped cursor pagination, archive soft-delete and identity-stable updates. 27 existing
  tests annotated; `UserEntityTest` (structural POJO test) registered in the living-spec debt
  registry. Gate: 27/28 across five components, 96% PASS.

- **UrlShortener living spec complete (epic 9 story 9.5) — the ratchet is closed** — the
  UrlShortener Business Component is the sixth and last spec-complete component (spec in
  `core/service/package-info.java`): 7 EARS requirements (REQ-SHORT-001..007) covering random
  Base62 generation with bounded collision retry, vanity-alias validation (format/reserved
  words/quota/plan) with atomic persistence, destination validation with domain ownership,
  cache-aside redirect resolution with eager expiry and host-bound domain serving, owner-scoped
  link management, custom-domain claim lifecycle and Host-header normalization. 69 existing
  tests annotated (including cross-component traces of `GetClickAnalyticsUseCaseTest` to
  REQ-ANALYTICS-004). **All six Business Components are now spec-complete: 35 requirements
  declared, 34 traced (97%), gate PASS** — debt 32(b) resolved; the living-spec debt registry
  carries one structural-POJO entry (`UserEntityTest`, expires next epic).

- **Living specifications (spec-driven development, Phase 0+1)** — EARS requirements now live in
  `package-info.java` living specs per Business Component (pilot: RateLimiting, 5 requirements:
  429+headers on limit excess, SHORTEN/REDIRECT scope isolation, trusted-proxy CIDR for
  `X-Forwarded-For`, fail-open on Redis failure, bypass when disabled). `@TracesRequirement`
  (`core/annotation`) is the single source of truth linking tests to requirements; the new
  `scripts/check-living-spec.sh` hard gate (+ `--self-test`) enforces ≥ 90% traceability for
  `@spec-complete` components, rejects dangling traces and unregistered untraced test classes
  (debt registry in `AGENTS.md`), and runs in CI. Supporting tooling:
  `scripts/extract-requirements.sh` (JSON export) and `scripts/generate-package-info.sh`
  (scaffolding). Spotless excludes `package-info.java` (google-java-format would reflow the EARS
  structure the gate parses).

- **Alert rules for the frozen meters** — `RedirectLatencyP99AboveSLO` (warning, `redirect_latency_seconds{quantile="0.99"} > 0.2` with a 5m traffic guard, so idle windows never alert) and `RateLimitExcessiveTrafficRejected` (warning, share of all traffic rejected by the rate limiter > 5% — the enumeration/abuse signal), both in `deploy/monitoring/alerts.yml` with on-call runbook annotations, plus four `promtool` rule tests in `deploy/monitoring/rules_tests.yml` (fire/no-fire pairs). `docs/slos.md` now names the real rules instead of "threshold alerts from p99 panel".

### Fixed

- **Cache keys are shape-versioned (debt from the deployment-hygiene audit)** — `RedisUrlCache`
  read/wrote `url:<id>` with no shape version: a changed `encode(value)` shape would break new
  readers over stale entries until their TTLs expired. Keys are now `url:v1:<id>` (get/put/evict
  + `KEY_PREFIX` constant); a shape change bumps the version and new readers simply miss on
  stale entries and rebuild from the source. Declared as living-spec requirement REQ-CACHE-001
  (Cache component, `@spec-complete false` until story 9.1b); two regression tests prove the
  old unversioned key is never read and rebuilds land under the versioned key. Retires the
  `RedisUrlCacheTest` entry from the living-spec debt registry.

- **`rate.limit.exceeded.total` meter never incremented (debt 32a)** — the counter was registered
  and frozen but had no production caller, so the `RateLimitExcessiveTrafficRejected` alert could
  never fire. The `UrlController.tooManyRequests` helper (the single 429 egress) now records it —
  every rejected request counts exactly once; behavior (status, headers, anti-enumeration ordering)
  unchanged. Verified live via `/actuator/prometheus` with `RATE_LIMITER_LIMIT=1`: two requests →
  200 then 429 → `rate_limit_exceeded_total` > 0.

- **Redis connection leak in `UrlShortenerHealthIndicator`** — `checkRedis()` borrowed a
  connection via `getConnectionFactory().getConnection()` and never closed it: one leaked
  `RedisConnection` per `/actuator/health` probe, exhausting the pool under continuous
  probing. Now acquired in try-with-resources; behavior unchanged. Also adds the missing
  test coverage (`UrlShortenerHealthIndicatorTest`, 5 cases incl. the no-leak regression,
  and `HealthIndicatorDetailsIT` proving the indicator is wired into the actuator).

## [0.14.0] - 2026-09-13

### Added

- **Epic 8 (Deployable / Release Engineering)** — the product is now a first-class **released
  artifact**. Release identity is carried end-to-end (`<revision>` + flatten-maven-plugin at build,
  `org.opencontainers.image.version` label at runtime); `scripts/check-changelog.sh` gates a tag
  against a clean `[Unreleased]` block, and the annotated tag `v0.14.0` was pushed through a real
  **`release.yml`** pipeline: Gates (boundary/doc-sync/security/metrics-frozen gates, promtool/amtool,
  `./mvnw verify`) → k6 Gate (mixed load on a live instance) → Runtime Smoke (8-leg smoke +
  graceful-shutdown) → Restore Drill (RTO ≤ `RTO_BUDGET_S`) → Release (Docker image non-root gate,
  **Trivy HIGH/CRITICAL gate**, CycloneDX SBOM, GitHub Release with jar + `SHA256SUMS` + SBOM).
- **Blue-green bare-metal deploy (ADR 0007)** — `scripts/deploy.sh` stages the idle color, renders
  canary weights 10→30→100 with 30s dwell, aborts fail-closed to the old color naming the offending
  step; `scripts/rollback.sh` reverts from `deploy/runtime/last-deploy.txt`; systemd units
  `url-shortener-blue.service` / `url-shortener-green.service`. Both ship `--self-test` modes.
- **Artifact promotion contract (ADR 0008)** — the jar is downloaded **from the GitHub Release** and
  its SHA-256 is verified against `SHA256SUMS` before staging; no SSH deploy from CI (human gate on
  bare metal).
- **8-leg runtime smoke** — `scripts/smoke.sh` exercises liveness/readiness/health, shorten+redirect,
  auth, vanity alias, quota, and the redirect path against a running instance; used by deploy, rollback
  and CI `runtime-smoke`.
- **Scheduled, verified backups** — `scripts/backup-mongodb.sh` produces a manifest with per-collection
  counts, `scripts/restore-mongodb.sh --verify` compares counts after restore (negative test included),
  systemd `url-shortener-backup.{service,timer}` runs it daily, and `scripts/ci-restore-drill.sh`
  proves wall-clock RTO in CI.
- **Security hardening of the release base image** — the runtime stage now runs `apk upgrade --no-cache`
  so base-OS CVEs (openssl/libexpat) reported by the release Trivy gate are closed; the release image
  is verified to run as a **non-root** user (`uid != 0`).

### Changed

- **Versioning** — `pom.xml` now uses `<revision>` + `flatten-maven-plugin` (`.flattened-pom.xml`
  gitignored); the jar name carries the semantic version (e.g. `url-shortener-service-0.14.0.jar`).
- **Docker image** — multi-arch build support (`linux/amd64`, `linux/arm64`) and OCI labels
  (`org.opencontainers.image.*`); `VERSION` is injectable via `--build-arg`.

## [0.13.0] - 2026-09-11

### Added

- **Branded domains (Phase C)** — authenticated users can claim a custom domain, prove ownership via a
  DNS TXT record, and have it activated; shortening under a claimed domain is owner-only; the redirect
  path enforces a **strict Host mirror** (a domain-bound link resolves only under its own host).
  Migration `V8`; `DomainOwnershipHealthCheck` monitors TXT validity.
- **Rich click analytics (Phase C)** — click events capture `referrer`, `device` (mobile/desktop/tablet/bot)
  and `country` (GeoIP2, opt-in); a `click_daily` rollup (migration `V9`) pre-aggregates per
  `(shortCode, UTC day)`; `GET /api/v1/urls/{id}/clicks` returns a time series + breakdown (owner-guarded);
  **unique visitors** via Redis HyperLogLog. All enrichment is worker-side; the redirect path is untouched.
- **Epic 1 (Maintainable)** — Spotless (google-java-format) check gate at `validate`; ArchUnit boundary
  tests (`BoundaryRulesTest` + self-test); `check-doc-sync.sh` gate (debt matrix + lessons ↔
  coding-standards) in CI; core coverage floor raised to 70% line + branch.
- **Epic 2 (Secure by Design)** — CWE-117 sanitizer at every client-controlled log sink; SSRF gate blocks
  private/internal IP literals incl. IPv6 + IPv4-mapped-IPv6 + metadata IPs with a
  `security.ssrf.blocked.total` metric; HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`,
  `Referrer-Policy`); **OWASP Dependency-Check gate** (fail CVSS ≥ 7) + `check-security.sh` (+ self-test) in
  CI, NVD primed from the ODC nightly mirror (`nvdDatafeedUrl`) so cold syncs take ~2 min.
- **Epic 3 (Observability)** — correlation-id header + `request_id` MDC on every request; the 7 duplicate
  metrics folded into `MetricsPort` with a **metrics-freeze gate** (`check-metrics-frozen.sh`, 24 business
  series) in CI; anonymous `/actuator` index blocked (tiered access, `ProductionLockdownIT`); alert rules
  validated with `promtool` in CI; Prometheus registry restored after the Boot 4 upgrade.
- **Operator role over BasicAuth for actuator tiers (AGENTS debt 26)** — a dedicated operator identity
  (`app.security.operator.*`, env `OPERATOR_USERNAME`/`OPERATOR_PASSWORD`, constant-time compare) unlocks
  health-with-components, metrics, prometheus and circuit-breaker endpoints; env/beans/index stay ADMIN-only;
  fail-fast in prod when the operator is unset or its password is weak. `OperatorAccessIT` (9 tests).
- **Epic 5 (Performance)** — like-for-like k6 baseline resolved (same k6 v2.2.0 container + Redis 8.10.1:
  redirect p99 8.75 ms, shorten p95 11.97 ms — noise, not a regression); JFR profile under 2× load healthy
  (0.21% GC wall, 37× headroom, no mitigation warranted); L1 Caffeine + Bloom filter config externalized via
  `app.cache.*` properties; stress scenario at 2× nominal (ramping 400/40 rps): 165,498 requests, **0 failures**,
  p95 < 5 ms.
- **Epic 6 (Scalable)** — ADRs 0001–0004 (horizontal stateless scale, Redis-global rate limit, per-instance
  L1 with ≤5 s staleness, circuit breakers); `explain()` audit on real data: IDHACK/IXSCAN everywhere, **zero
  COLLSCAN**; multi-instance artifacts (weighted nginx upstream, systemd `url-shortener@.service` template,
  runbook §12); horizontal validation with 2 instances behind an LB: 165,499 requests, **0 5xx**, p95 7.28 ms,
  **global rate-limit proven** (300-request burst → exactly 120×302 + 180×429).
- **Epic 7 (Reliable)** — failure-mode contract: `docs/reliability.md` matrix 7.1 + **ADR 0005** (fail-open
  Redis/analytics) + **ADR 0006** (at-least-once, exactly-once rejected); inventory of CB/timeout/retry + ITs
  for Mongo/Redis down; shutdown script + liveness ≠ readiness; **real PEL redelivery** in `ClickBatchWorker`
  (crash-recovery drains the PEL before `lastConsumed()`; `ClickPipelineRedeliveryIT` proves reassign+reclaim
  and poison tolerance); **DR drill** with numbers (containerized dump/restore, 7,640 short_urls, RPO proven;
  Redis-down mid-run = 5,730/5,730 checks, p95 744 ms fail-open; Mongo-down cold-cache = CB fast-fail with
  auto-recovery); dependency-outage playbooks in `docs/release-runbook.md` §5b.
- **DD/QA hardening** — `HEAD /{id}` now mirrors `GET` (was 401) with `ReadPathIT` coverage; promtool analysis
  fixed invalid annotation names (`runbook-§X` → `runbook_<phase>`) in `alerts.yml`; `scripts/check-security.sh`
  is self-executable.

### Changed

- **Platform upgrade: Java 21 + Spring Boot 3.5.7 + Undertow → Java 25 + Spring Boot 4.1.1 + Tomcat.**
  Boot 4 removed Undertow support (the app now runs on **Tomcat 11** with virtual threads, Jakarta EE 11) and
  renamed `spring.data.mongodb.*` → `spring.mongodb.*`. Stack updates: Jackson 3 (`tools.jackson`),
  `spring-boot-starter-aspectj`, `spring-boot-starter-webmvc-test`, Spring Security 7 (DAO authentication
  provider constructor), Redis:4, Testcontainers **2.0.5** (explicit `withReplicaSet()`), Redisson 4.7.0,
  jjwt 0.12.7, springdoc 3.1.1, spotbugs 4.10.4.1, lombok 1.18.46, logstash-encoder 9.0, REST Assured 6.0.1.
- **Maven wrapper 3.9.16** — the repo bundles `./mvnw` (was: local `mvn` only); updated README commands, CI
  (Java 25, temurin), Dockerfile (temurin-25), systemd unit and scripts.
- **Metrics folded into the port** — `MetricsService` removed; its 7 meters now live in
  `MicrometerMetricsAdapter` behind `MetricsPort` (`recordRedirect`, `recordShortenLatency`,
  `recordRedirectLatency`); Prometheus series byte-for-byte identical; a freeze gate pins the 24 business series.
- **Cache config externalized** — L1 Caffeine size/TTL and Bloom filter bounds are now
  `app.cache.*` properties (historical defaults preserved).
- **Core coverage floor** raised from 60% to **70%** line + branch (Epic 1).

### Fixed

- **IT suite: mongod dying mid-suite (exit 14, "Prematurely reached end of stream")** — root cause:
  `@DirtiesContext(AFTER_EACH_TEST_METHOD)` re-created the whole ApplicationContext per test method (114
  contexts for 114 tests), each opening its own Mongo connection pool; the shared mongod hit the EMFILE
  ("Too many open files") limit during a schema-migration index build. Fix (singleton-container pattern,
  `docs/lessons.md` #7): drop `@DirtiesContext` (isolation via `@BeforeEach/@AfterEach` cleanup + L1 Caffeine
  `invalidateAll`), cap the test mongod `wiredTigerCacheSizeGB=0.25`, raise the container `nofile` to 65536.
  Suite now deterministic: **271 unit + 165 IT**, 0 errors.
- **TTL validation moved to the application layer** — the controller no longer resolves `ttlSeconds`;
  `ShortenUrlUseCase` gains a `Long ttlSeconds` overload and `UrlShortenerService` resolves it via
  `ExpiryResolver` with the cap as a primitive (fixes a latent `core → infra` boundary violation and converts
  a missing-cap NPE into `InvalidExpiryException`).
- **`/actuator` index reachable anonymously** via the `GET /{id}` catch-all — actuator matcher moved ahead of
  the redirect path; `ProductionLockdownIT` (7 tests) locks the tiers down.
- **`POST /api/v1/urls` matching the `/api/v1/urls/**` matcher** — public endpoints re-ordered ahead of the
  authenticated ones in `SecurityConfig` (regression from the tier rework; anonymous shorten → 401 is gone).
- **Prometheus registry absent after the Boot 4 upgrade** — `micrometer-registry-prometheus` restored
  (managed by the BOM); `/actuator/prometheus` works again and is asserted by `MetricsIT` playback.

## [0.12.0] - 2026-08-28

### Added

- **Links as Resource (Phase B)** — authenticated, owner-scoped link management under `/api/v1/urls`:
  cursor-paginated **list** of the caller's links (archived included via `deletedAt`; Base64url
  cursor `<epochMillis>:<id>`, `createdAt DESC` + `_id` DESC, `limit` capped at 100, malformed → 400),
  **get** a link's details (owner only, 403 otherwise), **PATCH** partial update applying **only
  supplied fields** (`@JsonAnySetter` presence capture on `UpdateLinkRequest`; `expiresAt`/`utm`
  present-and-`null` clears via `*Supplied` flags on `UpdateLinkCommand`; archived links immutable),
  and **DELETE = soft delete** (`deletedAt`, idempotent). Mutations evict Redis/L1 cache entries
  (`UrlCachePort.evict`); the `GET /{id}` redirect returns `404` for archived codes. Unauthenticated →
  `401` (explicit authentication entry point), non-owner → 403 at the application layer. Ports split
  by ISP: `LinkQueryPort` + `LinkMutationPort` (shortening/redirect stay on `UrlRepositoryPort`).
  Tests: `LinkResourceIT` (25), `LinkUseCasesTest` (12), extended `MongoUrlRepositoryIT` (13).

### Changed

- **Security** — unauthenticated requests to protected endpoints now return `401` (explicit
  `authenticationEntryPoint`) instead of the framework default `403`.

## [0.11.0] - 2026-08-27

### Added

- **Read Path Confidence (Phase A)** — the redirect read path now distinguishes cache hit, cache miss
  and Bloom-negative via the `CacheLookup` domain type returned by `UrlCachePort.lookup()` (Policy B:
  a bloom-negative is a lightweight cache-miss resolved by `findById`). `ReadPathIT` (5 tests) proves
  the behaviour; corrected the "Bloom avoids the DB" claim in docs.

## [0.10.0] - 2026-08-27

### Changed

- **Final polish & data integrity** — closed `AGENTS.md` debt item 10 (schema migrations fully
  versioned/checksummed, `users.email` unique index live); the `410 Gone` OpenAPI for the redirect is
  accurate; TTL/link-expiry logic lives in the application layer; stale "target/not yet applied"
  phrasing cleaned from docs.

## [0.9.0] - 2026-08-27

### Added

- **Operational excellence** — OpenTelemetry tracing (fail-open, tracked by `TracingFailOpenIT`),
  structured JSON logging (`json` profile), SLOs + burn-rate alerts, k6 load baseline with real
  numbers, TLS termination via reverse proxy (NGINX/Caddy), systemd deployment unit + graceful
  shutdown, MongoDB backup/restore scripts, `click_events` retention purge.

## [0.8.0] - 2026-08-27

### Added

- **Link expiry (TTL)** — optional `ttlSeconds` on `POST /api/v1/urls` (`@Positive`, server-capped by
  `app.shortener.max-ttl-seconds`, default 1 year; `null` = never expires) mapped to an `expiresAt`
  `Instant` on the short URL. Redirect path checks expiry eagerly: **`410 Gone`** for expired, `404`
  for unknown, `302` for valid. A MongoDB TTL index on `expiresAt` (migration `V5`) purges expired rows.
- **Expiry-aware cache** — `CachedUrlValue(originalUrl, expiresAt)`; Redis TTL capped at the remaining
  time for expiring links (evicted at/before expiry, never served past it); service re-checks expiry on
  cache hits as defense-in-depth.
- **Versioned in-code schema migrations** — `MongoSchemaMigrator` + `SchemaMigration` (checksummed,
  idempotent, fail-fast, history in `schema_migrations`); migrations `V1`–`V5` (baseline, drop
  `originalUrl` unique, `userId`, `click_events` indexes, `expiresAt` TTL). `IndexMigration` retired.
- **Expiry/migration metrics** — `urls.expired.total`, `schema.migrations.applied.total`,
  `schema.migrations.failed.total`.

### Changed

- **Schema management** — Flyway-for-MongoDB was attempted and rejected (JDBC driver not on Maven
  Central; native connectors are CLI-only); the spec's default in-code runner was adopted after human
  approval. No `pom.xml` changes.

## [0.7.0] - 2026-08-27

### Added

- **Timer metrics** — `id.generation.duration` and `url.retrieval.duration` with p50/p95/p99 publishing, recorded behind `MetricsPort` (`recordIdGeneration`, `recordUrlRetrieval`) for the shorten ID-generation and the redirect cache+DB lookup paths.
- **OpenTelemetry tracing** — `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp` + `opentelemetry-sdk-extension-autoconfigure`; OTLP/HTTP exporter (`management.otlp.tracing.endpoint`, default `localhost:4318`); 10% head sampling. HTTP spans auto-instrumented by Spring Boot; **no tracing code in `core/`** (boundary preserved).
- **Log correlation** — `traceId`/`spanId` in console and file log patterns via logback MDC.
- **Tracing fail-open** — proven by `TracingFailOpenIT` (collector unreachable → requests still succeed).
- **SLOs** — `docs/slos.md` (availability 99.9%, latency p99 < 200 ms, error rate < 0.1%, 30d window), Prometheus recording rules (`deploy/monitoring/recording-rules.yml`) and burn-rate alerts (`deploy/monitoring/alerts.yml`: fast 14.4x → critical, slow 6x → warning).
- **OTel collector config** — `deploy/otel/otel-collector-config.yml` with tail sampling that always keeps ERROR traces.
- **Grafana dashboards** — `dashboards/url-shortener-overview.json`, `dashboards/url-shortener-tracing.json`, `dashboards/url-shortener-slo.json`.
- **k6 load tests** — `load-tests/shorten.js`, `load-tests/redirect.js`, `load-tests/mixed.js` with SLO thresholds (p95 < 200 ms, error rate < 0.1%); manual-dispatch workflow `.github/workflows/load-test.yml`; baseline template `docs/load-test-baseline.md`.

### Fixed

- **AGENTS.md debt item 12 resolved** — observability gaps closed: timers recorded, tracing, SLOs and k6 load harness added.
- **Compilation blocker** — `UrlShortenerService.shorten` had been left with an unbalanced closing brace by a previous refactor; restored the committed structure while wiring the new timers.

### Added

- **Actuator tiered access** — liveness/readiness/info endpoints public; health detail requires ADMIN; metrics/prometheus require ADMIN or METRICS_VIEWER; other actuator endpoints require ADMIN.
- **Conditional Swagger** — Swagger UI/OpenAPI enabled only when `app.security.swagger.enabled=true` (default false); disabled by default in production.
- **Health detail configurable** — `management.endpoint.health.show-details` defaults to `when-authorized`; `always` available for development.
- **SecurityProperties** — typed configuration for actuator/swagger security (`app.security.*`).
- **OpenApiConfig** — conditionally loaded via `@ConditionalOnProperty(name="app.security.swagger.enabled")`.

### Changed

- **Actuator endpoints** — moved from single `permitAll()` to tiered access: liveness/readiness/info public; health detail ADMIN only; metrics/prometheus ADMIN or METRICS_VIEWER; other actuator endpoints ADMIN only.
- **Swagger** — now conditionally loaded via `@ConditionalOnProperty(name="app.security.swagger.enabled")`; disabled by default.
- **SecurityProperties** — new typed configuration record (`app.security.actuator.*`, `app.security.swagger.*`, `app.security.trusted-proxy-cidrs`).

### Fixed

- **AGENTS.md debt item 9 resolved** — Actuator & Swagger no longer publicly exposed; tiered access implemented.
- **Swagger exposure** — now disabled by default; enabled via `app.security.swagger.enabled=true`.

## [0.5.0] - 2026-08-26

### Added

- **SSRF protection** — `UrlValidator` with HTTPS enforcement (configurable), host syntax
  validation, DNS resolution with caching, private/internal/metadata IP blocking (RFC1918,
  loopback, link-local, cloud metadata IPs), userinfo rejection, and extensibility hook via
  `DestinationValidatorPort` for reputation checks.
- **InvalidDestinationException** — domain exception for SSRF/format violations (HTTP 400).
- **`UrlValidator` port** — `UrlValidator.ValidationResult` verdict with allowed/blocked,
  remaining tokens, reset seconds.

### Changed

- **URL validation** — moved from `Url` record to `DefaultUrlValidator` (infra adapter) with
  configurable policies (`app.url.allow-http`, `app.url.block-private-ips`, `dns-timeout-ms`,
  `dns-cache-ttl-seconds`, trusted-proxy CIDRs).

### Tests

- Added `DefaultUrlValidatorTest` (11 unit tests) covering HTTPS enforcement, scheme validation,
  userinfo rejection, host format validation, private IP blocking.
- Added `SsrfProtectionIT` (7 integration tests) proving: HTTP rejection, userinfo rejection,
  invalid scheme/host/scheme rejection, valid HTTPS acceptance.

### Fixed

- **AGENTS.md debt item 8 resolved** — SSRF protection implemented.

## [0.4.0] - 2026-08-26

### Added

- **Redirect rate limiting** — `GET /{id}` now has per-IP token-bucket over Redis (Rule 5):
  independent REDIRECT scope with configurable capacity/window, Redis TIME-driven atomic Lua script,
  trusted-proxy CIDR IP resolution, fail-open policy. 429 responses include `Retry-After`,
  `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` headers. Scope isolation: exhausting
  redirect budget never affects shorten.
- **Trusted-proxy CIDR IP resolution** — `X-Forwarded-For` (left-most) is trusted only when the
  direct peer matches configured CIDRs (default `127.0.0.0/8`, `::1/128`); untrusted peers fall back
  to `getRemoteAddr()`.

### Changed

- **Rate limiter core** — upgraded from fixed-window counter to Redis TIME-driven token bucket
  (Lua script) with continuous refill and TTL-based key reclamation. Now scoped (SHORTEN/REDIRECT)
  with independent budgets.

### Tests

- Added `RedirectRateLimitIT`: capacity enforcement with `Retry-After` + `RateLimit-*` headers,
  anti-enumeration (unknown-code probes throttled), scope isolation (shorten untouched),
  concurrent burst admits exactly configured capacity.

## [0.3.0] - 2026-08-26

### Added

- **Real click analytics** — redirects enqueue events onto a durable, bounded **Redis Stream**
  (`RedisClickEventQueue`, `XADD MAXLEN ~`, fire-and-forget + fail-open); `ClickBatchWorker`
  consumes via a self-healing consumer group, bulk-inserts to the new **`click_events`** collection
  (UTC instants, provenance `consumedAt`) and increments `clickCount` with one atomic `$inc` per
  unique code per batch. Delivery is at-least-once without an idempotency key (locked decision).
- **Pipeline metrics** — `analytics.events.{enqueued,persisted,failed,dropped}.total` (fixed
  low-cardinality tags).
- **`click_events` indexes** — `(shortCode, timestamp)` and `(timestamp)`, idempotent via
  `IndexMigration`.

### Changed

- **Atomic counters everywhere** — quota increments (`QuotaService`) now use `$inc` on both monthly
  and total counters instead of read-modify-write (`AGENTS.md` debt item 14).

### Fixed

- **Analytics no longer drops data** — in-memory `LinkedBlockingQueue` (drop-on-full, log-only
  worker) fully replaced; queue durability survives restarts and bursts (`AGENTS.md` debt items
  5/15).

### Tests

- Unit suite grew to 134 tests; new ITs: `ClickPipelineIT` (persist+count, exact counts under
  burst, blank-code skip) and fail-open proof under Redis outage.

## [0.2.0] - 2026-08-25

### Added

- **Coverage gate** — `jacoco-maven-plugin` 0.8.15 wired at `verify`: LINE ≥ 60%, BRANCH ≥ 60%
  (both green; unit suite expanded from 87 to 125 tests to clear the floor).
- **Static analysis gate** — `spotbugs-maven-plugin` 4.9.8.5 wired at `verify` (effort Max,
  threshold High); zero findings.
- **Boundary gate self-test** — `scripts/check-boundaries.sh --self-test` plants a violation in a
  temp dir and asserts the gate catches it, guarding against silent gate breakage; CI runs both
  modes.

### Changed

- **Framework-free `core/`** — Spring/Lombok annotations removed from
  `CompositeUrlIdGenerator`, `RandomUrlIdStrategy`, `VanityUrlIdStrategy`, `QuotaService`,
  `ReservedWordsValidator`; explicit constructors instead. Beans registered in
  `infra/config/ServiceConfig`. Lombok remains in use in `infra/` only.
- **Testcontainers 1.19.3 → 1.21.3** — required for Docker Engine ≥ 29 (API `1.44+`) compatibility;
  IT/E2E suites run again on current engines.

### Fixed

- **CI boundary check** — updated grep paths from `com.example.urlshortener` to `ca.tyny.urlshortener`.
- **CI integration gate** — replaced `mvn test -Dtest='*IT'` with `mvn verify` so failsafe actually
  runs integration tests.
- **Collision vs alias distinction** — `MongoUrlRepository.save()` now throws `ShortCodeCollisionException`
  for auto-generated code collisions and `AliasAlreadyExistsException` for vanity alias conflicts.
  `UrlShortenerService.saveWithCollisionRetry()` catches only `ShortCodeCollisionException`, not
  `RuntimeException`.
- **`IndexMigration` completeness** — now ensures `userId` index exists on startup (alongside dropping
  `originalUrl_1`).
- **`CodeGenerationException` handler** — added dedicated `@ExceptionHandler` in `GlobalExceptionHandler`
  (returns 500 instead of falling through to generic handler).
- **English-only cleanup** — translated Portuguese comments/logs in `MongoUrlRepository`,
  `ShortUrlEntity`, `MongoCollections`, `UrlIdGenerationStrategy`, `RandomUrlIdStrategy`.
- **`JwtTokenProvider` default encoding** — signing key bytes now use explicit `StandardCharsets.UTF_8`
  (SpotBugs `DM_DEFAULT_ENCODING`); token output no longer depends on the JVM platform charset.

### Changed

- **UserService DIP leak resolved** — `UserService` now depends on `TokenPort`, `PasswordEncoderPort`,
  `AuthenticationPort` (all in `core/ports/outgoing`); REST DTO mapping moved to `AuthController`.
  Infrastructure adapters (`JwtTokenAdapter`, `PasswordEncoderAdapter`, `AuthenticationAdapter`) implement
  the new ports. Zero `infra` imports remain in `core/`.
- **Boundary check passes** — `core/` no longer imports `ca.tyny.urlshortener.infra.*`.

## [0.1.0] - 2026-08-25

### Added

- **Base62 code generator** — cryptographically random codes via `SecureRandom`, configurable
  length (`app.shortener.code-length`, default 7), bounded collision retry on `_id`
  `DuplicateKeyException` (`Base62CodeGenerator` + `saveWithCollisionRetry()` in
  `UrlShortenerService`).
- **SHA-256 `urlHash`** on `ShortUrlEntity` for future analytics (non-unique, computed on save).
- **IndexMigration** — idempotent, versioned index management replacing `auto-index-creation`
  (`auto-index-creation: false` in `application.yaml`).
- **CI workflow** — `.github/workflows/ci.yml` running `mvn test`, `*IT` (Docker), and
  `mvn clean package`.
- **Architecture boundary check** — `scripts/check-boundaries.sh` enforcing `core/` must not
  import `infra/`, Spring, MongoDB, Redisson, JWT or Micrometer types.

### Changed

- **Identity model locked** — short codes are random Base62 (not Hashids, not Redis counter).
  Same URL may be shortened multiple times (no dedup). Generated codes and vanity aliases occupy
  disjoint namespaces. `409 Conflict` means only "custom alias already exists".
- **Removed unique index on `originalUrl`** — duplicate URLs now create distinct codes.
- **`auto-index-creation: false`** — schema indexes managed by committed `IndexMigration`.
- **Package renamed** from `com.example` to `ca.tyny`.
- **GraalVM native `mainClass` corrected** to `ca.tyny.urlshortener.Application`.
- **Dead metrics removed** — `id.generation.duration` and `url.retrieval.duration` timers removed
  from `MetricsService`.

### Removed

- `org.hashids` dependency from `pom.xml`.
- `RangeAwareIdGenerator` class and its test.
- `SHORTENER_SALT` / `app.shortener.salt` config property.
- `RedisIdGenerationIT` test.

### Documentation

- Synced all product docs to the locked identity model (AGENTS.md debt items 3, 4, 7, 11, 13
  resolved).
- Updated `README.md`, `AGENTS.md`, `docs/data-model-decisions.md`, `docs/coding-standards.md`,
  `docs/testing-playbook.md`, `docs/lessons.md`, `docs/twelve-factor.md`.
- `tasks/foundation-identity-model/foundation-identity-model-backlog.md` status updated to completed.
