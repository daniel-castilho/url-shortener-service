# Report: From Spec-Driven Development (SDD) to Living Specifications
## Applied to the URL Shortener Service Project

**Date:** 2026-09-13
**Based on:** "From Spec-Driven Development to Living Specifications in Java Projects" — Maximillian Arruda (foojay.io, 2026-09-04)
**Project:** URL Shortener Service — Java 25, Spring Boot 4.1.1, Hexagonal Architecture

> **Status (historical):** this report records the analysis performed on 2026-09-13. The EARS +
> `@TracesRequirement` + `scripts/check-living-spec.sh` conventions it proposes are now in place
> (see `AGENTS.md` → Testing Strategy and Rule 11); the phase checklists below are preserved as the
> original plan, not as a current status.

---

## Executive Summary

The article describes the evolution from **Spec-Driven Development (SDD)** to **Living
Specifications** — specifications that remain useful after a change has been integrated into the
software, making divergence visible and convergence cheap.

Our project **already practices many of the fundamental principles** (explicit architecture
boundaries, tests as executable evidence, documentation synchronized via gates), but there are clear
opportunities to bring the specification closer to the code, make requirements traceable, and
automate drift detection.

---

## 1. Current State vs. Article Concepts

| Article Concept | Current State in the Project | Gap / Opportunity |
|---|---|---|
| **Specification as the source of truth** | `AGENTS.md`, `README.md`, `MONGODB_ARCHITECTURE.md`, `docs/` — rich documentation, but **outside the code** | Move component specifications into `package-info.java` (Markdown Javadoc) |
| **Spec-Test-Code triangle** | ✅ Strong: Ports define contracts, tests validate, code implements | Missing explicit traceability: `Requirement → Test → Code` |
| **Testable requirements (EARS)** | Requirements implicit in tests and docs; no stable IDs | Adopt EARS notation with IDs (`REQ-XXX`) linked to tests |
| **Living specification (Living Spec)** | Docs synchronized via `check-doc-sync.sh`, but **manually** | Automate drift detection: specification ↔ tests ↔ code |
| **SBCE: specification next to the code** | Specifications in `/docs` and at the root, separated from the code | `package-info.java` in every *Business Component* (e.g. `core/model`, `core/service`, `infra/adapter/output/persistence`) |
| **Architecture adapters (SDD4J)** | Fixed Hexagonal Architecture (Ports & Adapters) | We already have clear boundaries; we could formalize *Business Components* inside the hexagon |
| **Inversion of Control in the process** | Custom opencode skills; gates as validation | Compose skills per component (e.g. domain-validation skill, persistence skill) |

---

## 2. Concrete Improvement Opportunities

### 2.1 Specification per Component (`package-info.java`)

**Proposal:** Every *Business Component* (a cohesive business capability) gets a `package-info.java`
with Markdown Javadoc containing:
- Component purpose
- EARS requirements with stable IDs (`REQ-SHORTEN-001`, `REQ-REDIRECT-002`, etc.)
- Input/output contracts (Ports)
- Local architectural decisions (inline ADR)

**Example — `core/service/package-info.java`:**
```java
/**
 * # Component: UrlShortenerService (URL shortening)
 *
 * ## Purpose
 * Orchestrates the shortening flow: validation, code generation, persistence,
 * quota, cache and metrics.
 *
 * ## Requirements (EARS)
 *
 * ### REQ-SHORTEN-001
 * **When** a shorten request arrives with a valid URL and available quota,
 * **the Business Component shall** generate a unique Base62 code, persist it and return the code.
 *
 * ### REQ-SHORTEN-002
 * **When** a custom (vanity) alias is requested and already exists,
 * **the Business Component shall** reject it with `AliasAlreadyExistsException`.
 *
 * ### REQ-QUOTA-001
 * **When** a user reaches the plan's vanity URL limit,
 * **the Business Component shall** reject it with `QuotaExceededException`.
 *
 * ## Ports (Contracts)
 * - Inbound: `ShortenUrlUseCase`, `GetUrlUseCase`
 * - Outbound: `UrlRepositoryPort`, `UserRepositoryPort`, `UrlCachePort`, `IdGeneratorPort`, `MetricsPort`, `RateLimiterPort`
 *
 * ## Local Decisions (inline ADR)
 * - ID generation: cryptographically random Base62, 7 chars, retry on collision (not Hashids, not a Redis counter)
 * - No URL deduplication: same long URL → distinct codes
 * - Isolated namespace: generated codes (7 Base62 chars) vs vanity (min-length + `-`/`_`)
 */
package ca.tyny.urlshortener.core.service;
```

