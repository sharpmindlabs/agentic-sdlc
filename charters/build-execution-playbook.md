# D21 — Build Execution Playbook: From Requirements to a Tested, Deployed Application
## An Agentic SDLC methodology charter (product-agnostic) — authored by Prabhu Balakrishnan (Principal Architect)

| | |
|---|---|
| **Document** | D21 — Build Execution Playbook (agent-operated SDLC, step by step) |
| **Owner role** | Program (PM) · executed by all roles |
| **Status** | Draft v1.0 — the operational companion to D20 Role Charters |
| **Date** | 2026-08-11 |
| **Prerequisite** | G1 design approved ✓ · G2 stack frozen ✓ · auto-vs-gated ratified ✓ · sponsor for all gates ✓ |

> **The one-line thesis.** Requirements are already executable specifications (FSD FR-IDs with acceptance
> criteria + D3b implementation detail). Agents turn each FR into code and tests; **hooks and CI turn the
> guardrails into walls**; humans decide at gates. Nothing here needs re-deriving — only executing.

---

## Phase A — Enablement (human, ~30–60 min, blocks everything)

**STEP 0. Provision access.**
| # | Action | Owner | Done when |
|---|---|---|---|
| 0.1 | Create GitHub org + the private product repo | Sponsor | Repo exists, default branch `main`, branch protection on |
| 0.2 | Grant Claude repo access (GitHub connector, or a machine user / fine-grained PAT with `repo` + `workflow`) | Sponsor | A test commit can be pushed from a Claude session |
| 0.3 | *(Deferred to Phase E)* Azure subscription + resource group + service principal | Sponsor | Only needed at first deploy — not to start building |
| 0.4 | Confirm availability for gate decisions during the burst (G3/G4-exceptions/G5/G6/G7) | Sponsor | Response window agreed (e.g. ≤ 2h during burst days) |

**Nothing else is required to begin.** Local Postgres/Kafka/Keycloak all run in Docker; no cloud needed
until deployment.

---

## Phase B — Build the agent factory (Claude, 1 session, ~1–2 h)

> **The bootstrapping step.** The first agents are *authored* by a normal Claude session from D20 —
> agents do not build themselves. After this phase, work is agent-executed.

**STEP 1. Scaffold the repo + agent infrastructure.**
```
<product-repo>/
├─ CLAUDE.md                      # auto-loaded project memory (see 1.1)
├─ .claude/
│  ├─ agents/                     # spawnable workers (see 1.2)
│  │  ├─ developer.md  test-engineer.md  verifier.md
│  │  ├─ tech-lead.md  business-analyst.md  ux-designer.md  security-reviewer.md
│  ├─ skills/roles/               # D20 charters as loadable skills (11)
│  ├─ commands/                   # /story, /gate-package, /checkpoint
│  └─ settings.json               # HOOKS = mechanized guardrails (see 1.3)
├─ docs/                          # the project docs, mirrored + versioned
├─ backend/ frontend/ content-packs/ infra/ e2e/
```

**1.1 `CLAUDE.md`** (every session auto-loads this): what the product is · where the doc set lives and
which doc is authoritative for what · the standing sponsor/design preferences (theme, type, brand, icon
policy, CTA completeness, IA principles) · the non-negotiable guardrails in 5 lines · the gate policy ·
"read the operating-model doc first".

**1.2 Agent definitions** — each ~40–80 lines of frontmatter + prompt, derived from its D20 charter:

| Agent | Tools granted | Never gets | Returns (structured) |
|---|---|---|---|
| `developer` | Read, Edit, Write, Bash(build/test), Grep, Glob | deploy, prod creds, cross-module write | files changed · tests added · stubs declared · docs updated |
| `test-engineer` | Read, Write(tests only), Bash(test runners) | src edit, deploy | suites run · pass/fail · coverage · flakes · verdict |
| `verifier` | Read, Grep, Glob, Bash(read-only) | **no write at all** | findings[] w/ severity + spec citation + repro |
| `tech-lead` | Read, Write(docs/ADRs), Grep | src edit, deploy | design verdict · ADR (if any) · required changes |
| `business-analyst` | Read, Write(docs, backlog) | src edit | DoR verdict · AC · traceability updates |
| `ux-designer` | Read, Write(frontend, design tokens) | backend, deploy | components/screens · a11y result · token deltas |
| `security-reviewer` | Read, Grep, Bash(scanners) | **no write** | findings w/ severity · fix proposal · G5 input |

