# 22 — Maintenance, Support, and Operations

> Part of the ASDLC KB — Operations, Support & Release (§17–§22). The steady-state *keep-it-running* half
> of the operational lifecycle: support tiers (L1/L2/L3) and escalation, defect intake → the defect→Bug
> rule → fix → verify → release, dependency & security-patch management, the tech-debt register and its
> paydown, deprecation / end-of-life, routine operational tasks, and the support → engineering hand-off.
> Sources: `docs/release-change-mgmt.md` (D16), `docs/sre-runbook.md` (D15), `CLAUDE.md` §2/§5,
> `docs/role-charters.md`. Builds on §13 (defect→bug), §17 (release), §18 (change), §19 (SRE),
> §20 (incident), §21 (enhancements).

---

## 1. What maintenance and support are in ASDLC

§21 covers *new* capability; this section covers *sustaining* what is live — the unglamorous, continuous
work that keeps a released product healthy, secure, and defensible. In an Agent-First model, agents carry
the triage, the fix pipeline, the patch assessment, and the routine ops; **the human still gates every
prod-touching act** (§04, §18.4). The discipline is identical to the delivery pipeline's — a maintenance fix is a
story, a support-found defect is a Bug, a security patch is a change record — because *sustaining* work in
a high-consequence platform is exactly as consequential as building it: a regression in a filed/decided
figure is indefensible whether it arrived in a feature or a patch.

```mermaid
flowchart LR
  SUP["Support (L1/L2/L3, §2)"] --> DEF["Defect intake (§4)"]
  DEF --> BUG["defect→Bug (§13.4)"]
  BUG --> FIX["Fix pipeline (§01.2) → Release (§17)"]
  PATCH["Dependency / CVE patch (§5)"] --> FIX
  DEBT["Tech-debt register (§6)"] --> FIX
  DEP["Deprecation / EOL (§7)"] --> FIX
  OPS["Routine ops tasks (§8)"] -.-> SUP
  FIX --> LIVE["Live, healthy, defensible product"]
  LIVE -.-> SUP
```

---

## 2. Support tiers and escalation

Three tiers, each with a clear boundary and a defined escalation. In the current small-team burst these
tiers are **roles, not headcount** — Claude carries L1/L2 triage and the sponsor/SRE the L3 engineering
judgment — but the tiering is the shape the operation scales into.

| Tier | Scope | Handled by | Escalates when |
|---|---|---|---|
| **L1** | First contact: known issues, how-to, account/config questions, status | Front-line support (runbook + status page + KB) | Not a known issue, or a suspected defect / outage |
| **L2** | Reproduction, diagnosis, workarounds, config fixes; correlate with recent changes | Support engineering (Claude-assisted triage) | Needs a code change, a data fix, or a prod-touching remediation |
| **L3** | Root-cause + engineering: code fix, data fix, architecture question | Engineering (the agent pipeline + Tech Lead + sponsor) | Becomes an incident (§20) or an enhancement (§21) |

```mermaid
flowchart TD
  CONTACT["Tenant contact / report"] --> L1{"L1: known issue?"}
  L1 -->|"yes"| RESOLVE1["Resolve from KB / status page"]
  L1 -->|"no / suspected defect"| L2{"L2: reproduce + diagnose"}
  L2 -->|"config / workaround"| RESOLVE2["Apply (standard change if prod-config, §18.2)"]
  L2 -->|"outage / integrity / security"| INC["→ INCIDENT (§20)<br/>severity-classified"]
  L2 -->|"needs code / data change"| L3{"L3: engineering"}
  L3 -->|"defect vs spec"| BUG["→ defect→Bug (§4)"]
  L3 -->|"new capability"| ENH["→ enhancement intake (§21)"]
  L3 -->|"prod data fix"| GATE["→ human-gated data fix (§20.5)"]

  classDef inc fill:#F5ECEC,stroke:#B85A8C,stroke-width:2px;
  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class INC inc;
  class GATE gate;
```

The three escalation exits from L2/L3 map onto the three operational lifecycles: an **outage/integrity**
issue becomes an **incident** (§20), a **defect vs. spec** becomes a **Bug** (§4), and a **new capability**
ask becomes an **enhancement** (§21). Support is the funnel; these are the machines it feeds.

---

## 3. The support → engineering hand-off