**Benefits:**
- Specification **in the same directory** as the code → natural discovery by humans and agents
- Native `javadoc` generates navigable HTML
- Java 25 supports Markdown in Javadoc natively
- Agents (opencode, etc.) read `package-info.java` as immediate context

---

### 2.2 EARS Requirements with Traceability (Requirement → Test → Code)

**Proposal:** Adopt the EARS pattern for requirements and link them to tests through an annotation or
a naming convention.

**EARS format (from the article):**
```
When <trigger>, the Business Component shall <response>.
```

**Mapping in the project:**
| Requirement ID | EARS | Linked Test(s) | Code |
|---|---|---|---|
| `REQ-SHORTEN-001` | When a shorten request arrives with valid URL and available quota, the BC shall generate a unique Base62 code, persist it, and return the code. | `ShortenFlowIT.shouldShortenUrl`, `UrlShortenerServiceTest.shouldGenerateUniqueCode` | `UrlShortenerService.shorten()` |
| `REQ-REDIRECT-001` | When a redirect request arrives for an existing code, the BC shall return 302 with original URL and track click asynchronously. | `RedirectIT.shouldRedirect`, `ReadPathIT` | `UrlController.redirect()`, `UrlShortenerService.getOriginalUrl()` |
| `REQ-RATE-001` | When redirect requests exceed per-IP bucket, the BC shall reject with 429 and `Retry-After` header. | `RedirectRateLimitIT` | `RateLimiterAdapter`, `UrlController.redirect()` |

**Practical implementation:**
- Test naming convention: `*Test#REQ_XXX_*`
- Custom annotation `@TracesRequirement("REQ-XXX")` (optional, for tooling)
- CI gate: verifies that every `REQ-` in `package-info.java` has a corresponding test

---

### 2.3 Drift Detection Gate (Living Spec Gate)

**Proposal:** New script `scripts/check-living-spec.sh` (running in `verify` + CI) that verifies:

1. **Spec → Test:** Every `REQ-XXX` in `package-info.java` has at least one test with
   `@TracesRequirement("REQ-XXX")` or a name containing `REQ_XXX`
2. **Test → Code:** Integration/E2E tests exercise the Ports declared in the component
3. **Code → Spec:** Changes to Ports/UseCases without a `package-info.java` update produce a warning
4. **Drift Metrics:** Percentage of requirements covered by tests (target ≥ 90%)

**Example output:**
```
=== Living Specification Gate ===
Component: core/service (UrlShortenerService)
  REQ-SHORTEN-001 ✅ (ShortenFlowIT:REQ_SHORTEN_001)
  REQ-SHORTEN-002 ✅ (ShortenFlowIT:REQ_SHORTEN_002)
  REQ-QUOTA-001 ⚠️  NO TEST LINKED
  REQ-REDIRECT-001 ✅ (RedirectIT:REQ_REDIRECT_001)
  REQ-RATE-001    ✅ (RedirectRateLimitIT:REQ_RATE_001)

Coverage: 4/5 requirements traced (80%) — TARGET 90%
FAIL: Coverage below threshold
```

---

### 2.4 Explicit Business Components in the Hexagon

Our architecture already separates `core/` (domain + use cases) from `infra/` (adapters). We can
**formalize Business Components** inside that structure:

| Business Component | Package(s) | Business Capability |
|---|---|---|
| `UrlShortener` | `core/model`, `core/idgeneration`, `core/service/UrlShortenerService`, `core/ports/incoming/ShortenUrlUseCase`, `core/ports/incoming/GetUrlUseCase` | Shorten URL, resolve redirect |
| `UserManagement` | `core/model/User`, `core/service/UserService`, `core/ports/incoming/RegisterUseCase`, `core/ports/incoming/LoginUseCase`, `core/ports/outgoing/UserRepositoryPort` | Registration, login, quota, plans |
| `Analytics` | `core/model/ClickEvent`, `core/ports/outgoing/AnalyticsPort`, `infra/adapter/output/analytics/*` | Click collection, aggregation, retention |
| `RateLimiting` | `core/ports/outgoing/RateLimiterPort`, `infra/adapter/output/redis/RedisRateLimiterAdapter` | Anti-enumeration protection on redirect |
| `Cache` | `core/ports/outgoing/UrlCachePort`, `infra/adapter/output/redis/RedisUrlCache` | Cache-aside + Bloom filter on the hot path |

Each one gets a `package-info.java` with its requirements, Ports and local decisions.

---

### 2.5 Composable Skills per Component (Inversion of Control in the Process)

The article proposes **composed skills** instead of monolithic instructions. For opencode/agents:

