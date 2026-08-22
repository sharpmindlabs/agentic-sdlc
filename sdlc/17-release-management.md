# 17 — Release Management

> Part of the ASDLC KB — the first of the **Operations, Support & Release** sections (§17–§22). How a
> merged change becomes a running production release under Agent-First development: semantic versioning,
> release trains, the artifact → Dev → Stage → Prod promotion chain, the **gated** production deploy,
> Flyway migration coordination, release notes, feature flags, and rollback / roll-forward. Normative
> sources: `docs/release-change-mgmt.md` (D16), `docs/devops-cicd.md` (D14), `docs/sre-runbook.md` (D15),
> the DevOps 3-env story **the environments story**, `.claude/hooks/guard_infra.py`. Builds on §08 (environments), §11
> (CI/CD), §04 (gates).

---

## 1. What release management is in ASDLC

Merging a PR is **not** releasing. §11/§04 end at the merge gate (G4); this section starts there and
carries a change all the way to production. The dividing principle is the same one that governs the whole
method (§00, §04): **agents prepare and execute everything reversible; a named human (the sponsor) decides
every irreversible, prod-touching step.** Release management is where that line is at its sharpest,
because "deploy to production" is the canonical irreversible act.

Claude carries the **Release / Change Manager** charter (R10, today held by the Orchestrator — §02.3.1)
and does the assembly, rehearsal, promotion, note-writing, and health-watching. The human gives the go.

> **The build → release altitude shift.** The per-story pipeline (§01.2) produces *merged, verified
> commits on `main`*. Release management bundles some set of those commits into a *versioned, promoted,
> health-verified deployment*. Many merges → one release.

---

## 2. Semantic versioning

Per D16 §2.1 and the frozen stack (an ADR), versioning is **semantic** — `MAJOR.MINOR.PATCH` — applied
per artifact class:

| Artifact | Versioning scheme | Breaking-change rule |
|---|---|---|
| **Platform deployable** (the modular monolith + `web`) | `MAJOR.MINOR.PATCH` semver on a `release/vX.Y.Z` tag | MAJOR on an incompatible platform/API contract change |
| **Module schema** | Ordered Flyway migrations `V<n>__…` (§05.10, §11.3) | Expand-contract; never a rewrite of a merged migration |
| **HTTP API** | Path-versioned `/api/v1/…` (D3b §6) | Breaking API change ⇒ new path version **+ deprecation window** (§8) |
| **Content pack content / VersionSet** | Its **own** version line, independent of platform semver (§07.2, config-not-code) | Effective-dated; a new VersionSet resolves only for the `as_of` periods it declares — never mutates a filed claim |
| **ADR** | Immutable once `Accepted`; superseded, never edited (§01.4.1) | A reversal is a new superseding ADR |
| **This KB** | `MAJOR.MINOR` (§16) | MAJOR reshapes the method; MINOR is additive |

The load-bearing consequence: **content pack versions and platform versions are decoupled.** A
jurisdiction's statutory-rate change ships as an effective-dated Parameter edit on its own content pack
cadence (§07.2) — it never forces a platform release, and a platform release never carries a content pack
publish (D16 §2.3).

---

## 3. Release trains and cadence

D16 §2.2 proposes the cadence (the exact interval is a sponsor open-item, operating-model §9). The shape:

- **Minor train — fortnightly**, cut from trunk at sprint end (G3 cadence). The train departs on schedule;
  a feature not merged in time waits for the next train — **no holding the train** for a straggler.
- **Patch — as needed**, riding the normal G6/G7 path.
- **Freeze windows** — statutory/business filing peaks per cell (e.g. regulatory filing deadlines) freeze
  tenant-impacting releases for that cell; standard changes and the emergency path remain available.
- **Content pack content** rides its **own** gate chain (maker-checker + fixture gate + G6/G7), never the
  platform train (§07.2, D16 §2.3).

