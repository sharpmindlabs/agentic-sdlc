# 01 — Lifecycle and Phases

> Part of the ASDLC KB. This section defines the phase model (how a unit of work moves from intake to
> deployed) and the **G0–G8 gate model** (the human decision points, with entry and exit criteria).
> Sources: `docs/program-operating-model.md` §2–§3, `docs/build-execution-playbook.md` (D21),
> `docs/role-charters.md` §12.1, `HANDOFF.md` §1.

---

## 1. Two nested lifecycles

ASDLC runs at two altitudes:

- **The program lifecycle** — a whole product or release moves through *Discovery → Design → Plan →
  Build → Test → Release → Operate* (`docs/program-operating-model.md` §2). The gates G0–G8 punctuate
  it.
- **The per-story pipeline** — each backlog story runs through a fixed sequence of agent roles inside
  the Build/Test phases. This is the engine that does the actual work and is where ASDLC is most
  distinctive.

The per-story pipeline is the heartbeat; the program lifecycle is the calendar.

---

## 2. The per-story pipeline (the heartbeat)

Every backlog story runs through this pipeline. Each stage is a **spawned subagent with a scoped
toolset** (see §02 and §15). The stages, in order:

```
intake
  │
  ▼
[Business Analyst] ── DoR check ──► READY or BOUNCE
  │  (traced to FR? testable AC? test approach? design ref? no blocking RAID?)
  ▼
[Tech Lead] ── design + ADR if significant ──► APPROVE / CHANGES_REQUIRED / REJECT
  │  (module seam, schema plan, effective-dating, guarded fields, config-not-code)
  ▼
[Developer] ── implement + unit tests (in an isolated worktree) ──► structured return
  │  (D3b conventions, new-entity checklist, docs-in-code, stubs named + declared)
  ▼
[Test Engineer] ── integration (Testcontainers) + contract + conformance ──► EXIT_CLEAN / WITH_RISKS / BLOCK
  │
  ▼
[Verifier] ── adversarial, READ-ONLY, tries to DISPROVE ──► PASS / FAIL + findings[severity]
  │  (nothing merges over an unresolved S1/S2)
  ▼
[Security Reviewer] ── read-only, G5 input, if authz/guarded/new-surface ──► PASS / PASS_WITH_RISKS / BLOCK
  │
  ▼
main session: open PR (Jira key in title/body) → CI runs
  │
  ▼
G4 ── auto-merge if CI-green + Verifier-clean + Security-clean, else the sponsor ──► merged
  │
  ▼
closeout ── Jira transitions + Confluence brief + HANDOFF.md update + KB journal
```

The same pipeline as a rendered flowchart, with the bounce edges (§2.1) drawn explicitly:

```mermaid
flowchart TD
  INTAKE["intake"] --> BA{"Business Analyst<br/>DoR check"}
  BA -->|"BOUNCE (untraceable / untestable AC / blocking RAID)"| INTAKE
  BA -->|"READY"| TL{"Tech Lead<br/>design + ADR if significant"}
  TL -->|"CHANGES_REQUIRED / REJECT"| BA
  TL -->|"APPROVE"| DEV["Developer<br/>implement + unit (isolated worktree)"]
  DEV --> TEST{"Test Engineer<br/>integration · contract · conformance"}
  TEST -->|"BLOCK (S1 area)"| DEV
  TEST -->|"EXIT_CLEAN / WITH_RISKS"| VER{"Verifier<br/>adversarial · READ-ONLY · disprove"}
  VER -->|"FAIL — S1/S2 → linked Jira Bug"| DEV
  VER -->|"PASS"| SEC{"Security Reviewer<br/>if authz / guarded / new-surface"}
  SEC -->|"BLOCK / unaccepted risk"| DEV
  SEC -->|"BLOCK — risk decision"| HUMAN["Sponsor (G5)"]
  SEC -->|"PASS"| PR["PR (Jira key) → CI"]
  PR --> G4{"G4 — auto-merge if<br/>CI-green + Verifier-clean + Security-clean"}
  G4 -->|"exception (high-risk)"| HUMAN
  G4 -->|"clean"| MERGE["merged"]
  MERGE --> CLOSE["closeout: Jira · Confluence · HANDOFF · KB"]

  classDef stop fill:#F5ECEC,stroke:#B85A8C,stroke-width:2px;
  classDef gate fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  class VER stop;
  class G4 gate;
```