The hand-off contract (§02.4, role-charters §12.2) applies to support exactly as to the build pipeline: a
hand-off is complete only when the receiving role can act **without asking "what is this?"** A support
item crossing into engineering must carry:

- **Reproduction** — exact steps, tenant/cell (synthetic repro where tenant data is involved — never real
  tenant data leaves its cell, §05.5), environment, timestamp.
- **What changed** — the L2 correlation: recent Argo syncs, flag changes, content pack publishes (§18.8,
  §20.3). The first engineering question is always *"what changed?"*
- **Impact + severity** — user-terms impact and a proposed severity (§20.2) if it is an incident.
- **Classification** — defect / enhancement / config, so it routes correctly (§2).

A support item that reaches engineering as "it's broken" with no repro and no correlation is an incomplete
hand-off — it bounces back to L2, the same way a story that fails DoR bounces to the BA (§21.4).

---

## 4. Defect intake → defect→Bug → fix → verify → release

A confirmed defect (something wrong vs. spec) is **never** patched by a hand-edit to prod. It runs the
**defect→Bug rule** (§13.4) — the same first-class, auditable machinery that governs Verifier/Security
findings — and then the standard fix pipeline (§01.2, and for urgent cases the hotfix expedite of §20.4):

```mermaid
sequenceDiagram
    autonumber
    participant Sup as Support (L2/L3)
    participant Orch as Orchestrator
    participant Dev as Developer agent
    participant Ver as Verifier + Security
    participant CI as CI / Release
    participant Human as Sponsor

    Sup->>Orch: confirmed defect + repro + "what changed" + severity
    Orch->>Orch: open linked Jira Bug (defect→bug rule, §13.4)
    Orch->>Dev: assign fix (smallest viable + regression test)
    Dev->>Dev: reproduce in a test FIRST → fix → green
    Dev->>Ver: hand off for adversarial + security review
    Ver-->>Dev: PASS (or S1/S2 → bounce with proof)
    Dev->>CI: PR (Bug key in title/commit) → CI green → G4 auto-merge
    CI->>Human: release gate (train, or expedited G7 if urgent — §20.4)
    Human-->>CI: release go (gated for prod)
    CI->>Sup: fix live; close Bug; notify reporter
    Note over Orch,Sup: lesson → HANDOFF §8 operating knowledge if it's a reusable gotcha
```

The non-negotiables (identical to the hotfix, §20.4): a **Bug ticket**, a **regression test that
reproduces the defect** (so its class cannot silently recur — the ORM-mapping defect lesson, §13.4), the **Verifier
and Security still run**, and the **human gate on the prod release**. Severity decides *urgency* (train
vs. expedited), never *discipline*.

**Worked grounding (from a product instance).** Two canonical defect archetypes are also maintenance archetypes: **the write-skew defect** (write-skew
→ pessimistic row-lock) is a *prevent*-class fix; **the ORM-mapping defect** (an ORM `basis_json` cascade → explicit
`@Column`) is a *detect-faster* fix whose lesson was promoted into `HANDOFF.md` §8. Both became a Bug, a
fix, and a test — the exact path a support-found defect follows (§13.4, §20.8).

---

## 5. Dependency and security-patch management (CVE → assess → patch → release)

Keeping the frozen stack (§06, an ADR) patched is continuous maintenance. A patch is a **change**
(§18) and follows the taxonomy: a routine dependency bump that passes all scans is a **standard change**;
a patch that changes behaviour or crosses the always-gated line is **normal**; a patch closing an actively
exploited hole is **emergency** (§18.6).

```mermaid
flowchart TD
  CVE["CVE / advisory / dependency update<br/>(Trivy · OWASP Dependency-Check · Dependabot)"] --> ASSESS{"ASSESS<br/>severity · reachability · exploitability<br/>(Security Reviewer lens, §02.7)"}
  ASSESS -->|"not reachable / low"| SCHED["Schedule in next patch train (standard)"]
  ASSESS -->|"reachable, not exploited"| NORMAL["Normal change: patch → full CI + scans → G6/G7"]
  ASSESS -->|"actively exploited"| EMG["EMERGENCY (§18.6)<br/>expedited G7 — human go"]
  SCHED --> PATCH["Bump → CI (unit/integration/scans) green"]
  NORMAL --> PATCH
  EMG --> MIT["Mitigate first: block at APISIX / revoke credential (§20.5)"]
  MIT --> PATCH
  PATCH --> REL["Release (§17), by tag"]
  REL --> VERIFY["Verify scans clean post-release"]

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class EMG gate;
```

