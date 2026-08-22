# 18 — Change Management

> Part of the ASDLC KB — Operations, Support & Release (§17–§22). The discipline that governs **every
> prod-affecting change** — its taxonomy, its request → assessment → approval → implement → verify → close
> lifecycle, the ADR as the architectural change-control record, the human-gate list as the change-
> authority matrix, the emergency/expedited path, and how config-not-code + effective-dating reshape what
> "a change" even is. Normative sources: `docs/release-change-mgmt.md` (D16) §1/§7/§9, `CLAUDE.md` §5,
> `docs/program-operating-model.md` §3–§4, `docs/adr-log.md`. Builds on §04 (gates), §17 (release).

---

## 1. What change management is in ASDLC

Release management (§17) is *how* a change reaches prod; change management is *whether it may, who
decides, and how it is recorded.* The two are joined at G6. The governing principle is unchanged from
§00/§04: **agents propose and execute reversible change autonomously; the sponsor authorizes every
irreversible or high-consequence change.** What this section adds is the **taxonomy** that decides which
bucket a change falls in, and the **records** that make every change auditable — the program applies to
*itself* the same audit discipline it enforces on tenant data (§05.6, D16 §7).

> **Every change produces a change record** (§7) — standard changes get an auto-generated one; the
> difference between classes is *approval*, not *logging*. Nothing reaches prod, including config and
> content pack content, without one (D16 §1).

---

## 2. The change taxonomy

Three classes, mapped onto the operating-model auto-vs-gated ground rule (D16 §1). The taxonomy is itself
a human-ratified artifact (operating-model §4/§9).

| Class | Definition | Approval path | Concrete examples (this platform) |
|---|---|---|---|
| **Standard** (pre-approved, auto) | Low-risk, reversible, repeatable, under a ratified pattern; logged, never silent | None per instance; the *pattern* was ratified once | Doc updates · non-prod CI changes · Dev/Stage deploys via pipeline · low-risk PR merges under the G4 auto-merge policy · dependency patch bumps passing all scans · Grafana dashboard/alert-rule PRs · Unleash flag changes in non-prod · scaling within pre-approved HPA bounds |
| **Normal** (gated) | Prod-affecting, planned; needs G6 (CAB) + G7 (deploy go), plus G5 if security-relevant | **G6 → G7** (+ G5) | Any prod deploy · **schema migration** (Flyway) · **content pack publish to prod** · Keycloak realm/IdP config · APISIX routing/WAF rule in prod · enabling a prod feature flag · new cell stamping · entitlement/licensing master change · retention/deletion policy change |
| **Emergency** | Restores service or closes an active security hole; cannot wait for a window | **G7 expedited** (§6), post-hoc G6 review; G8 if incident-linked | Rollback of a failed release · hotfix for a P1/P2 · cert rotation at imminent expiry · blocking an exploited endpoint at APISIX · Vault credential revocation |

And overlaid on all three, the **always-gated-regardless-of-size** items — the irreversible/high-
consequence list from `CLAUDE.md` §5 (§4 below). A "tiny" prod change is still a prod change.

```mermaid
flowchart TD
  CR["Change proposed"] --> Q1{"Prod-affecting?"}
  Q1 -->|no| STD["STANDARD<br/>auto under ratified pattern<br/>auto change record"]
  Q1 -->|yes| Q2{"Restores service /<br/>closes active security hole?<br/>can't wait for a window?"}
  Q2 -->|yes| EMG["EMERGENCY<br/>G7 expedited (§6)<br/>post-hoc G6 + G8 if incident"]
  Q2 -->|no| Q3{"On the always-gated list?<br/>(CLAUDE.md §5)"}
  Q3 -->|yes| NORM["NORMAL — human-gated<br/>G6 → G7 (+ G5)"]
  Q3 -->|no| Q4{"Reversible &amp; low-risk<br/>under a ratified pattern?"}
  Q4 -->|yes| STD
  Q4 -->|"unsure"| NORM
  STD --> REC["Change record (all classes)"]
  NORM --> REC
  EMG --> REC

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class NORM,EMG gate;
```

Note the tie-breaker baked into the flow: an **unsure** classification routes to **Normal (gated)** — the
"when unsure, treat as gated" rule (§04.1) is a branch in the decision tree, not a footnote.

---

