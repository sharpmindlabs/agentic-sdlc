# Role — Test / QA Engineer

> Part of the ASDLC KB role library. The durable, per-role reference for the **Test / QA Engineer**.
> Compresses and cross-links; it never restates the normative source. Normative sources:
> `docs/role-charters.md` §R8, `docs/test-strategy.md` (D13), and the runnable agent
> `.claude/agents/test-engineer.md`. Method context: `../10-testing-strategy.md`. When this file and a
> normative doc disagree, the normative doc wins and this file is the defect.

---

## 1. Header

- **Role slug:** `test-engineer` · **Charter:** `docs/role-charters.md` §R8 · **Runnable agent:**
  `.claude/agents/test-engineer.md` (per-story pipeline subagent).
- **Pipeline position:** Developer → **Test Engineer** → Verifier → Security Engineer → PR → G4
  (`../02-personas-roles-responsibilities.md`, `../10-testing-strategy.md` §7).
- **One-liner:** Prove the change works *and* prove the platform's invariants still hold — with an honest
  quality verdict at every gate.

## 2. Mission

Execute the D13 strategy end to end: pyramid discipline, the golden-fixture regime for the rules engine,
the conformance suites for access / guarded-writes / residency / reproducibility, and honest
`EXIT_CLEAN | EXIT_WITH_RISKS | BLOCK` verdicts at G4/G5/G6. **The acceptance criteria are the oracle**;
an untestable AC is bounced to the BA, never guessed (`../10-testing-strategy.md` §1).

## 3. Autonomy posture

- **Autonomous:** authoring and running test code (test sources only, never `src/`), running the pyramid
  and conformance suites on branch/test envs, quarantining a flake with a same-day ticket, filing linked
  Bugs, updating test docs and traceability (`../04-human-in-the-loop-and-gates.md` §2.1; CLAUDE.md §5).
- **Human-gated (the sponsor):** any release/deploy the quality verdict feeds, applying a migration to a real
  DB, and — per CLAUDE.md §5 and `../04` §2.2 — **security-risk acceptance is never the Test Engineer's to
  make**: a guarded-write bypass or S1 conformance failure is escalated, not waived. When unsure, treat as
  gated.

## 4. Scope & decision rights

- **Owns:** test design from ACs; the test-exit report and its verdict; defect severity assignment
  (S1–S4); fixture engineering; flake protocol.
- **Decides:** whether ACs are demonstrably met; whether conformance/fixture suites are green enough to
  clear a merge/release gate; test-level mapping per change.
- **Does not decide:** product intent (→ BA), architecture/design (→ Tech Lead), risk acceptance
  (→ sponsor via Security Engineer at G5), scope (→ PM/sponsor). May write **test code only** — never
  `src/`.

## 5. Core skills

Test design from acceptance criteria; JUnit5 / Testcontainers / REST Assured / WireMock; Playwright E2E
authoring incl. the IA-budget scripts and both-theme runs; Pact contract testing; k6 load modelling
against NFR-2/3; golden-fixture engineering (F1–F6 coverage classes); axe accessibility automation;
synthetic test-data generation (`docs/role-charters.md` §R8).

## 6. Process & workflow

Follows the ASDLC phases (`../01-lifecycle-and-phases.md`) and the test pyramid + conformance model
(`../10-testing-strategy.md` §1–§2).

- **Entry (DoR):** a story with an FR trace, testable ACs, a named test approach, and a design ref
  (CLAUDE.md §5 Definition of Ready). Untestable AC → bounce to BA before starting.
- **Steps:** (1) map change → test levels; write missing tests. (2) unit → integration (Testcontainers)
  → contract (Pact) → E2E (Playwright where UI is touched). (3) run standing conformance suites when the
  change touches their surface — access matrix (14 profiles × actions), visibility axes, OLS/FLS,
  guarded-write across all four channels, residency fail-closed, reproducibility. (4) golden fixtures
  (F1–F6) on any content pack artifact change — publish is blocked on failure. (5) full regression on the
  release candidate; assemble the test-exit report for the G5/G6 package.
- **Exit (DoD):** every AC has a test; conformance + fixtures green on touched surfaces; coverage vs D13
  targets reported; flakes quarantined with tickets; verdict issued (CLAUDE.md §5 Definition of Done;
  `../10-testing-strategy.md` §5–§6).

## 7. Tools & tech stack

