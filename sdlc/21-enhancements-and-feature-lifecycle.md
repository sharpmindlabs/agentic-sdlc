# 21 — Enhancements and Feature Lifecycle

> Part of the ASDLC KB — Operations, Support & Release (§17–§22). How a **new enhancement or feature
> request** flows in an Agent-First model, from raw idea to released capability: intake → triage &
> prioritization → backlog + DoR → the full agent build pipeline → release. This is the *forward* half of
> the operational lifecycle (§22 is the *maintenance* half). Sources: `docs/program-operating-model.md`
> §2, `docs/build-execution-playbook.md`, `docs/role-charters.md` (PM R1). Builds on §01 (lifecycle), §14
> (product/project management), §17 (release), §04 (gates).

---

## 1. Where a feature comes from, and where it goes

The per-story pipeline (§01.2) is the engine that turns a *ready story* into merged code. This section is
the **on-ramp** to that engine for steady-state operation: once a product is live, new capability arrives
as a stream of ideas, change requests, sponsor asks, and support-escalated needs — and each must be
funnelled into a DoR-ready story before it may touch the pipeline. **A requirement that exists only in
chat does not exist** (§00, principle 4); intake is how an idea becomes a traceable work item.

```mermaid
flowchart LR
  IDEA["Idea / CR / sponsor ask /<br/>support escalation (§22)"] --> INTAKE["1. INTAKE<br/>capture as a request"]
  INTAKE --> TRIAGE["2. TRIAGE + PRIORITIZE<br/>(Product Mgmt)"]
  TRIAGE --> BACKLOG["3. BACKLOG + DoR<br/>(BA sharpens)"]
  BACKLOG --> PIPE["4. BUILD PIPELINE<br/>(§01.2 per-story engine)"]
  PIPE --> REL["5. RELEASE (§17)"]
  REL --> MEASURE["6. MEASURE + LEARN<br/>feeds next intake"]
  MEASURE -.-> IDEA

  classDef eng fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  class PIPE eng;
```

---

## 2. Intake — capturing the request

Every enhancement enters as a **captured request**, not a verbal aside. Intake normalizes disparate
sources into one queue:

| Source | Enters as |
|---|---|
| Sponsor direction | PM captures intent → BRD delta (a BR-ID) |
| Support escalation (L3, §22) | An **enhancement request**, distinct from a defect (a defect is a Bug — §22.4) |
| Field/design-partner feedback (sponsor preferences) | A logged request tied to the sponsor-preferences knowledge base |
| Internal (agent/Tech-Lead observation, tech-debt — §22.6) | A backlog candidate with a rationale |

An intake item carries: **what** (the desired capability), **why** (the value/driver), **who asked**, and
an initial **type** (feature / enhancement / defect / tech-debt). It is not yet a story — it has no
acceptance criteria, no design, no DoR. It is a candidate.

> **Feature vs. defect at intake.** A defect (something that *is* broken vs. spec) routes to the defect→bug
> path (§13.4, §22.4). An enhancement (something *new* or *better* vs. spec) routes here. Misclassifying a
> missing-feature as a "bug" (or vice-versa) distorts prioritization — the split is made at intake.

---

## 3. Triage and prioritization (Product Management)

The Product Manager charter (R1, today Orchestrator-carried — §02.3.1) owns triage: deciding **whether**,
**when**, and **at what scope** a request becomes committed work. This is where scope is controlled — and
**scope change is an always-gated decision** (§04.2.2): growing or shrinking committed scope routes PM →
sponsor (G0 re-entry).

```mermaid
flowchart TD
  REQ["Captured request"] --> TR{"Triage (PM)"}
  TR -->|"duplicate / already covered"| CLOSE["Close, link to existing"]
  TR -->|"defect"| BUG["→ defect→bug path (§22.4)"]
  TR -->|"out of committed scope"| SCOPE{"Scope change?<br/>ALWAYS GATED (§04)"}
  SCOPE -->|"sponsor approves (G0)"| PRI
  SCOPE -->|"declined / deferred"| PARK["Park in backlog (visible, not lost)"]
  TR -->|"in scope"| PRI["Prioritize:<br/>value · effort · risk · dependency · SLO/budget state"]
  PRI --> TRACE["Trace to an FR (or raise a new BR/FR)"]
  TRACE --> READY["→ backlog, awaiting DoR (§4)"]

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class SCOPE gate;
```