**1.3 Hooks = the guardrails that actually hold** (`.claude/settings.json`):
- `PreToolUse(Edit|Write)` → **block** any diff assigning `guarded_pct` / `allocation_pct` / decided
  monetary fields outside `AdjustmentService` (regex + path allow-list). *(D20 developer guardrail, mechanized.)*
- `PreToolUse(Edit|Write)` → **block** writes outside the agent's assigned module path.
- `PreToolUse(Bash)` → **block** `kubectl`, `tofu apply`, `flyway migrate` against non-local targets.
- `PostToolUse(Edit)` → warn if a new mutating endpoint/service lacks an audit-event emission.
- `Stop` → refuse completion if the agent declared no tests for a code change.
> Prompts express intent; hooks enforce it. Every "NEVER" in D20 that can be pattern-matched moves here.

**1.4 Verify the factory** (do not skip): spawn `verifier` on a deliberately bad diff (a direct
`guarded_pct` write) → the hook must block it, and the agent must report it. **Green = the factory works.**

**Commit:** `chore: agent factory + documentation baseline`.

---

## Phase C — Walking skeleton (agents, ~day 1)

**STEP 2. Local runtime + module skeleton.**
- `docker-compose.dev.yml`: Postgres 16 + pgvector · Kafka + Kafka Connect · Redis · Keycloak ·
  Temporal · OpenSearch · MinIO (Blob stand-in) · Mailhog.
- Gradle multi-module per D3b §1 (convention plugins, `shared-kernel`, one module per SAD §1.2 row).
- `shared-kernel`: TenantContext, ids (uuid v7), Money, error model (RFC 9457), event envelope,
  **AdjustmentService SPI**, visibility-Specification interface.
- Flyway baseline: `tenant`, `user`, `principal`, `event` (hash-chained, append-only) + the **RLS policy
  template** + the `afterMigrate` RLS-coverage validator.
- ArchUnit tests: no cross-module imports, no cross-schema SQL.
- CI (GitHub Actions): build → unit → arch → integration (Testcontainers) → SAST → dep-scan.

**Exit gate (self-verifying):** `docker compose up && ./gradlew build` green, RLS validator passes,
ArchUnit passes, CI green on a PR. *This is infrastructure thread-zero.*

**STEP 3. Backlog generation.**
- `business-analyst` agent reads the FSD module set + D3b §13 order → emits `backlog.yaml`:
  `id · FR trace · title · acceptance criteria · test approach · module · depends_on · size`.
- `product-manager` (main session) orders it: skeleton-dependency → sponsor value → risk burn-down.
- Push to Jira when connected; the YAML is source of truth until then.
- **HUMAN GATE G3:** you approve Release-1 scope (what's in, what's explicitly stubbed).

---

## Phase D — The build loop (agents, days 1–4)

**STEP 4. Run every story through this pipeline.** (Stories run *in parallel*, each in its own git
worktree; only the merge order respects dependencies.)

```
story → [BA: DoR check] → [Tech Lead: design check] → [Developer: implement + unit tests (worktree)]
      → [Test Engineer: integration/contract suites] → [Verifier: adversarial review vs spec+guardrails]
      → main session: PR + CI → G4 (auto-merge if low-risk per policy, else the sponsor) → merged
```
- **Bounce rules:** DoR fail → back to BA. Design violation → back to Tech Lead. Verifier finding of
  severity S1/S2 → back to Developer with the citation. Nothing merges on a verifier S1.
- **Parallel width:** start at 3–4 concurrent stories; raise only if merge conflicts stay near zero.
- **Daily checkpoint** (PM → you): Shipped / In-flight / Blocked / **Real-vs-stubbed table** / decisions needed.

**STEP 5. Build in walking-skeleton order — each numbered slice ends demo-able.** Sequence the slices so
that the earliest one proves the platform's core value end-to-end (the "proof point"), and each later
slice is a dependency-first increment on top of it.