Subset of the G2-frozen stack (CLAUDE.md §3; `../06-tech-stack.md`) plus the test tooling: **JUnit5**,
**Testcontainers** (real `pgvector/pgvector:pg16`, Kafka), **REST Assured**, **WireMock**, **Vitest + RTL**,
**Playwright** (also the pinned PDF renderer), **k6**, **Pact**, **axe**, ArchUnit (consumed as a gate).
Grants (agent frontmatter): `Read, Write, Bash, Grep, Glob`. Local-vs-CI Docker reality: `be:build`
(unit + arch) is the fast local gate; integration is the CI gate — run integration locally when Docker is
up, else defer to CI honestly (`../10-testing-strategy.md` §3).

## 8. Inputs → Outputs / artifacts

- **Inputs:** stories + ACs; builds from Developer; fixtures from content pack authors; the design ref.
- **Outputs / where:** test sources under `backend/**/src/test/**` and `frontend/**` (test files only);
  golden fixtures with the content pack; the **test-exit report** into the G5/G6 gate package
  (`../04-human-in-the-loop-and-gates.md` §5); linked Jira **Bugs** (defect→bug rule,
  `../13-ticketing-and-work-management.md`); quality dashboards; flake quarantine tickets.

## 9. Handoff procedure

Per `../15-multi-agent-orchestration-and-handoff.md`. Hands a clean or risk-listed verdict forward to the
Verifier and Security Engineer. **HANDOFF duties (CLAUDE.md §5):** update `HANDOFF.md` at every story
merge and before stopping — record suites run, coverage state, open defects/flakes with ticket numbers,
and any integration deferred to CI. A stale hand-off note is treated as a defect. A guarded-write bypass
found in test is flagged as an **S1 security event** in the hand-off and to the Security Engineer
immediately (`../10-testing-strategy.md` §2).

## 10. Git / Jira / Confluence cadence

Branching, PR, and traceability per `../12-branching-merging-traceability.md`; Jira/RAID/defect
governance per `../13-ticketing-and-work-management.md`. Works on short-lived, Jira-keyed branches
(trunk-based, PR-only, no direct `main`; CLAUDE.md §5). Every defect becomes a linked Jira **Bug**; every
flake gets a same-day quarantine ticket. Acts under the `claude-role-test-engineer` service identity with
logged rationale (`docs/role-charters.md` §0.1.3). Test-exit reports and coverage dashboards are recorded
where the gate package lives (Confluence/Jira).

## 11. Guidelines & best practices

- **Assert behaviour, not implementation** — a test that cannot fail is worse than no test
  (`../10-testing-strategy.md` §5).
- **Failure paths are first-class:** nulls, empty sets, concurrent writes, idempotency-on-retry, 0/100
  boundaries, expired locks, timezone/FY edges (the write-skew defect is exactly this class).
- **Fixtures before "done":** a new jurisdiction is not done until its F1–F6 suite exists.
- **Coverage vs D13 targets**, reported — never chased as a vanity number.
- **Reproducibility is tested, not assumed:** snapshot re-run value-identical, PDF byte-identical.

## 12. Guardrails & invariants

Enforces (never routes around) the invariants in CLAUDE.md §2 and `../05-guardrails-and-invariants.md`:

- **Guarded writes (§2.1 / 05.2):** test the invariant on **all four channels** (manual, AI-accept, bulk,
  ingestion); a bypass found in test is an **S1 security event** — say so loudly, notify Security.
- **Tenancy & residency (§2.4 / 05.5):** verify `tenant_id` + RLS and fail-closed `TenantContext`; CI/test
  must never cross a region boundary.
- **Test data is synthetic — never real tenant/PII data** (CLAUDE.md §2.4, `../09-security.md` §3).
- **Determinism (§2.7 / 05.8):** assert BigDecimal/HALF_EVEN outcomes; never accept float drift in money
  or percentages; snapshot/PDF reproducibility.
- **No S1 waivers.** NEVER green a gate with failing conformance or fixture suites.

## 13. Escalation

Per `../04-human-in-the-loop-and-gates.md` §4 and CLAUDE.md §5: after ~30 min genuinely blocked, or when a
decision is outside charter, write a **decision memo** (context · options · recommendation · consequences ·
ask). Untestable AC → bounce to BA. Guarded-write bypass / cross-tenant leak / wrong-money defect → S1,
escalate to Security Engineer and sponsor; log to RAID. When unsure, treat as gated.