**Burst-mode reality (a first release).** During a first-release burst, cadence compresses: the
train is effectively "assemble a release when a coherent scope is merged and green," the daily checkpoint
(§14) replaces sprint ceremonies, and the gate model is unchanged (§01.3). Trains are the steady-state
shape the method grows into; the gates are constant either way.

---

## 4. The promotion chain (artifact → Dev → Stage → Prod)

Environments are standardized as **Dev / Stage / Prod** per regional cell (sponsor directive; §08.1); the
CI "test" tier is an ephemeral runner concern, not a standing environment. The cardinal rule
(§08.3, D16 §6): **images are built once and promoted by tag reference only — never rebuilt per
environment.** What was tested is exactly what ships; signatures are verified at admission in every
cluster.

```mermaid
flowchart LR
  subgraph BUILD["Build once"]
    PR["PR merged to main<br/>(G4, §04.3)"] --> IMG["CI builds signed image<br/>+ release/vX.Y.Z tag"]
  end
  IMG -->|"Argo auto-sync"| DEV["Dev<br/>(AKS dev-us)<br/>Flyway auto-migrate"]
  DEV -->|"nightly suites green"| STG["Stage<br/>(AKS staging-us)<br/>prod-shaped rehearsal"]
  STG -->|"k6 · ZAP · migration+rollback rehearsal"| G5{"G5<br/>Security<br/>sign-off"}
  G5 -->|"clean / risk accepted"| G6{"G6<br/>Release CAB<br/>window approved"}
  G6 --> PRODPR["prod overlay PR<br/>(tag repoint)"]
  PRODPR --> G7{"G7<br/>Prod deploy<br/>final go (human)"}
  G7 -->|"Argo MANUAL sync"| PROD["Prod<br/>(AKS prod-us)<br/>Flyway fail-closed"]
  PROD --> WATCH["Canary 5→25→50→100%<br/>SLO watch 60 min"]

  classDef gate fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  classDef human fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class G5,G6 gate;
  class G7 human;
```

| Hop | Trigger | Autonomy | Gate |
|---|---|---|---|
| merge → **Dev** | Argo CD **auto-sync** on merge to `main` | Autonomous (auto-merge policy) | G4 |
| Dev → **Stage** | Auto-sync from `release/vX.Y.Z` tag; nightly full suites | Autonomous | — |
| Stage rehearsal | k6 load · ZAP full · **migration + rollback rehearsal** on prod-shaped restore | Autonomous | feeds G5/G6 |
| Stage → **Prod** | `workflow_dispatch` + GitHub Environment required reviewer + **Argo manual sync** | **Human** | **G6 → G7** |
| apply migration to **real DB** | separate gated step, distinct from deploy | **Human** | **always gated** |

The lower tiers (Dev, Stage) promote autonomously under the ratified policy; **Prod is manual and gated**,
expressed in the delivery machinery itself, not merely in a runbook (§08.3).

---

## 5. The promotion sequence (who does what across CI/CD, Argo CD, and the human)

```mermaid
sequenceDiagram
    autonumber
    participant RM as Release Mgr<br/>(Orchestrator)
    participant CI as GitHub Actions CI
    participant GHE as GitHub Environment<br/>(prod, required reviewer)
    participant Argo as Argo CD
    participant Human as the sponsor
    participant Prod as Prod cell (AKS prod-us)

    RM->>CI: cut release/vX.Y.Z tag from green main
    CI->>CI: build + sign image once; run full suite
    CI-->>Argo: publish tag → Stage overlay
    Argo->>Argo: auto-sync Stage; Flyway auto-migrate
    RM->>RM: rehearse migration + rollback on Stage (prod-shaped restore)
    RM->>Human: assemble G6 package (scope · risk · blast radius · rollback · SLO budget)
    Human-->>RM: G6 approve window (or reject / conditions)
    RM->>GHE: open prod overlay PR (tag repoint) · trigger workflow_dispatch
    Note over GHE,Human: guard_infra.py blocks any agent argocd/kubectl/helm to a real cluster
    GHE->>Human: deploy job PAUSES for required-reviewer approval (G7)
    Human-->>GHE: G7 final go
    GHE->>Argo: approved → Argo MANUAL sync of prod overlay
    Argo->>Prod: apply tag; (migration = separate gated go)
    Prod-->>RM: health/readiness signals
    RM->>Prod: canary 5→25→50→100% (APISIX), abort armed
    RM->>Human: post-deploy verification: SLO steady 60 min, audit-chain job green
    RM->>RM: close change record; publish release notes; update HANDOFF/Jira
```