- **Scans are CI gates** (§11, D16 §4): Semgrep, SonarQube, Trivy/OWASP Dependency-Check, ZAP baseline. A
  patch is not "done" until scans are green on the release commit.
- **Assessment is a Security-Reviewer judgment** (§02.7): severity alone does not decide urgency —
  *reachability and exploitability in this architecture* do. A high-CVSS dependency that is not on a
  reachable path is scheduled, not scrambled.
- **Security-risk acceptance stays human** (§04.2.2): if a patch cannot ship immediately and a risk must be
  *accepted* in the interim, the Security Reviewer *recommends*; only the sponsor accepts at G5.
- **Never widen scope as a "fix"** (§20.5): closing a hole never means loosening residency or an allowlist.

---

## 6. The tech-debt register and paydown

Tech debt is tracked, not tolerated silently. Every knowingly-deferred shortcut is registered so it is
visible and payable — the honesty-over-optics principle (§00.7) applied to the codebase:

- **A stub is registered debt.** A stub is named `*Stub`, carries a `TODO(<story-id>)`, is listed in the
  agent's return and the daily checkpoint, and appears in the real-vs-stubbed register (§02.3, §15.6).
  Example: the parked `DemoAuthTenantFilter` (`HANDOFF.md` §6) — a known gap held on a branch, not hidden.
- **RAID issues are debt with a review trigger** (§13.5): e.g. **I-1** (burst lands at functional-baseline
  depth, not production-hardened — sponsor-accepted), **I-3** (synchronous-vs-Temporal execution; named
  remedy the background-jobs story). Each has an owner and a review trigger.
- **Paydown is prioritized like any work** (§21.3): debt items are backlog candidates competing on
  value/risk. A debt item that blocks a reliability action (§20.9) or an SLO gets priority; overdue P1
  postmortem actions **block the cell's next non-essential release** (§17, D16 §3).

```mermaid
flowchart LR
  DEBT["Deferred shortcut / stub / RAID issue"] --> REG["Register: *Stub + TODO + RAID entry<br/>(visible, owned, review trigger)"]
  REG --> PRI["Prioritize vs. features (§21.3)"]
  PRI --> PAY["Paydown story → pipeline (§01.2)"]
  REG -.->|"disclosed every checkpoint"| CHK["Daily checkpoint real-vs-stubbed table (§14)"]
```

---

## 7. Deprecation and end-of-life

Removing capability is as disciplined as adding it — a deprecation is a **change** with a window:

- **API deprecation** — announced **one MINOR ahead** with `Deprecation` / `Sunset` headers and release-
  note entries (§17.8, D16 §8); the old path version is removed only after the window, and only via a
  normal change.
- **Content pack / VersionSet EOL** — a superseded content version is never deleted; it is retained because
  **filed claims stay pinned to their snapshot VersionSet** and must reproduce forever (§05.4, §18.7,
  NFR-7). "EOL" for content means "no longer resolves for new `as_of` periods," not "erased."
- **Feature-flag removal** — flags are temporary; removal is a standard change tracked at flag creation
  with an expiry date (§17.9), so flag debt does not accumulate.
- **Schema retirement** — the **contract** phase of expand-contract (§17.7) is the schema-EOL step: a
  column/table is dropped only in a later release, after no rollback target needs it. A migration, once
  merged, is immutable (§05.10) — retirement is a *new* migration, never an edit.

The invariant across all of these: **the system's memory is append-only** (events, ADRs, migrations,
filed claims). Deprecation removes a *forward* path; it never rewrites history.

---

## 8. Routine operational tasks

The continuous, mostly-agent-run housekeeping that keeps a cell healthy (D15 §8, D16):