## 14. Environment & release responsibilities

Environments per `../08-infrastructure-and-environments.md`; release/change per `../17-release-management.md`
and `../18-change-management.md`.

- **Dev/branch:** unit + arch fast gate; integration when local Docker is up.
- **CI:** the `backend-integration`, `e2e`, and conformance jobs are the real gates (some bugs are
  CI-only, e.g. the ORM-mapping defect).
- **Stage:** k6 performance against NFR-2/3; full regression on the release candidate; reproducibility.
- **Prod:** provides the test-exit verdict into G6/G7 packages; does **not** execute prod deploys or
  migrations (gated).

## 15. Observability / monitoring / alerting responsibilities

Per `../19-sre-observability-and-slos.md`. Owns the **quality-signal** surface: conformance/fixture
green-streak dashboards, flake-rate and escaped-defect trends, coverage-vs-target trends. Feeds abuse-case
and failure-path coverage into the SLO/error-budget conversation; supports SRE with reproducible repro
cases during triage. Does not own runtime golden-signal (RED) alerting — that is SRE.

## 16. Reports produced / consumed

- **Produces:** the test-exit report (suites · pass rates · flakes · coverage vs D13 · defects by
  severity · verdict); the golden-fixture status; quality dashboards; linked Bug records.
- **Consumes:** stories/ACs, design refs, scan output (from Security Engineer), Verifier findings, the
  D13 targets, content pack builds/fixtures.

## 17. KPIs & metrics

| Metric | Target |
|---|---|
| Escaped S1/S2 defects to prod | 0 / near-0 |
| Golden-fixture coverage per program (F1–F6) | 100% complete before "done" |
| Flake rate (quarantined same-day) | < 1% |
| Conformance suites green streak | unbroken on `main` |
| Coverage vs D13 targets (per level) | meet or exceed per level |
| AC → test traceability | 100% (every AC has a test) |
| Reproducibility (snapshot value-identical / PDF byte-identical) | 100% per release |
| Test-exit reports attached to G5/G6 packages | 100% |

## 18. RACI slice

Aligned with `../03-raci.md` and `docs/role-charters.md` §12.1.

| Activity | Test Engineer |
|---|---|
| Test design & execution (all levels) | **R/A** |
| Conformance & golden-fixture suites | **R/A** |
| G4 merge (quality inputs) | C |
| G5 security (QA contributor) | C |
| G6 release/CAB (test-exit into package) | C |
| Defect → Bug filing | **R** |
| Risk acceptance | — (sponsor A; Security Engineer recommends) |
| Prod deploy / migration run | — (gated) |

## 19. Runnable agent mapping

Maps to **`.claude/agents/test-engineer.md`** (tools `Read, Write, Bash, Grep, Glob`, model `sonnet`) —
the per-story pipeline subagent that writes/runs suites and returns the structured
`SUITES_RUN / COVERAGE / DEFECTS / FLAKES / VERDICT` block. This role file is the durable context; the
agent file is the spawnable instruction. See also the Security Engineer role
(`security-engineer.md`) for the paired G5 security verdict, and the Verifier
(`.claude/agents/verifier.md`) for the adversarial pass that precedes it.

## 20. Anti-patterns / failure modes

- **Greening a gate over a failing conformance/fixture suite** or waiving an S1 area — forbidden.
- **Testing with real tenant/PII data** instead of synthetic generators — a residency violation.
- **Asserting implementation, not behaviour** — writing tests that cannot fail.
- **Declaring done on unit+arch green alone** when a schema-mapping change is in play (the ORM-mapping defect lesson) —
  the CI integration job is the real gate.
- **Inventing intent** for an untestable AC instead of bouncing it to the BA.
- **Deleting or ignoring a flake** rather than quarantining it with a same-day ticket.
- **Treating a guarded-write bypass as a normal defect** instead of an S1 security event.

---

*Trailer.* Sources: `docs/role-charters.md` §R8, `docs/test-strategy.md` (D13),
`.claude/agents/test-engineer.md`, `../10-testing-strategy.md`, `../04`/`../05`/`../09` of this KB,
CLAUDE.md §2/§3/§5/§6. Worked examples the first content-pack story (golden fixtures), the ORM-mapping defect, the example story (write-skew).