The **stop-line** is the Verifier edge: an unresolved S1/S2 becomes a linked Jira Bug and bounces to the
Developer — it cannot flow forward to a PR (§2.1, §13.4).

### 2.1 Bounce rules

A stage can send work back rather than forward:

| Finding | Bounces to |
|---|---|
| DoR fail (untraceable, untestable AC, blocking RAID) | Business Analyst |
| Design violation (boundary, guarded path, config-not-code) | Tech Lead |
| Verifier S1/S2 finding | Developer, with the citation and repro |
| Security BLOCK / unaccepted risk | Developer (fix) or sponsor (G5 risk decision) |
| Test BLOCK (failing conformance/fixtures on an S1 area) | Developer |

**The stop-line:** *Nothing merges over an unresolved Verifier S1/S2, and nothing merges over a
failing conformance or fixture suite on an S1 area.* (`docs/role-charters.md` §R8; `HANDOFF.md` §1.)

### 2.2 The defect→bug rule inside the pipeline

Any issue a Verifier, the Security Reviewer, or the Test Engineer finds becomes a **linked Jira Bug**,
then is fixed, with the bug key in the fix commit/PR. This makes verification findings first-class and
auditable rather than silently absorbed. See §13 for the full ticketing model and the worked examples
(a write-skew defect, an ORM column-mapping defect).

### 2.3 Worked example — a full pipeline run

> **Example (from a product instance).** A guarded-write story (adds a per-record outcome-capture field
> and a parent auto-close rule) ran clean end-to-end:
>
> 1. **BA/DoR:** traced to the outcome-capture FR; ACs written; test approach = Testcontainers integration.
> 2. **Tech Lead:** designed an outcome lifecycle-lock, the `approved_amount` guarded setter, and the
>    auto-close rule; raised **an ADR** (Proposed, pending sponsor ratification at the G-gate). Confirmed
>    **zero migration** — every column had been pre-shipped `NULL` by an earlier migration.
> 3. **Developer:** implemented an `ApprovedAmountAdjustmentService` (a live guarded write), an
>    `OutcomeCaptureService` (single `@Transactional`, records the outcome + auto-closes the parent), the
>    outcome endpoint, plus unit tests.
> 4. **Test Engineer:** Testcontainers integration suite.
> 5. **Verifier:** found an **S2 concurrent-close write-skew** — two child records resolving concurrently
>    could both read "not all resolved yet" and neither close the parent (or both try). Logged as a
>    linked **Bug**.
> 6. **Fix:** a **pessimistic parent row-lock** serializes the close check. Bug key referenced in the fix.
> 7. **Security:** found two findings (negative amount / currency mismatch must → 422); fixed.
> 8. **PR** → CI green → merged. Closeout: HANDOFF board updated, the ADR queued for ratification.
>
> The point: the Verifier's job is to *find the write-skew*, and the method turns that finding into a
> tracked bug and a real fix before merge — not a comment that ages out.

---

## 3. The program lifecycle phases

From `docs/program-operating-model.md` §2. Each phase names its lead roles, its HITL gate, and the docs
it produces/updates.

| Phase | Lead roles | Gate (HITL) | Docs produced/updated |
|---|---|---|---|
| **Discovery** | PM, BA | G0 Requirements sign-off | BRD, FSD (draft), Glossary, RAID |
| **Design** | Tech Lead, UX | G1 Architecture + design approval | SAD/NFR, Technical Spec, ADRs, ERD, Data Dictionary, API Spec, Design System, Journeys, Flows, Sequences |
| **Plan** | Scrum Master, PM | G3 Sprint/burst-plan approval | Backlog, plan, Traceability Matrix |
| **Build** | Developer, Tech Lead | G4 PR/code-review (per merge) | Source, PRs, unit tests, Data Dictionary/API Spec deltas |
| **Test** | Test/QA, Security | G5 Test-exit + security sign-off | Test plan/results, regression report, security review |
| **Release** | Release/Change Mgr | G6 CAB + deploy approval | Release checklist, change record, release notes |
| **Operate** | SRE, DevOps, Security | G7 deploy, G8 incident/postmortem | Dashboards, SLO reports, incident/postmortems, runbooks |

Continuous throughout: the **Traceability Matrix** (requirement ↔ spec ↔ story ↔ test ↔ release) and the
**RAID log** (risks/assumptions/issues/dependencies).

**Burst-mode compression (a first-release burst).** A sponsor may direct the first release be built in
an intensive multi-day burst rather than sprint cadence (`docs/program-operating-model.md` §9).
Consequence: **G3 collapses into a single Release-1 scope agreement**, G4 operates per the ratified
auto-merge policy, and a **daily checkpoint replaces sprint ceremonies**. The gate model is unchanged;
only the planning cadence compresses.