| Task | Cadence | Owner | Gate |
|---|---|---|---|
| Audit-chain verification | continuous | SRE | P1 on failure (§19.6) |
| Change-record reconciliation (Argo/Unleash/Flyway diff) | periodic | SRE + Release | P1 on unmatched change (§18.8) |
| Certificate / secret rotation | 90-day; alert < 21/7/2 days | DevOps/Security | expedited if auto-renew fails (§19.6) |
| PITR restore-point + quarterly restore test | continuous / quarterly | SRE | SLO-10 (§19.2) |
| k6 capacity baseline (pre-filing-season) | seasonal | SRE | feeds capacity change (§19.8) |
| Backup / durability posture check | continuous | SRE | RPO ≤ 15 min |
| Dependency scan sweep | per PR + scheduled | Security | §5 |
| Log/telemetry retention + PII-redaction check | continuous | SRE/Security | residency (§05.5) |

Routine tasks are where Agent-First shines: they are reversible, repeatable, and pattern-ratified — the
**standard-change** class (§18.2) — so agents run them autonomously and log every action, escalating only
when a task *surfaces* something (a failed rotation, an unmatched change, a capacity watermark) that needs
a gated remediation.

---

## 9. RACI — maintenance and support

Columns: Orchestrator (Orch) · SRE (Orch-carried) · Developer (Dev) · Tech Lead (TL) · Test Engineer
(Test) · Security Reviewer (Sec) · Human sponsor (Human).

| Activity | Orch | SRE | Dev | TL | Test | Sec | Human |
|---|---|---|---|---|---|---|---|
| L1/L2 triage + reproduction | **R/A** | R | C | C | C | C | I |
| Support → engineering hand-off (repro + correlation) | **R/A** | R | I | I | I | I | I |
| Confirmed defect → open Bug | **R/A** | C | R | C | R | C | I |
| Implement fix + regression test | I | | **R** | C | C | I | A |
| Adversarial + security review of fix | | | I | I | R | **R** | A |
| **CVE assessment (reachability/exploitability)** | C | C | C | C | | **R/A** | I |
| Dependency/security patch (standard) | **R/A** | R | R | C | R | C | I |
| **Patch closing an exploited hole (emergency)** | R(prep) | R(prep) | R | C | C | R | **A** |
| **Security-risk acceptance (interim)** | R | | | C | | **R**(recommends) | **A** |
| Tech-debt register upkeep + disclosure | **R/A** | C | R | C | I | C | I |
| Tech-debt / postmortem-action paydown (prioritize) | **R** | C | C | C | | C | **A**(G3) |
| Deprecation / EOL change (window + headers) | **R** | C | R | **R/A**(design) | C | C | **A**(release) |
| **Prod data fix** | R(prep) | R(prep) | C | C | | C | **A** |
| Routine ops tasks (rotation, reconcile, PITR, k6) | R | **R/A** | I | C | R | C | I |
| **Release of any fix to prod** | R(prep) | R | C | C | C | C | **A** |

Exactly one **A** per row; the sponsor is **A** on every prod-touching, risk-acceptance, and prioritization
row. The Security Reviewer is **A** for *CVE assessment* (its own judgment) but only **R** (recommends) for
*risk acceptance* — the human accepts (§02.7, §04.7).

---

## 10. Honest state

- **Real today:** the defect→bug machinery (the write-skew defect, the ORM-mapping defect); the stub/RAID tech-debt discipline with real
  entries (I-1, I-3, `DemoAuthTenantFilter`); the CI security scans as gates; the immutable-migration and
  effective-dated-EOL discipline; routine ops defined as standard changes.
- **Aspirational / not-yet-built:** a staffed multi-tier support desk, a live status page, automated
  Dependabot→assess→train flow, and the reconciliation job are **designed** (D15/D16) but not fully stood
  up in the burst — the small team carries L1–L3 as roles. The *maintenance model* is real and practiced;
  its *tooling and staffing* scale in later (§00.7).

---

*Trailer.* Sources: `docs/release-change-mgmt.md` (D16) §1/§8, `docs/sre-runbook.md` (D15) §7/§8,
`CLAUDE.md` §2/§5/§9, `docs/role-charters.md` (R7/R9/R10/R11), §13.4/§17/§18/§19/§20/§21. Worked examples:
the write-skew defect, the ORM-mapping defect, RAID I-1/I-3, `DemoAuthTenantFilter` from `HANDOFF.md` §6/§8. Diagrams: 4 (1 flowchart,
1 flowchart, 1 sequence, 1 flowchart) + tables. Last authored 2026-08-14 (v1.1 / Agent-First Development).