The two human interactions — **G6 window approval** and the **G7 required-reviewer go** — are the whole
HITL surface of a release. Everything else (tag, build, rehearse, assemble, canary, watch, note-write) is
agent work. Note step 10: even if an agent *tried* to sync prod directly, `guard_infra.py` refuses
`argocd app sync`, `kubectl` against a cluster, `helm upgrade`, and `tofu apply` from an agent session
(§04.2.3) — the gate is a wall, not a sign.

---

## 6. The gated production deploy (three independent locks)

Prod deploy is protected by **three independent mechanisms that must all clear**, mirroring the
defence-in-depth pattern of the guarded-write invariant (§05.1):

1. **`workflow_dispatch`-only** — prod promotion never triggers on a push; it must be deliberately
   invoked.
2. **GitHub Environment required reviewers** — the deploy job *pauses* until a named human (the sponsor)
   approves in the GitHub UI. This is the G7 gate expressed as CI machinery (§08.3).
3. **Argo CD manual sync** — the prod overlay's sync policy is manual, not auto; the cluster does not
   converge to the new tag until a human syncs.

And underneath all three, the agent-side wall: **`guard_infra.py` blocks the crossing commands entirely**
(exit 2) so an agent session cannot even attempt an alternate route (§04.2.3). Agents *author* the prod
overlay PR and the workflow; they never *apply* it.

> **Why triple-locked.** A prod deploy is irreversible in the sense that matters: tenants see it, and a
> tax filing computed under it is a real filing. "AI proposes, human disposes" is not negotiable here.
> When unsure, it is gated (§04.1).

---

## 7. Migration release coordination (Flyway, per-env, prod fail-closed)

Schema migrations are the highest-risk change class (§05.10, §11.3) and get their own coordination inside
a release:

- **Never bundled invisibly.** A migration is **always a named line item** in the G6 package with its own
  rollback plan — never smuggled inside a feature deploy (D16 §3, §11.4).
- **Expand-contract is mandatory for anything live** (D16 §5.4). **Expand** (additive: nullable columns,
  new tables/indexes, dual-write/backfill) rides the release; app version N and N−1 must both run against
  the expanded schema — *verified on Stage by running N−1 against the migrated schema*. **Contract**
  (drop/rename/constrain) ships in a **later** release, after no rollback target needs the old shape.
  Consequence: **app rollback never requires a schema downgrade.**
- **Per-environment execution:**

```mermaid
flowchart TD
  M["Migration V&lt;n&gt; merged in a story PR"] --> DEV["Dev: Flyway auto-migrate<br/>(GitOps sync)"]
  DEV --> STG["Stage: Flyway auto-migrate<br/>+ REHEARSE rollback on prod-shaped restore"]
  STG --> Q{"Rehearsal clean?<br/>expand-contract verified?"}
  Q -->|no| FIX["bounce → Developer / Tech Lead"]
  Q -->|yes| G6["Named in G6 package w/ rollback"]
  G6 --> GATE{"Apply to real prod DB<br/>ALWAYS GATED (human)"}
  GATE -->|"the sponsor go"| PROD["Prod: Flyway runs expand phase"]
  GATE -->|"no go"| HOLD["fails closed — no migration runs"]
  PROD --> CONTRACT["Contract phase → its own future change"]

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class GATE gate;
```

- **Prod fails closed.** On Dev/Stage, Flyway runs automatically via GitOps. **On prod, migrations do not
  run until a human approves** — and *merging a migration PR never runs it against a real DB* (§04.2.2,
  §08.4). `guard_infra.py` blocks `flyway migrate` / `gradlew flywayMigrate` from agent sessions entirely.