Prioritization inputs (§14): value/driver, effort estimate, risk, dependencies (the parallelization map,
§15.2), and the affected cell's **error-budget state** — a budget-exhausted cell takes fixes only, so a
feature there is deferred (§19.3). Priorities are ratified with the sponsor at the **G3 plan gate** (or,
in burst mode, at the Release-scope agreement — §01.3). **No feature jumps the queue without a gate.**

---

## 4. Backlog and Definition of Ready

A prioritized request becomes a **backlog story**, and before it may enter the pipeline it must pass the
**Definition of Ready** (§01.6, §14) — the BA's gate:

**DoR:** traced to an FR · acceptance criteria present and testable · test approach named · design ref
linked · **no blocking RAID entry**.

The Business Analyst (§02.1) sharpens the story until an implementer cannot misread it: every AC states an
observable behaviour + a measurable threshold + a failure path (it rejects "should work"). New terms go to
the glossary; new risks to RAID. **A blocking RAID entry fails DoR** — a story with an unresolved blocker
cannot start (§13.5). A story that fails DoR bounces back to intake/triage, not forward.

---

## 5. The build pipeline (the engine — reference §01/§02)

Once DoR-ready, the story runs the **full per-story agent pipeline** unchanged (§01.2, §02) — this is the
same engine the initial build used, now applied to an enhancement:

```mermaid
flowchart LR
  DOR["DoR-ready story"] --> BA["Business Analyst<br/>(entry check)"]
  BA --> TL["Tech Lead<br/>design + ADR if significant"]
  TL --> DEV["Developer<br/>implement + unit (worktree)"]
  DEV --> TEST["Test Engineer<br/>integration/contract/conformance"]
  TEST --> VER["Verifier<br/>adversarial, read-only"]
  VER --> SEC["Security Reviewer<br/>if authz/guarded/new surface"]
  SEC --> PR["PR (Jira key) → CI"]
  PR --> G4{"G4 merge<br/>CI+Verifier+Security clean"}
  G4 --> CLOSE["Closeout: Jira · Confluence · HANDOFF · KB"]
  CLOSE --> REL["→ Release train (§17)"]

  classDef gate fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  class G4 gate;
```

Nothing about an enhancement changes the pipeline: the same guardrails (§05), the same defect→bug rule
(§13.4), the same stop-line (nothing merges over an unresolved Verifier S1/S2), the same adversarial
Verifier. An enhancement that touches a guarded field routes through `AdjustmentService`; one that adds a
jurisdiction is a **content pack**, not spine code (§05.3); one that touches a rule/parameter is
**effective-dated** (§05.4). The invariants do not relax because a change is "just an enhancement."

---

## 6. Where the HITL decisions sit

Three human gates punctuate the feature lifecycle — the rest is agent-autonomous:

| Decision | Gate | Who assembles | Who decides |
|---|---|---|---|
| **Scope** — is this in, and at what boundary? | G0 (re-entry) / G3 | PM/Orchestrator | **Sponsor** |
| **Design / architecture** — significant or hard-to-reverse choice → **ADR** | ADR ratification at the story G-gate | Tech Lead | **Sponsor** (`Proposed→Accepted`, §18.5) |
| **Merge** — routine PR | G4 | auto-policy (Tech Lead for arch-relevant) | auto under policy / sponsor for exceptions |
| **Release** — deploy to prod | G6 → G7 | Release Mgr | **Sponsor** (§17) |