---

## 4. The G0–G8 gate model

A gate is a **human decision point**. No item crosses a gate without the named human's explicit approval
on an agent-prepared proposal. In the reference instance, **the sponsor signs all gates G0–G8**
(`docs/program-operating-model.md` §9; delegation as the team grows). The gate-package owner assembles
the proposal (`docs/role-charters.md` §12.1).

| Gate | When | Owner (assembles) | Entry criteria (what must be true to convene) | Exit criteria (what the human decides / what "pass" means) |
|---|---|---|---|---|
| **G0 Requirements** | End of Discovery | PM (BA contributes) | BRD + FSD summary + scope + RAID assembled; ACs present | Approve scope / re-scope. Pass = scope frozen for the release |
| **G1 Architecture & design** | End of Design | Tech Lead (UX, BA) | SAD + Technical Spec + ADRs + ERD + key journeys complete and self-consistent | Approve design baseline / request changes. Pass = baseline frozen; changes via ADR/change control |
| **G2 Tech-stack & tooling** | Once, early | Tech Lead (DevOps, Security) | Options + recommendation + trade-offs documented | Choose stack. **FROZEN** as an ADR; re-open only via ADR + change control |
| **G3 Sprint/burst plan** | Each sprint / release start | PM (Scrum Master) | Prioritized backlog + goals + real-vs-stubbed expectation set | Approve scope + sequence. Pass = plan frozen; mid-flight changes re-approved |
| **G4 Code review / merge** | Each PR | Tech Lead (arch-relevant) or auto-policy | CI green; Verifier clean (no S1/S2); Security clean; docs/traceability updated | Approve merge, **or auto-merge under the ratified low-risk policy**. Pass = merged |
| **G5 Security review** | Pre-release (+ on change) | Security (QA, TL) | Scan results + threat-model deltas + open risks with severity + recommendation | Accept risk / mitigate-then-release / block. Pass = a recorded G5 verdict exists |
| **G6 Release / change (CAB)** | Pre-deploy | Release Mgr (DevOps, QA, Security) | Release checklist; migrations named; rollback rehearsed; blast radius; comms; G5 verdict attached | Approve deploy window. Pass = change record approved |
| **G7 Production deploy** | At deploy | DevOps executes (RM, SRE) | Go/no-go; health gates defined; auto-rollback armed | Final go. Pass = deployed + health-verified |
| **G8 Incident & postmortem** | Post-incident | SRE (all involved) | Timeline + root cause + actions drafted (blameless) | Sign off + accept actions. Pass = actions owned and tracked to closure |

The gate chain as a flowchart — each gate is an entry (what must be assembled) → a human decision → an
exit (what "pass" means). The build/test loop (G4/G5) repeats per story/release; the operate gates
(G6–G8) are elaborated in §17–§20:

```mermaid
flowchart LR
  G0{"G0<br/>Requirements"} -->|"scope frozen"| G1{"G1<br/>Architecture"}
  G1 -->|"baseline frozen"| G2{"G2<br/>Stack (FROZEN)"}
  G2 -->|"an ADR"| G3{"G3<br/>Plan / burst scope"}
  G3 -->|"plan frozen"| BUILD["Build + Test loop<br/>(per-story pipeline)"]
  BUILD --> G4{"G4<br/>Merge (per PR)"}
  G4 -->|"merged"| BUILD
  BUILD -->|"release candidate"| G5{"G5<br/>Security"}
  G5 -->|"verdict recorded"| G6{"G6<br/>Release / CAB"}
  G6 -->|"window approved"| G7{"G7<br/>Prod deploy"}
  G7 -->|"deployed + health-verified"| OPERATE["Operate (§17–§22)"]
  OPERATE -->|"incident"| G8{"G8<br/>Incident / postmortem"}
  G8 -->|"actions → backlog"| BUILD

  classDef frozen fill:#ECEFF5,stroke:#1F9E7A,stroke-width:2px;
  classDef human fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class G2 frozen;
  class G0,G1,G3,G5,G6,G7,G8 human;
```

Every gate node is a **human decision** on an agent-assembled package (§04.5); G4 is the one routinely
satisfied by the auto-merge policy (§4.1). The always-gated crossings — G6/G7 and "apply a migration to a
real DB" — are the irreversible lines an agent never crosses alone (§04.2.2).