| Skill | Responsibility | Component(s) |
|---|---|---|
| `skill-domain-validation` | Domain validation (Hostnames, ReservedWords, SSRF) | `UrlShortener`, `UserManagement` |
| `skill-persistence-mongo` | Mongo repository patterns, migrations, indexes | `UserManagement`, `Analytics` |
| `skill-cache-redis` | Cache-aside, Bloom filter, Caffeine L1 | `Cache` |
| `skill-rate-limiting` | Redis token bucket, Lua scripts, headers | `RateLimiting` |
| `skill-hexagonal-boundary` | Verifies `core/` does not import `infra/` | All (global gate) |
| `skill-living-spec` | Verifies REQ→Test coverage, spec↔code drift | All |

**Usage:** The agent loads only the skills relevant to the component being edited → smaller, more
precise context.

---

### 2.6 Architectural Documentation as Code (Unified ADR + Spec)

We currently have:
- `docs/adr/0001-...md` through `0008-...md` (global ADRs)
- `MONGODB_ARCHITECTURE.md` (data model)
- `AGENTS.md` (rules, debt matrix, commands)

**Proposal:** Component-scoped ADRs live in the component's `package-info.java`; global ADRs stay in
`docs/adr/`. Example: the "random Base62 vs Hashids" decision → `core/idgeneration/package-info.java`
(local), not a global ADR.

---

## 3. Phased Implementation Plan

### Phase 1 — Foundation (1-2 weeks)
- [ ] Add `package-info.java` to the first 5 Business Components with Markdown Javadoc
- [ ] Define the EARS + ID convention (`REQ-<COMPONENT>-<NNN>`)
- [ ] Create the `scripts/check-living-spec.sh` script (MVP: spec→test coverage)
- [ ] Integrate it into `./mvnw verify` (`living-spec` profile)

### Phase 2 — Traceability (2-3 weeks)
- [ ] `@TracesRequirement` annotation + test naming convention
- [ ] CI gate fails when coverage < 90%
- [ ] Consolidated HTML report (Javadoc + coverage matrix)

### Phase 3 — Advanced Automation (continuous)
- [ ] opencode `living-spec` skill for agents
- [ ] Automatic drift detection: a PR changes a Port → suggests a `package-info.java` update
- [ ] ArchUnit integration: validate that tests only use Ports declared in the component

---

## 4. Expected Benefits

| Metric | Current | Target After Implementation |
|---|---|---|
| **Onboarding time** (new dev understanding a component) | ~2h (reading scattered docs) | ~15min (reading `package-info.java` + linked tests) |
| **Spec↔code drift detected in CI** | Manual (code review) | Automatic (`check-living-spec` gate) |
| **Requirement→test coverage** | Implicit, not measured | ≥ 90% measured and displayed |
| **Context for agents (opencode)** | Global AGENTS.md (large) | Local `package-info.java` (precise, small) |
| **Docs maintenance** | Manual synchronization via `check-doc-sync` | Local synchronization (same directory as the code) |

---

## 5. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| **Overhead of maintaining `package-info.java`** | Start only with the 3-4 most frequently changed components; auto-generate skeletons via script |
| **Duplication with `AGENTS.md`/`docs/`** | Clear rule: `package-info.java` = *local* specification of the component; `AGENTS.md`/`docs/` = *global* rules, cross-cutting ADRs, operational guides |
| **Legacy tests without EARS IDs** | Incremental migration: new tests get an ID; legacy ones are marked `REQ-LEGACY` with a debt item |
| **Java 25 Markdown Javadoc — tooling** | Verify the `javadoc` tool and IDE support; fallback: Javadoc HTML + Markdown rendered on GitHub/GitLab |

---

## 6. Conclusion

The article validates that **specifications close to the code, testable and traceable** are the
antidote to the inevitable drift between intention and implementation — especially in projects with
AI agents.

Our project **already has a solid foundation** (hexagonal, explicit ports, layered tests,
architecture gates). Adopting **Living Specifications via `package-info.java` + EARS + a drift gate**
would be a natural evolution, not a revolution.

**Recommended next step:** Proof of concept in the `UrlShortener` component (largest surface of
change) — create `core/service/package-info.java` with 5-8 EARS requirements, link the existing
tests, and run the experimental gate.

---

## Appendix: Article References

- **SLDD (Spec-Driven Development loop):** https://github.com/soujava/sldd-skills
- **SBCE (Specification by Business Component):** https://sbce.space/ | https://bce.design/
- **SDD4J (Spec-Driven Development for Java):** https://github.com/soujava/agent-skills
- **OpenSpec:** https://openspec.dev/
- **GitHub Spec Kit:** https://github.github.com/spec-kit/
- **EARS (Easy Approach to Requirements Syntax):** https://alistairmavin.com/ears/
- **Original article by Loiane Groner:** https://loiane.com/2026/03/vibe-coding-with-specs-driven-feedback-loops/