- **Serialized:** only one migration-bearing story in flight at a time; the `V<n>` lane is the next free
  number **at merge time** — rebase and re-confirm (§05.10, §11.3, §12.5).

> **Example (from a product instance).** A worked migration ledger: a run of sequential `Vn` migrations
> merged, and one story shipped **zero migration** by reusing columns an earlier migration had pre-created
> `NULL` — the cheapest possible schema change is *no* schema change.

---

## 8. Release notes, changelog, and communication

- **Release notes are generated, then human-reviewed** (D16 §8). The Release-Manager role builds them
  from merged PRs + the traceability matrix — conventional PR titles map to categorized notes (features /
  fixes / security / breaking+deprecations) — reviewed at G6, published to **GitHub Releases + Confluence**.
- **Changelog by construction.** Because every commit carries its Jira key (§12) and every PR its
  category, the changelog is assembled from the trail, not hand-curated. Traceability (release ↔ stories ↔
  FRs) is a G6 entry criterion.
- **Tenant notification for user-visible changes** goes through **the platform's own notification module**
  — a release-announcement `MessageTemplate` targeted by tenant/cohort, honoring
  the cohort plan (§9) so a tenant is told when *they* get the feature, not when the code deploys.
- **Deprecations** are announced one MINOR ahead with `Deprecation`/`Sunset` headers and release-note
  entries (D16 §8).

---

## 9. Feature flags (deploy ≠ release)

Progressive delivery decouples *code reaching pods* from *a feature reaching tenants* (D16 §6.2):

- Every risky feature ships behind an **Unleash flag keyed by tenant entitlement** (D3b §12), default
  **OFF**.
- Rollout advances by cohort: **internal/demo → design-partner → general population**, per cell.
- **Flags are temporary.** Removal is a standard change tracked *at creation* with an expiry date, so flag
  debt does not accumulate.
- The kill-switch is the **first and cheapest** rollback lever (§10) — disabling a flag is seconds and
  needs no deploy.

```mermaid
flowchart LR
  DEPLOY["Code at 100% of pods<br/>(canary complete)"] -.decoupled.- FLAG
  FLAG["Unleash flag<br/>default OFF"] --> C1["internal / demo tenants"]
  C1 --> C2["design-partner tenants"]
  C2 --> C3["general population"]
  FLAG -->|"incident"| KILL["kill-switch = OFF<br/>(seconds, no deploy)"]
```

---

## 10. Rollback and roll-forward (ordered levers, cheapest first)

From D16 §5 — **rollback must be REAL** (rehearsed or trivially provable) before G6; every deploy names
its rollback command *before* it runs. The ordered levers:

| # | Lever | Mechanism | Reversal time |
|---|---|---|---|
| 1 | **Flag kill-switch** (Unleash) | disable the feature flag | seconds, no deploy |
| 2 | **Canary retract** (APISIX) | shift traffic back to previous version (both still running) | seconds–minutes |
| 3 | **Argo CD revert** (GitOps) | revert the env commit / sync to previous revision; images retained in ACR | minutes |
| 4 | **DB expand-contract** | app rollback needs **no** schema downgrade because N−1 runs on the expanded schema (§7) | n/a — designed in |
| 5 | **Content pack VersionSet repoint** | activation is a pointer, not a data migration; repoint restores prior rule behaviour; filed claims stay pinned | immediate for new resolutions |
| 6 | **Roll-forward** | when rollback is impossible/worse (data already transformed): emergency-path fix (§18.7) with full record discipline | as fast as an expedited change |

```mermaid
flowchart TD
  ALERT["Post-deploy alert / bad canary"] --> Q1{"Feature-flagged?"}
  Q1 -->|yes| KILL["Kill-switch OFF"] --> OK["Impact stopped"]
  Q1 -->|no| Q2{"Canary still splitting?"}
  Q2 -->|yes| RETRACT["APISIX retract to 0%"] --> OK
  Q2 -->|no| Q3{"App-level regression?"}
  Q3 -->|yes| REVERT["Argo revert to prev revision"] --> OK
  Q3 -->|"data already transformed"| RF["Roll-forward:<br/>expedited fix (§18.7)"] --> GATE{"Human go<br/>(G7 expedited)"}
  GATE --> OK
  OK --> PM["→ postmortem if P1/P2 (§20)"]

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class GATE gate;
```