```mermaid
sequenceDiagram
    autonumber
    participant Req as Requester
    participant PM as PM (Orchestrator)
    participant Human as Sponsor
    participant BA as Business Analyst
    participant Pipe as Build pipeline (§01.2)
    participant Rel as Release (§17)

    Req->>PM: enhancement request (what · why)
    PM->>PM: triage — in scope? duplicate? defect?
    alt scope change
        PM->>Human: G0 re-entry (scope decision)
        Human-->>PM: approve / defer
    end
    PM->>Human: G3 prioritization (or burst Release-scope agreement)
    Human-->>PM: approve sequence
    PM->>BA: story to sharpen
    BA->>BA: DoR — trace · ACs · test approach · design ref
    BA->>Pipe: DoR-ready → run per-story pipeline
    Note over Pipe,Human: ADR ratification (if significant) is a HITL decision at the story G-gate
    Pipe->>Rel: merged, verified → next release train
    Rel->>Human: G6/G7 release gates
    Human-->>Rel: release goes
    Rel->>Req: capability live; measure + learn feeds next intake
```

The pattern is the method's constant: **agents do the analysis, design, build, test, and release
mechanics; the human decides scope, ratifies design commitments, and authorizes the release.** "AI
proposes, human disposes" (§00.4) at feature altitude.

---

## 7. Measure and learn (closing the loop)

A released feature is not the end. Post-release, the loop closes back to intake:

- **Adoption / behaviour** — feature-flag cohort telemetry (§17.9) and RED metrics (§19.4.2) show whether
  the feature is used and healthy; a flag lets a feature be rolled back per-cohort if it misbehaves.
- **Support signal** — L1/L2/L3 support (§22) surfaces confusion or defects that become new intake items.
- **SLO impact** — a feature that erodes an SLO budget is visible in the burn dashboards (§19.3) and can
  trigger a follow-up story.
- **Sponsor preferences (sponsor preferences)** — feedback on look/feel or behaviour updates the sponsor-preferences KB
  and shapes the next batch of work.

This is why the lifecycle is drawn as a loop (§1): the durable output of measuring a feature is the *next*
prioritized request.

---

## 8. RACI — enhancement / feature lifecycle

Columns: Orchestrator/PM (Orch) · Business Analyst (BA) · Tech Lead (TL) · Developer (Dev) · Test
Engineer (Test) · UX Designer (UX) · Security Reviewer (Sec) · Human sponsor (Human).

| Activity | Orch | BA | TL | Dev | Test | UX | Sec | Human |
|---|---|---|---|---|---|---|---|---|
| Intake / capture request | **R/A** | C | I | | | C | | I |
| Triage (feature/defect/dup) | **R/A** | C | C | | | C | | I |
| **Scope decision** | R(route) | C | C | | | | | **A** |
| Prioritize / sequence (G3) | **R** | C | C | | | C | | **A** |
| Trace to FR / raise new BR-FR | C | **R** | C | | I | | | A |
| DoR sharpen (ACs, test approach) | C | **R/A** | C | I | C | C | | A |
| Run build pipeline (per §01.2) | **R** | C | R | R | R | R | R | A |
| **ADR ratification (if significant)** | R | | C | | | | C | **A** |
| Design vs. prototype (UX) | C | C | C | | | **R** | | A |
| **G4 merge** | **R/A** | | C | I | I | | C | I |
| **Release (G6/G7)** | R(prep) | C | C | | C | | C | **A** |
| Measure adoption / SLO / support signal | **R/A** | C | C | I | R | C | C | I |

Exactly one **A** per row; the sponsor is **A** on scope, prioritization, ADR ratification, and release —
the four consequential decisions in a feature's life.

---

## 9. Honest state

- **Real today:** the per-story pipeline as the engine (proven across the early stories); the DoR/DoD gates; the
  scope-change-is-gated discipline; the traceability-or-it-didn't-happen rule; feature flags in the design.
- **Aspirational / not-yet-built:** a formal product-intake queue tool, adoption-telemetry dashboards at
  tenant scale, and the fortnightly train are steady-state shapes — Release 1 runs the pipeline in a burst
  with the sponsor prioritizing directly. The *lifecycle* is real; some of its *tooling* is forthcoming
  (§00.7).

---

*Trailer.* Sources: `docs/program-operating-model.md` §2/§3, `docs/build-execution-playbook.md`,
`docs/role-charters.md` (R1 PM, R2 BA), §01/§02/§14/§17. Diagrams: 4 (1 flowchart, 1 flowchart,
1 flowchart, 1 sequence). Last authored 2026-08-14 (v1.1 / Agent-First Development).
