# 06 — Tech Stack

> Part of the ASDLC KB. The frozen stack, why it is frozen, and the procedure to deviate. This section
> is a method reference, not a re-statement of the stack spec — the normative source is
> `docs/tech-stack.md` (the stack-baseline ADR) and `CLAUDE.md` §3.

---

## 1. The stack is frozen (G2 · an ADR)

The technology stack was decided once, early, at gate **G2**, and is **FROZEN** as an ADR
(2026-08-10). Freezing is deliberate: it removes per-story stack debates, makes every agent's output
predictable, and lets the guardrails assume a known toolchain. **Deviations require an ADR + change
control** — never an ad-hoc dependency.

Selection principles (an ADR context): **OSS-first**, **Azure primary** with an OSS fallback for every
managed piece, **in-house/air-gapped portable**, and a **JVM-coherent** rules/workflow/integration core.

---

## 2. The stack (from `CLAUDE.md` §3 / an ADR)

| Layer | Technology |
|---|---|
| Backend | **Spring Boot (Java 21)** |
| Frontend | **React 18 + TypeScript + Vite** |
| Datastore | **PostgreSQL 16 + pgvector** |
| Messaging / integration | **Kafka** (+ Connect) · **Camel** · **Redis** |
| Identity | **Keycloak** |
| Rules / workflow | **Flowable (BPMN + DMN + CMMN, unified)** · **CEL** · **Temporal** (durable orchestration) |
| Search | **OpenSearch** |
| AI gateway | **LiteLLM** |
| DB migration | **Flyway** |
| Observability | **OpenTelemetry** + **Prometheus / Loki / Tempo / Grafana** |
| API gateway | **APISIX** |
| Backend testing | **JUnit5 · Testcontainers · REST Assured · WireMock** |
| Frontend testing | **Vitest + RTL** |
| E2E | **Playwright** (also the **pinned PDF renderer** — Chromium) |
| Performance | **k6** |
| Contract testing | **Pact** |
| Cloud / orchestration | **Azure / AKS** |
| IaC / GitOps | **OpenTofu + Helm + Argo CD** |
| Secrets | **Vault** |
| Object storage | Azure Blob (**MinIO** fallback) |
| Security scanning | Semgrep · Sonar · Trivy · ZAP · ClamAV |
| Feature flags | Unleash |

Deferred (an ADR): Linkerd, ClickHouse. Optional: Superset.

---

## 3. Why these choices (the load-bearing rationale)

A few choices are load-bearing for the *method*, not just the product:

- **One JVM ecosystem for rules + workflow + integration.** Flowable (DMN/BPMN/CMMN), CEL, Temporal,
  Kafka, and Camel all run on the JVM alongside Spring Boot. Agents reason about one runtime, one
  dependency graph, one build (Gradle). This coherence is what makes the config-not-code content-pack model
  (DMN eligibility + CEL + a calc DAG) tractable.
- **Postgres at depth.** RLS (tenancy invariant), `daterange` + exclusion constraints (effective-dating),
  closure tables (access model), append-only triggers (audit) — the datastore itself enforces several
  invariants. pgvector keeps AI grounding in-cell (residency).
- **Playwright as the pinned PDF renderer.** Reproducibility (byte-identical re-render) is contractual
  (NFR-7); the renderer is version-pinned **per FormTemplate version** — an upgrade is a change-controlled
  event, not a silent bump.
- **Testcontainers for integration.** Real Postgres/Kafka in the test, not mocks — the only way to prove
  RLS, triggers, and `daterange` behaviour. This drives the local-vs-CI Docker reality in §10.
- **Determinism.** BigDecimal + HALF_EVEN (never float, never `Money`'s HALF_UP in calc) — a stack-level
  convention enforced by the calc paths (§05.8).

---

## 4. The deviation procedure

The stack is frozen, but not immovable. To add, remove, or swap any dependency:

1. **Author an ADR** (`docs/adr-log.md`) with Context / Decision / Consequences / Alternatives rejected.
   The Tech Lead role owns it; it starts `Proposed`.
2. **Change control** — the deviation is a change record and, because it touches the G2-frozen baseline,
   a **sponsor decision** (ratification `Proposed → Accepted` is HITL).
3. **Ripple** — update `docs/tech-stack.md`, `CLAUDE.md` §3, and any affected build config in the same
   change.
4. Only then may the dependency appear in `build.gradle.kts` / `package.json`.

The Developer guardrail is explicit: *"NEVER add a dependency outside the frozen stack without a
tech-lead ADR"* (`developer.md`). The Tech Lead guardrail mirrors it: *"NEVER allow a stack deviation
without an ADR + change control"* (`tech-lead.md`).

---

## 5. Stack gotchas that became operating knowledge

Real hard-won facts from a product instance — these are stack-level traps every agent should
know:

- **Flowable pulls Liquibase transitively.** `flowable-dmn-engine` (added by the eligibility-engine story) transitively pulls
  `liquibase-core`, which activates Spring Boot's `LiquibaseAutoConfiguration` and fails every
  `@SpringBootTest` (this app uses **Flyway**). Fix on `main`: `exclude(group="org.liquibase",
  module="liquibase-core")` on the flowable dependency. **Do not re-add it.**
- **Integration-test heap.** `backend/build.gradle.kts` pins `maxHeapSize=3g` + `forkEvery=12` on the
  `integrationTest` task — 40+ `@SpringBootTest` classes each boot a fresh context (per-class random
  Testcontainers port defeats context caching) and OOM the default 512m fork otherwise.
- **Testcontainers image.** Integration tests use `pgvector/pgvector:pg16` (not vanilla postgres) so the
  vector extension is present.
- **Hibernate column-name derivation (the ORM-mapping defect).** A JPA `@Column` with no explicit name on a
  camelCase field (e.g. `basisJson`) derives `basis_json`, which fails Hibernate schema-validation
  against a differently-named DDL column — **invisible to `be:build` (needs a real DB), only CI catches
  it.** Always give jsonb/renamed columns an explicit `@Column(name=…)`. (See §11/§13 for the full CI
  cascade.)

---

*Trailer.* Sources: `docs/tech-stack.md` (an ADR), `CLAUDE.md` §3, `docs/adr-log.md` an ADR,
`HANDOFF.md` §4, `docs/sad-nfr.md` (NFRs). Last updated 2026-08-14 (v1.0).