The whole ladder is "prefer the most reversible lever that stops the impact." Levers 1–3 are agent-
executable *on non-prod*; on prod, any of them that mutates the running system is a gated (usually
expedited-emergency) action — the human still gives the go, but on a compressed proposal (§18.7).

---

## 11. RACI — release management

Columns: Orchestrator/Release-Mgr (Orch) · DevOps (DevOps, today carried by Orch) · Tech Lead (TL) ·
Test Engineer (Test) · Security Reviewer (Sec) · SRE (SRE, today carried by Orch) · Human sponsor (Human).

| Activity | Orch | DevOps | TL | Test | Sec | SRE | Human |
|---|---|---|---|---|---|---|---|
| Cut release tag / assemble train | **R/A** | R | C | C | C | C | I |
| Build-once signed image + promote by tag | R | **R/A** | I | I | C | I | I |
| Auto-sync Dev / Stage (GitOps) | R | **R/A** | I | I | I | C | I |
| Stage rehearsal (k6 · ZAP · migration+rollback) | R | R | C | **R** | C | C | I |
| Author release notes / changelog | **R/A** | I | C | I | C | I | C |
| Assemble G6 release/CAB package | **R** | C | C | C | C | C | **A** |
| G5 security sign-off (if in scope) | R | | C | C | **R** | | **A** |
| **G6 release window approval** | R | C | C | C | C | C | **A** |
| **G7 production deploy — final go** | R(prep) | R(prep) | C | | C | C | **A** |
| **Apply migration to real (prod) DB** | R(prep) | R(prep) | R(design) | | | | **A** |
| Canary + post-deploy SLO watch | R | R | C | R | C | **R** | I |
| Feature-flag cohort rollout | **R/A** | R | I | I | C | C | I |
| Rollback (levers 1–3) execution on prod | R(prep) | R(prep) | C | | C | R | **A** |
| Close change record + traceability | **R/A** | C | C | I | C | C | I |

Exactly one **A** per row; the sponsor is **A** on every gated, prod-touching row (§03 rule 1). DevOps and
SRE columns are shown distinctly because they are distinct charters (R7, R11) even though the Orchestrator
carries both today (§02.1) until the operation scales.

---

## 12. Honest state (real vs. aspirational)

Per honesty-over-optics (§00.7), what is real vs. planned at authoring:

- **Real today:** the CI build (`ci.yml`), the guardrail walls, `guard_infra.py` blocking prod-mutating
  commands, the auto-merge policy, migration immutability/serialization, expand-contract discipline in
  design, the change-taxonomy and gate model as ratified artifacts.
- **Aspirational / not-yet-built at authoring:** the multi-cell Argo CD app-of-apps at fleet scale, the
  fortnightly train cadence (a first release is a burst), APISIX canary automation wired end-to-end, and a
  Temporal `ContentPackPublish` orchestration. These are **designed** (D14/D16/D3b) and standardized here so the method
  is ready when they land — this section is the durable reference, not a claim that all of it runs today.

---

*Trailer.* Sources: `docs/release-change-mgmt.md` (D16) §1–§9, `docs/devops-cicd.md` (D14), `docs/sre-
runbook.md` (D15) §1/§5, `docs/sad-nfr.md` §3, the architecture ADRs, `.claude/hooks/guard_infra.py`,
`.github/workflows/ci.yml`, the DevOps 3-env work, `HANDOFF.md` §1/§4. Worked migration ledger and a
zero-migration story drawn from a product instance. Diagrams: 5 (2 flowchart, 1 sequence, 2 flowchart).
Last authored 2026-08-14 (v1.1 / Agent-First Development).