### 4.1 Design-decision gates inside the flow

Not every gate is a deploy gate. Two design-decision gates recur:

- **ADR ratification.** An ADR is authored `Proposed`; the sponsor's approval at the story's G-gate
  moves it `Proposed → Accepted`. That transition **is a HITL decision** — a design commitment made by
  the human, not the agent. Once `Accepted`, an ADR is **immutable** (superseded, never edited). Example:
  one ADR (the example story) sits `Proposed` pending the sponsor’s ratification; another ADR is `Accepted`.
- **G4 as the routine gate.** For most stories under the ratified auto-merge policy, G4 is satisfied
  automatically (CI-green + Verifier-clean + Security-clean). The human only decides G4 explicitly for
  **exceptions** — high-risk PRs the policy excludes.

### 4.2 The gate package

Every gate is decided on a **gate package** — the agent-assembled proposal. Its shape is
gate-specific (see §04.4 and the `/gate` command, `.claude/commands/gate.md`), but always contains:
context · the decision asked for · options with a recommendation · consequences/reversibility · the
evidence (diffs, scans, checklists, traceability). The human decides; the decision is recorded (Jira,
the change record, or an ADR status change).

---

## 5. Phase-to-pipeline mapping

How the per-story pipeline sits inside the program phases:

```
Discovery ─G0─ Design ─G1─ Plan ─G3─┐
                                     │  Build + Test phases run the per-story pipeline in a loop:
                                     ▼
      ┌──────────────────────────────────────────────────────────────┐
      │  for each story: BA → TL → Dev → Test → Verifier → Security    │
      │                  → PR → CI → G4 → merge → closeout             │
      │  (stories parallel where independent; merge order = deps)      │
      └──────────────────────────────────────────────────────────────┘
                                     │
                          ─G5─ Release ─G6─ ─G7─ Operate ─G8─
```

The same end-to-end lifecycle rendered — program phases (top), the per-story engine nested in Build/Test,
and the operate phase that §17–§22 elaborate:

```mermaid
flowchart TD
  subgraph PROGRAM["Program lifecycle (the calendar)"]
    direction LR
    DISC["Discovery<br/>PM · BA"] -->|G0| DESIGN["Design<br/>Tech Lead · UX"]
    DESIGN -->|G1| PLAN["Plan<br/>Scrum Master · PM"]
    PLAN -->|G3| BT["Build + Test"]
    BT -->|G5| RELEASE["Release<br/>Release Mgr"]
    RELEASE -->|G6/G7| OPERATE["Operate<br/>SRE · DevOps"]
    OPERATE -->|G8| DISC
  end
  BT -.contains.-> LOOP
  subgraph LOOP["Per-story pipeline (the heartbeat) — loops, parallel where independent"]
    direction LR
    S1["BA"] --> S2["Tech Lead"] --> S3["Developer"] --> S4["Test"] --> S5["Verifier"] --> S6["Security"] --> S7["PR → CI → G4 → merge → closeout"]
  end
  OPERATE -.->|"§17 release · §18 change · §19 SRE · §20 incident · §21 enhance · §22 maintain"| OPS["Operational lifecycles"]
```

Conformance and fixture suites (§10) run continuously across the Build/Test loop and **gate the
release** at G5/G6, not each individual merge.

---

## 6. Checklists

**Story ready to enter the pipeline (Definition of Ready):** traced to an FR · acceptance criteria
present and testable · test approach named · design ref linked · no blocking RAID entry.

**Story ready to merge (Definition of Done):** code + unit tests + CI green + role-reviewed +
security-clean + docs/Data-Dictionary/API-Spec updated + traceability updated + acceptance criteria
demonstrably met.

**Release ready (G5/G6 entry):** all merged stories test-exited · conformance + fixture suites green ·
G5 verdict recorded · migrations named with rollback · rollback rehearsed · blast radius + comms drafted.

---

*Trailer.* Sources: `docs/program-operating-model.md` §2–§3/§9, `docs/build-execution-playbook.md`
Phases A–E, `docs/role-charters.md` §12.1, `.claude/agents/*`, `.claude/commands/gate.md`, `HANDOFF.md`.
Worked example the example story from `HANDOFF.md` §2/§8 and the fixing PR. The operate phase and its gates (G6–G8) are
elaborated in §17–§22. Diagrams added in v1.1: per-story pipeline flowchart, G0–G8 gate flowchart,
end-to-end lifecycle flowchart. Last updated 2026-08-14 (v1.1).
