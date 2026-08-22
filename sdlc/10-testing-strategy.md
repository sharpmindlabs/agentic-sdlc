# 10 — Testing Strategy

> Part of the ASDLC KB. The test regimes, the local-vs-CI Docker reality, and the coverage philosophy.
> Normative source: `docs/test-strategy.md` (D13); the Test/QA charter (`docs/role-charters.md` §R8) and
> `.claude/agents/test-engineer.md`.

---

## 1. The test pyramid, on the frozen tools

| Level | Tooling | What it proves | Where it runs |
|---|---|---|---|
| **Unit** | JUnit5 (backend), Vitest + RTL (frontend) | logic units in isolation | `be:build` (local + CI), `fe` (local + CI) |
| **Architecture** | ArchUnit | module boundaries, guarded-write callers, no cross-schema SQL, migration conventions | `be:build` (local + CI) |
| **Integration** | **Testcontainers** (real Postgres `pgvector/pg16`, Kafka, …) + REST Assured + WireMock | RLS, triggers, `daterange`, real HTTP round-trips | **CI** (Docker); local when Docker is up |
| **Contract** | **Pact** | module-boundary compatibility | CI, updated when an `*.api` boundary is touched |
| **E2E** | **Playwright** | user journeys + IA-budget scripts, both themes | CI (`e2e` job) |
| **Performance** | **k6** | NFR-2/3 latency/throughput targets | staging |
| **Accessibility** | axe | WCAG 2.1 AA, both themes, ≥1 light-accent palette | per release |

The **acceptance criteria are the test oracle.** If an AC is untestable, the Test Engineer **bounces it
to the BA** rather than inventing intent (`test-engineer.md`).

---

## 2. The conformance suites (they gate the release)

Beyond the pyramid, standing **conformance suites** prove the platform invariants hold everywhere. They
run when a change touches their surface and on every `main` merge; any red **blocks the release**:

| Suite | Proves | Blocks |
|---|---|---|
| Golden fixtures per content pack (**F1–F6**) | eligibility verdicts (incl. needs-review), calc numbers, scenarios, effective-date boundaries, the allocation step (incl. infeasible) | **content pack publish** |
| Access-matrix (14 profiles × actions) | the capability model is correct | release |
| Visibility axes + OLS/FLS layering | no leakage across role/territory/account | release |
| **Guarded-write, all 4 channels** (manual/AI/bulk/ingest) | the invariant holds in every channel | release |
| Residency fail-closed | no cross-cell processing | release |
| Reproducibility | snapshot re-run **value-identical**; PDF re-render **byte-identical** | release |

**Golden fixtures are the crown jewels** for the rules engine. A new jurisdiction is not "done" until its
fixture suite (F1–F6) exists — fixtures **before** authoring is complete. In a product instance, the first
content-pack story shipped with golden fixtures that let `main` compute a real jurisdiction's figure
deterministically (§07.2).

A **guarded-write bypass found in test is an S1 security event** — the Test Engineer says so loudly and
notifies Security. There are **no "known failure" waivers on S1 areas.**

---

## 3. The local-vs-CI Docker reality (important, easy to get wrong)

Integration tests need Docker (Testcontainers boots real Postgres/Kafka). Two facts govern where tests
run:

1. **In CI, integration always runs** — the `backend-integration` job runs `./gradlew integrationTest`
   on a Docker-capable runner, gated behind the unit/arch `backend` job.
2. **Locally, Docker availability varies.** In worktree agent sessions Docker **is** available:
   `docker info`; if the daemon is down, `dockerd >/tmp/dockerd.log 2>&1 &` then wait ~8s. Testcontainers
   pulls `pgvector/pgvector:pg16`. **Run integration tests locally before opening the PR** when you can
   (`HANDOFF.md` §4). Where local Docker egress is blocked, integration is deferred to CI — and that is
   an honest, expected part of the flow, not a gap.

Practical consequence: **`be:build` (unit + arch) is the fast local gate; integration is the CI gate.**
Some classes of bug are therefore **only caught in CI** — see §4.

**Integration-test heap (`HANDOFF.md` §4):** `backend/build.gradle.kts` pins `maxHeapSize=3g` +
`forkEvery=12` on the `integrationTest` task; 40+ `@SpringBootTest` classes each boot a fresh context and
OOM the default 512m fork otherwise.

---

## 4. Worked example — a bug only CI could catch (the ORM-mapping defect)

The **Hibernate column-name cascade** is the canonical "why integration runs in CI" story. A JPA
`@Column` with **no explicit name** on a camelCase field (`basisJson`) derives `basis_json`, which fails
Hibernate **schema-validation** against a differently-named DDL column. This is **invisible to `be:build`
(no real DB)** and only surfaces when a `@SpringBootTest` boots against a real Postgres — i.e. in the
`backend-integration` CI job. The failure cascaded across the integration suite; it was tracked as
**a linked Jira Bug** and fixed by giving jsonb/renamed columns an explicit `@Column(name=…)`. The rule is
now operating knowledge in `HANDOFF.md` §8.

Lesson encoded in the method: the local fast-gate (`be:build`) is necessary but not sufficient; **do not
declare done on unit+arch green alone when a schema-mapping change is in play** — the CI integration job
is the real gate.

---

## 5. Coverage philosophy

- **Coverage is measured against D13 targets per level**, reported in the Test-Exit report — not chased
  as a single vanity number.
- **Assert behaviour, not implementation.** The Verifier explicitly checks whether a test would fail if
  the logic were wrong, or merely asserts what the code happens to do. A test that cannot fail is worse
  than no test.
- **Every acceptance criterion has a test.** The AC is the oracle; a story is not done until its ACs are
  demonstrably met (DoD).
- **Failure paths are first-class.** Nulls, empty sets, concurrent writes, idempotency-on-retry, 0/100
  boundaries, expired locks, timezone/FY edges — the Verifier attacks these and the Test Engineer covers
  them. The write-skew defect (§01.2.3) is exactly a concurrent-write failure path.
- **Reproducibility is tested, not assumed.** Snapshot re-run value-identical; PDF byte-identical — per
  release.

---

## 6. The Test-Exit report and defect severity

The Test Engineer's verdict is one of `EXIT_CLEAN | EXIT_WITH_RISKS(listed) | BLOCK`, backed by a
Test-Exit report: suites run · pass rates · flakes (quarantined with a ticket, never deleted) · coverage
vs. targets · defects by severity. Severity ladder:

- **S1** — data-integrity / guarded-bypass / security / cross-tenant / wrong money. **Stop-line.**
- **S2** — functionally wrong.
- **S3** — degraded / edge-case.
- **S4** — cosmetic.

Any defect found becomes a **linked Jira Bug** (the defect→bug rule, §13). A flaky test is quarantined
with a ticket the same day.

---

## 7. Where testing sits in the pipeline

```
Developer (unit + arch, local be:build) → Test Engineer (integration/contract/E2E + conformance, CI)
   → Verifier (adversarial, read-only) → Security Reviewer → PR → CI (all jobs) → G4
```

Conformance + fixtures run continuously across the build loop and gate the **release** (G5/G6), while
unit/arch/integration gate each **merge** (G4). See §01 and §11.

---

*Trailer.* Sources: `docs/test-strategy.md` (D13), `docs/role-charters.md` §R8,
`.claude/agents/test-engineer.md`, `.github/workflows/ci.yml`, `HANDOFF.md` §4/§8. Worked examples: the first content-pack story
golden fixtures, the ORM-mapping defect, the write-skew defect. Last updated 2026-08-14 (v1.0).