> **Example (from a product instance).** A slice order that put tenancy/identity first, then a
> content-driven eligibility + calculation engine (the **proof point: a decision computes end-to-end with
> full provenance**), then the case/record mechanics and guarded adjustments, then document rendering +
> snapshot/finalize, then ingestion/notifications/task playbooks, then the AI scaffold + engines, then a
> second domain line, and finally the licensing/admin/portals + the config-not-code fan-out proof. The
> *ordering discipline* (dependency-first, each slice demo-able, an early proof point) is the method; the
> specific slices are the instance.

**STEP 6. UI track (parallel from the first UI-bearing slice).**
- `ux-designer` agent: design tokens from the design system (theme, canvas, type scale), a component
  library, then screens following the agreed information architecture (grouped nav, cross-cutting queues
  carrying the product's standard sort/filter columns).
- The prototypes/design references are the visual contract — divergence is a defect.

---

## Phase E — Test, verify, deploy

**STEP 7. Conformance & fixtures (continuous, gates the release).**
| Suite | What it proves | Blocks |
|---|---|---|
| Golden fixtures per content pack (F1–F6) | eligibility verdicts, calc numbers, scenarios, effective-date boundaries, the allocation step incl. infeasible cases | content pack publish |
| Access-matrix conformance (14 profiles × actions) | capability model correct | release |
| Visibility axes + OLS/FLS layering | no data leakage across role/territory/account | release |
| Guarded-write, all 4 channels (manual/AI/bulk/ingest) | the invariant holds everywhere | release |
| Residency fail-closed | no cross-cell processing | release |
| Reproducibility | snapshot re-run value-identical; PDF byte-identical | release |
| k6 vs NFR-2/3 · axe (both themes) | performance + a11y | release |

**HUMAN GATE G5** — `security-reviewer` assembles scans + threat deltas + open risks → you accept or block.

**STEP 8. Deploy.**
1. `infra/` OpenTofu: `controlplane` + `cell` modules (AKS, Postgres HA, Kafka, Redis, OpenSearch,
   Temporal, Keycloak, Vault, APISIX) — **US cell only** for v1.
2. Argo CD app-of-apps; Kustomize overlays per env; Unleash flags; APISIX canary.
3. Promote: dev → test → staging (agent-autonomous, per policy).
4. **HUMAN GATE G6 (CAB):** release package = contents traced to stories, migrations named, rollback
   rehearsed, blast radius, comms → you approve the window.
5. **HUMAN GATE G7:** go/no-go at deploy; health gates verified; auto-rollback armed.
6. Post-release: smoke suite + 24 h SLO burn watch (SRE), change record closed (RM).

**STEP 9. Operate.**
- OCC live in-product; DCC live for engineering (version matrix, JIT access, no standing prod creds).
- SLO reports weekly; incidents → runbooks → G8 postmortems with tracked actions.
- **Content pack fan-out** becomes the ongoing factory: clone template → AI-assisted draft from the
  source authority → specialist review → fixtures → maker-checker publish → **zero spine code change**
  (NFR-12 proof).

---

## What this needs from you vs. what runs without you

| Needs the sponsor | Runs autonomously |
|---|---|
| Step 0 provisioning; Azure at Phase E | Repo scaffold, agent factory, hooks |
| G3 Release-1 scope | Backlog generation, story pipeline, tests |
| G4 exceptions (high-risk PRs) | Low-risk PR merges under the ratified policy |
| G5 risk acceptance | Scans, conformance suites, fixture regimes |
| G6/G7 deploy approval | dev/test/staging promotion, IaC authoring |
| G8 postmortem sign-off | Telemetry, dashboards, runbook execution |
| Policy answers (RAID D-1, D-4, D-6, D-7, D-8) | Everything not blocked by those |

## Honest expectations for a time-boxed first-release burst (sponsor-accepted)
Achievable in a short burst: **every module present, wired, demo-able** at functional-baseline depth; the
early slices solid; the later slices present but thinner; content-pack coverage limited to a first tranche
plus a skeleton of the next. **Not** achievable in that window: production hardening (full perf tuning,
complete conformance matrix, multi-cell), the long tail of remaining content packs (authoring volume, not
engineering), and penetration testing. Each day's checkpoint states real-vs-stubbed explicitly — that
honesty is the control.

## Step 1 starts the moment the repo exists.