## 3. The change lifecycle (request → assessment → approval → implement → verify → close)

Every normal change moves through the same five stations. Standard changes traverse the same stations but
auto-satisfy the approval station; emergency changes compress it (§6).

```mermaid
flowchart LR
  A["1. REQUEST<br/>CR raised: what · why · scope"] --> B["2. ASSESS<br/>class · risk · blast radius<br/>rollback · migration plan · SLO budget"]
  B --> C{"3. APPROVE<br/>G6 window (+G5 if security)"}
  C -->|reject / conditions| B
  C -->|approve| D["4. IMPLEMENT<br/>G7 go → build-once promote<br/>canary · flags · migration expand"]
  D --> E["5. VERIFY<br/>health · SLO steady 60m<br/>audit-chain job green"]
  E --> F{"Healthy?"}
  F -->|no| RB["Rollback (§17.10)<br/>→ emergency review"]
  F -->|yes| G["6. CLOSE<br/>record outcome · release notes<br/>traceability · HANDOFF/Jira"]
  RB --> G

  classDef gate fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  class C,D gate;
```

The **assessment** station (2) is the heart of it — it is the G6 package from D16 §3: scope traced to
stories/FRs, change-class per item, aggregate risk, blast radius (cells/tenants/modules), rollback plan
per item (with any non-rollbackable item's roll-forward called out), migration plan with expand-contract
phase declared and rehearsed, and current SLO error-budget state (a budget-exhausted cell takes fixes
only — §19.3).

---

## 4. The change-authority matrix (CLAUDE.md §5 as the decision rule)

The autonomy line — who may authorize what — is not a soft convention; it is the `CLAUDE.md` §5 gate list,
mechanized by `guard_infra.py` (§04.2.3). Read this table as the authority matrix for change:

| Change | Autonomous (agent, under policy) | **Always human-gated (the sponsor)** | Enforcement |
|---|---|---|---|
| Docs / KB update | ✔ | | — |
| Non-prod CI / Dev-Stage deploy | ✔ (GitOps auto-sync) | | — |
| Low-risk PR merge | ✔ (auto-merge policy) | | G4 policy |
| Dependency patch (scans clean) | ✔ (standard change) | | CI scans |
| **Production deploy** | | **✔** | `guard_infra.py` blocks `argocd/kubectl/helm`; GitHub Env reviewer; Argo manual sync |
| **Production schema migration** | | **✔** | `guard_infra.py` blocks `flyway migrate`; prod fails closed |
| **Apply any migration to a real DB** | | **✔** | separate gated step; merging the PR never runs it |
| **Security-risk acceptance** | | **✔** (Security *recommends*; only the human accepts) | G5; §02.7 |
| **Scope change** | | **✔** (routes PM → sponsor, G0 re-entry) | §04.7 anti-pattern |
| **Content pack publish to prod** | | **✔** | maker-checker + fixture gate + G6/G7 |
| **ADR ratification** (`Proposed → Accepted`) | | **✔** (design commitment is the human's) | §01.4.1 |

This is the same list §04.2.2 memorizes, viewed through the change lens. The mechanization matters: an
agent cannot *accidentally* author an ungated prod change, because the command that would do it is blocked
at the tool boundary (exit 2). A blocked command is a **signal to prepare a gate package**, never an
obstacle to route around (§04.7).

---

## 5. The ADR as the architectural change-control record

Architecture changes have their own change-control instrument: the **Architecture Decision Record**
(`docs/adr-log.md`, D4). An ADR *is* the change record for a design decision.

- **Authored `Proposed`** by the Tech Lead when a story involves a significant or hard-to-reverse choice
  (§02.2). Authoring a `Proposed` ADR is **autonomous** (§04.2.1).
- **Ratified `Proposed → Accepted`** by the sponsor at the story's G-gate — that transition **is a HITL
  decision**, a design commitment made by the human (§01.4.1, §04.2.2). This is the ADR's approval station.
- **Immutable once `Accepted`** — a reversal is a **new superseding ADR**, never an edit (§00.6). The chain
  of ADRs is itself append-only, exactly like the audit chain (§05.6): *a decision record you can quietly
  rewrite is not a decision record.*
- **Every architectural change references its ADR** (D16 §7); no architectural change ships without one.

```mermaid
stateDiagram-v2
  [*] --> Proposed: Tech Lead authors<br/>(autonomous, §04.2.1)
  Proposed --> Accepted: Sponsor ratifies at G-gate<br/>(HITL decision)
  Proposed --> Rejected: Sponsor declines
  Accepted --> Superseded: new ADR reverses it<br/>(never an edit)
  Superseded --> [*]
  Rejected --> [*]
  Accepted --> [*]
```

Worked examples: one ADR `Accepted`; another ADR (the example story's outcome-capture design) sat
`Proposed` pending the sponsor’s ratification at its G-gate — the design was the agent's proposal,
the commitment the human's.

---

## 6. The emergency / expedited change path

For change class **Emergency** (§2) — restoring service or closing an active security exposure — the
lifecycle compresses but **no discipline is dropped** (D16 §9):

```mermaid
sequenceDiagram
    autonumber
    participant SRE as SRE / on-call<br/>(Orchestrator)
    participant Sec as Security Reviewer
    participant Human as the sponsor
    participant Prod as Prod cell

    Note over SRE: live P1/P2 incident (§20) or active exploit
    SRE->>SRE: prepare COMPRESSED proposal:<br/>what · why now · blast radius · rollback · evidence
    alt security-relevant
        SRE->>Sec: consult in-line (risk assessment)
        Sec-->>SRE: recommendation (never accepts risk itself)
    end
    SRE->>Human: G7 EXPEDITED — compressed proposal, no CAB window
    Human-->>SRE: go (verbal/chat permitted, captured VERBATIM in record)
    SRE->>Prod: smallest viable change — prefer levers:<br/>kill-switch → retract → revert over new code
    Prod-->>SRE: health signals; canary if time allows
    SRE->>SRE: create change record (NEVER skipped)
    Note over SRE,Human: within 3 business days
    SRE->>Human: post-hoc G6 review (was the class justified? sound? follow-up needed?)
    SRE->>Human: G8 postmortem if incident-linked (§20)
```

**Never bypassed, even in an emergency** (D16 §9.5): change-record creation, residency rules, guarded-
write discipline, audit logging, and **human approval for irreversible steps**. The expedited path
compresses *time-to-decision* (no CAB window, verbal go captured verbatim) — it does **not** remove the
human from the irreversible act, and it does not skip the record. Emergency-change *frequency* is a
standing CAB metric: a rising rate is itself a reliability signal fed back into the backlog (§20.9).

---

## 7. Config-not-code and effective-dating reshape "a change"

The two architectural invariants (§05.3, §05.4, §07.2) change the *nature* of a large class of changes —
the ones that in a jurisdiction-coded system would be code deploys:

- **A jurisdiction/parameter change is content, not a deploy.** Changing a jurisdiction's base rate,
  uplift, or threshold is a **new effective-dated Parameter version** on the content pack — *no spine code, no platform
  release* (NFR-12, RAID A-4). It rides the **content pack** gate chain (maker-checker + fixture gate +
  G6/G7 for prod activation), decoupled from the platform train (§17.2, D16 §2.3).
- **A change is a new version, never an edit.** Effective-dating means you never *mutate* a rule — you
  publish a successor version with its own `(valid_from, valid_to)`. The new VersionSet resolves only for
  the `as_of` periods it declares; **a filed claim stays pinned to its snapshot VersionSet and is never
  affected** (§05.4, NFR-7). This is the same append-only logic as the event chain and the ADR log: the
  system's memory is immutable; change is additive.
- **Rollback of a content change is a repoint, not a data migration** (§17.10 lever 5) — activation is a
  pointer to a VersionSet; repointing restores prior rule behaviour immediately for new resolutions.

```mermaid
flowchart LR
  OLD["Parameter v3<br/>rate 0.20<br/>valid [2024-01-01, 2026-01-01)"] -->|"statute changes"| NEWV["Parameter v4<br/>rate 0.22<br/>valid [2026-01-01, ∞)"]
  NEWV -.->|"never edits"| OLD
  RESOLVE["Resolver: daterange @&gt; as_of"] --> OLD
  RESOLVE --> NEWV
  FILED["Filed claim (2025 FY)<br/>pinned to snapshot VersionSet"] -.->|"never recomputes"| OLD

  classDef pinned fill:#ECEFF5,stroke:#1F9E7A,stroke-width:2px;
  class FILED pinned;
```

The method consequence: the highest-volume change class (statutory/jurisdictional updates across ~45+
programs) is handled by **authoring throughput** on content, not engineering throughput on code — which is
the entire config-not-code thesis (§07.2) applied to change management.

---

## 8. Change records and reconciliation

Every prod change gets a record (D16 §7). Fields:

`change_id · class · description · scope (cells/tenants/modules) · risk assessment · requester (Claude
role) · approver (human for gated; policy ref for standard) · gates passed (G4/G5/G6/G7 + timestamps +
links) · rollback plan + tested? · linked artifacts (PRs, Jira, release tag, Argo revision, Flyway
versions, VersionSet ids, flag names) · window · outcome (success/rolled-back/rolled-forward) · linked
incident · ADR link`

- Records are **append-only, provenance-carrying** — Timeline-grade for the program (D16 §7), mirroring
  the product's own audit discipline. The platform hosts its own program audit the way it hosts tenant
  audit.
- **Reconciliation is a control, not a nicety.** A periodic job (SRE + Release roles) diffs Argo CD sync
  history, the Unleash audit log, and Flyway history against the change records. **Any unmatched prod
  change is a P1-severity process breach**, investigated like an incident — a possible guarded-path or
  gate bypass (D16 §7, §19 alert catalog). This is how the method catches a change that *didn't* go
  through the gate: reality is diffed against the record, and a discrepancy is treated as tamper until
  proven otherwise.

---

## 9. RACI — change authority

Columns: Orchestrator/Change-Mgr (Orch) · Tech Lead (TL) · Developer (Dev) · Security Reviewer (Sec) ·
SRE (SRE, Orch-carried) · Human sponsor (Human).

| Activity | Orch | TL | Dev | Sec | SRE | Human |
|---|---|---|---|---|---|---|
| Raise / classify a change request | **R/A** | C | C | C | C | I |
| Standard change (execute under pattern) | **R/A** | I | R | I | R | I |
| Assess normal change (G6 package) | **R** | C | C | C | C | **A** |
| Author ADR (`Proposed`) | C | **R/A** | I | C | | I |
| **Ratify ADR (`Proposed→Accepted`)** | R | C | | | | **A** |
| **G6 window approval** | R | C | | C | C | **A** |
| **G7 deploy go / apply migration to real DB** | R(prep) | C | | C | C | **A** |
| **Security-risk acceptance** | R | C | | **R**(recommends) | | **A** |
| **Scope change** | R(route) | C | | | | **A** |
| Content pack parameter/version change (author) | C | C | **R** | C | | A |
| **Content pack publish to prod** | R | C | | C | | **A** |
| Emergency change — prepare + execute reversible | **R** | C | R | C | R | **A**(irreversible go) |
| Close change record + reconcile vs. Argo/Flyway/Unleash | **R/A** | I | I | C | R | I |

Exactly one **A** per row; every gated row carries the sponsor as **A**. The Security Reviewer is **R** on
*recommending* risk acceptance and never **A** — accepting risk is the human's alone (§02.7, §04.7).

---

## 10. Honest state

- **Real today:** the change taxonomy and gate list as ratified artifacts; `guard_infra.py` mechanizing
  the authority matrix; the ADR log with real `Accepted`/`Proposed` states; effective-dated parameter
  changes proven on `main` (a jurisdiction's parameters); the auto-merge policy as the standard-change path.
- **Aspirational / not-yet-built:** the automated **reconciliation job** (Argo/Unleash/Flyway diff vs.
  records) is designed (D16 §7) but not yet running; the full **ContentPackPublish** Temporal workflow and
  maker-checker studio are designed, not built; the fortnightly train and multi-cell rollout order are
  steady-state, not burst-1 reality. Stated here so the method is ready, per honesty-over-optics (§00.7).

---

*Trailer.* Sources: `docs/release-change-mgmt.md` (D16) §1/§5/§7/§9, `CLAUDE.md` §2/§5, `docs/program-
operating-model.md` §3–§4/§9, `docs/adr-log.md` (D4), `.claude/hooks/guard_infra.py`, the architecture ADRs.
Worked examples: the architecture ADRs, a jurisdiction parameter change. Diagrams: 5 (2 flowchart, 1 state,
1 sequence, 1 flowchart). Last authored 2026-08-14 (v1.1 / Agent-First Development).
