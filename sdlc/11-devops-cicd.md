# 11 — DevOps and CI/CD

> Part of the ASDLC KB. The CI pipeline as it actually exists (`.github/workflows/ci.yml`), migration
> gating, and release management. Normative source: `docs/devops-cicd.md` (D14) and
> `docs/release-change-mgmt.md` (D16).

---

## 1. The CI pipeline (`.github/workflows/ci.yml`)

CI runs on `push` to `main`, on every `pull_request`, and on `workflow_dispatch`. Concurrency is grouped
per ref with `cancel-in-progress`. Job graph:

```
guardrails ──┬──► backend (build + unit + arch) ──► backend-integration (Testcontainers)
             ├──► frontend (lint + typecheck + unit) ──► e2e (Playwright)
             └──► design-conformance
```

**`guardrails` runs first and cheapest — "if this job fails, nothing else matters."** Everything else
`needs: guardrails`.

### 1.1 The `guardrails` job (the walls, in CI)

| Step | What it enforces |
|---|---|
| **Hook self-test** — `bash .claude/hooks/verify.sh` | The 8 assertions that prove `guard_fields.py` + `guard_infra.py` block/allow correctly, incl. from a subdirectory CWD (an ADR regression guard) |
| **No direct writes to guarded fields** — grep over `backend/*/src/main` | The guarded-write invariant for everything the hook doesn't see (humans, merges, generators); excludes the adjustment/kernel-guard paths |
| **Migrations are immutable** (PRs only) | Fails if a PR modifies/deletes an existing migration; computed vs. the merge-base with `fetch-depth: 0`; **fails closed** if it cannot evaluate (never a silent no-op) |

### 1.2 The build jobs

- **`backend`** — `./gradlew build` = compile + **unit + ArchUnit** (the per-module `*ArchitectureTest`
  and the `arch/` suite). This is the local `be:build` gate too.
- **`backend-integration`** — `./gradlew integrationTest` on a Docker runner (Testcontainers). This is the
  gate that catches real-DB bugs invisible to `be:build` (the ORM-mapping defect, §10.4).
- **`frontend`** — `npm ci` → lint → typecheck+build → unit (Vitest).
- **`e2e`** — Playwright (installs Chromium explicitly in CI; the devcontainer ships it).
- **`design-conformance`** — the product-directed look/feel walls (§05.9): retired colour families must
  not reappear; disallowed font weights are not permitted; no emoji in product UI. **A regression here is
  a real defect, not a nit.**

### 1.3 Test reports

`backend`, `backend-integration`, and `e2e` upload their reports as artifacts (7-day retention) even on
failure (`if: always()` / `if: failure()`), so a red run is diagnosable without re-running.

---

## 2. The merge gate (G4) in practice

A PR is auto-mergeable when it is **CI-green + Verifier-clean + Security-clean** (§04.3). "CI-green"
means every job above passed. Two operational cautions from `HANDOFF.md` §4:

1. **Verify checks yourself before merging.** The GitHub MCP `merge_pull_request` can merge past required
   checks (it bypasses branch protection). **Always confirm all check runs are green (get_check_runs);
   never merge a red or pending PR.**
2. **CI is the real integration gate.** Because local Docker egress can be blocked, some bugs only appear
   in `backend-integration`. Do not treat local `be:build` green as merge-ready when a schema/mapping
   change is in play.

---

## 3. Migration gating and serialization

Migrations are the highest-risk change class and are governed tightly (also §05.10, §12):

- **One migration per story**, flat sequential `V<n>__…`, **immutable once merged** (CI-enforced).
- **Serialized:** only **one migration-bearing story in flight at a time**, to avoid `Vn` collision. The
  number is the next free lane **at merge time** — rebase onto latest `main` and re-confirm before the PR.
- **`V1__baseline.sql`** establishes only the invariant spine; domain tables arrive one migration per
  story (§05.10, §07.2).
- **`guard_infra.py` blocks** `flyway migrate` / `gradlew flywayMigrate` from an agent session entirely —
  migrations are authored and reviewed, never run against a real DB by an agent.
- **Applying any migration to a real DB is always gated** (§04.2.2); on non-prod, Flyway runs
  automatically via GitOps; on prod, it fails closed until a human approves; staging rehearses migration +
  rollback.
- Expand-contract is required for anything live (`tech-lead.md`, `role-charters.md` §R7); rollback stays
  ≤ minutes.

Worked ledger of the discipline (`HANDOFF.md` §4): V1–V15 are merged; the example story shipped **zero migration**
(reusing columns V4 pre-created `NULL`); the next free lane must be re-confirmed at PR time because
parallel branches can each *plan* the same `Vn`.

---

## 4. Release management (D16)

- **Every prod-affecting change gets a change record**: type (standard/normal/emergency ·
  platform/content-pack/config/infra) · risk class · rollback plan · approver path. Nothing reaches prod
  without one — including config and content pack content.
- **A schema migration is never bundled invisibly inside a feature release** — it is always a named line
  item in the G6 package with its own rollback.
- **Rollback must be REAL** (rehearsed or trivially provable) before G6 — every deploy names its rollback
  command before it runs; images are promoted by tag so rollback is a re-point.
- **Content pack releases are a separate track** — fixture-suite green + maker-checker approvals → versioned
  publish → rollback = VersionSet re-point (rehearsed). Content pack content is decoupled from platform
  releases (config-not-code, §07.2).
- **Emergency path:** expedited record + sponsor ping + **mandatory retro** — never "we'll paper it
  later."

---

## 5. Observability wired at build time (SRE, D15)

Not an afterthought: a new module ships with RED metrics, trace spans on engine evaluations, and OCC feed
wiring (OperationalEvents on failure paths), reviewed at PR (`role-charters.md` §R11). OTel →
Prometheus/Loki/Tempo/Grafana. The audit-chain nightly verification and residency spot-checks are SRE
alarms; a failure in either is a **P1** with Security. SLOs (incl. the audit-chain no-budget invariant)
are watched with burn-rate alerting; budget exhaustion is a feature-freeze recommendation to the sponsor
(his call, SRE's data).

---

## 6. The daily-checkpoint and gate commands

Two repo commands operationalize the DevOps/PM cadence (`.claude/commands/`):

- **`/checkpoint`** — assembles the daily sponsor checkpoint from the board (Shipped / In-flight /
  Blocked / **Real-vs-stubbed** / Decisions needed), the burst-mode replacement for sprint ceremonies.
- **`/gate`** — assembles a G0–G8 gate package for a sponsor decision (§04.5).
- **`/story`** — runs one backlog story through the full agent pipeline (§01.2).

---

*Trailer.* Sources: `.github/workflows/ci.yml`, `docs/devops-cicd.md` (D14), `docs/release-change-mgmt.md`
(D16), `docs/sre-runbook.md` (D15), `.claude/hooks/*`, `.claude/commands/*`, `HANDOFF.md` §4/§8. Last
updated 2026-08-14 (v1.0).
