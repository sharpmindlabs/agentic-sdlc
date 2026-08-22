# 20 — Incident Management and Production-Issue Resolution

> Part of the ASDLC KB — Operations, Support & Release (§17–§22). **The production-issue-resolution
> playbook in Agent-First terms.** The severity/priority matrix, the detect → declare → triage → mitigate
> → resolve → RCA → postmortem lifecycle, how a **hotfix** runs an expedited version of the build
> pipeline, the **human gate on every prod-touching action**, the blameless postmortem template, and how
> findings feed the preventive backlog. Normative sources: `docs/sre-runbook.md` (D15) §5–§7,
> `docs/release-change-mgmt.md` (D16) §9, `docs/program-operating-model.md` §3 (G8). Builds on §19 (SRE),
> §18 (emergency change), §17 (rollback), §13 (defect→bug rule).

---

## 1. What an incident is (and how it differs from a defect)

- A **defect** is a wrongness caught *before* prod — by the Verifier, Security Reviewer, or Test Engineer
  inside the pipeline. It becomes a linked Jira **Bug** and is fixed before merge (§13.4, the defect→bug
  rule). Worked examples: a write-skew defect → a linked Bug → its fixing PR; an ORM column-mapping defect
  → a linked Bug (caught only in CI).
- An **incident** is a wrongness that reaches *running production* — a cell down, an SLO fast-burn, a
  security or integrity invariant broken, a filing-blocking failure. It is detected by monitoring or a
  report, declared with a severity, and driven to resolution and a postmortem.

The through-line: **both become tracked, auditable work with provenance.** A defect becomes a Bug in the
pipeline; an incident becomes an incident record → a postmortem → preventive backlog items (§9). Nothing
is absorbed into a comment that ages out.

> **The Agent-First stance.** Claude-as-SRE is the always-on first responder that triages, correlates,
> and executes *reversible* mitigations, and prepares the narrative. **A named human (the sponsor) is the
> incident sponsor** and decides every irreversible, prod-touching remediation. This is the same HITL line
> as the whole method (§04) — sharpest here, because an incident tempts speed over gates.

---

## 2. Severity / priority matrix

From D15 §5.1. Severity drives response urgency, cadence, and how much human involvement is mandatory:

| Sev | Definition | Examples | Response | Human involvement |
|---|---|---|---|---|
| **P1** | Cell down · data-integrity or security invariant broken · residency breach · filing-blocking at a deadline | Audit-chain verification failure, guarded-write bypass, cell outage in filing season | Immediate, 24×7; status page; update every 30 min | **Sponsor engaged immediately; all mitigations human-approved** |
| **P2** | Major degradation · SLO fast burn · redundancy lost | Fast burn, Postgres failover needed, Kafka broker loss with lag | Page on-call; hourly updates | Sponsor informed; **irreversible steps approved** |
| **P3** | Minor degradation · workaround exists | Channel delivery failures, search lag | Business hours | Ticket review |
| **P4** | Cosmetic / informational | Cost anomaly | Backlog | None |

The three **always-P1** classes are the invariants-as-walls (§05, §19.6): a broken **audit chain** (SLO-7
has no error budget), a **guarded-write bypass**, and a **residency breach** — each engages Security
immediately and is treated as a potential security event until proven otherwise, *even if the attempt was
fully blocked.*

---

## 3. The incident lifecycle

Detect → Declare → Triage → Mitigate → Resolve → RCA → Postmortem. The detailed flow:

```mermaid
flowchart TD
  DET["DETECT<br/>alert (Alertmanager) or report"] --> DECL["DECLARE<br/>auto-open incident record:<br/>id · sev · cell · start time"]
  DECL --> TRI["TRIAGE (Claude-SRE)<br/>first question: WHAT CHANGED?<br/>Argo syncs · Unleash audit · content pack publishes · traces"]
  TRI --> BR{"Blast radius?<br/>one cell (NFR-13)?"}
  BR --> HYP["Form hypothesis + root-cause candidate"]
  HYP --> REV{"Reversible mitigation<br/>pre-approved?"}
  REV -->|yes| LEVER["Agent executes ordered lever (§17.10):<br/>kill-switch → canary retract → Argo revert"]
  REV -->|"no — needs new code or irreversible act"| PATH{"Which path?"}
  PATH -->|"config/flag/repoint"| EXP["Emergency change (§18.6)<br/>expedited G7 — human go"]
  PATH -->|"code fix needed"| HF["HOTFIX pipeline (§4)<br/>expedited build pipeline"]
  PATH -->|"failover / schema rollback / data fix"| GATE["Human-gated prod action (§5)<br/>expedited G7 — human go"]
  LEVER --> VER["VERIFY: impact stopped?<br/>SLO recovering? audit-chain green?"]
  EXP --> VER
  HF --> VER
  GATE --> VER
  VER -->|no| TRI
  VER -->|yes| RES["RESOLVE<br/>service restored, incident record updated"]
  RES --> RCA["RCA (root cause, blameless)"]
  RCA --> PM["POSTMORTEM (§7)<br/>drafted &lt;48h → G8 sign-off"]
  PM --> BACK["Action items → preventive backlog (§9)<br/>Jira, tagged postmortem"]

  classDef p1 fill:#F5ECEC,stroke:#B85A8C,stroke-width:2px;
  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class EXP,HF,GATE gate;
```

**Mitigate before you fix.** The lifecycle *always* prefers stopping the impact with the most reversible
lever (§17.10) over shipping a fix — a kill-switch in seconds beats a hotfix in an hour. Root-causing and
the real fix can then proceed without the pressure of a live outage.

---

## 4. A hotfix is an expedited build pipeline (not a shortcut around it)

When mitigation needs *new code* (not just a flag or a repoint), the fix runs the **full per-story
pipeline (§01.2), compressed in time but not in discipline.** A hotfix is a story with a Bug ticket, run
fast — it is emphatically **not** a hand-edit pushed to prod.

```mermaid
flowchart LR
  INC["Incident RCA<br/>identifies code fix"] --> BUG["Open Jira Bug<br/>(defect→bug rule, §13.4)"]
  BUG --> TL["Tech Lead<br/>(minimal design; ADR only if architectural)"]
  TL --> DEV["Developer<br/>smallest viable fix + regression test"]
  DEV --> TEST["Test Engineer<br/>targeted suite + the regression that reproduces the incident"]
  TEST --> VER["Verifier + Security<br/>(read-only, adversarial — still runs)"]
  VER --> PR["PR (Bug key in title) → CI green"]
  PR --> G4{"G4 auto-merge<br/>CI+Verifier+Security clean"}
  G4 --> REL["Expedited release (§17)<br/>build-once, promote by tag"]
  REL --> G7{"G7 EXPEDITED (§18.6)<br/>human go — compressed proposal"}
  G7 --> PROD["Prod — canary if time allows"]
  PROD --> VERIFY["Verify fix resolves incident"]

  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class G4,G7 gate;
```

What stays even under hotfix pressure (the non-negotiables, D16 §9.5):

- **A Bug ticket** — the fix is tracked, not silent (§13.4).
- **A regression test that reproduces the incident** — so the same failure cannot recur unnoticed. This is
  the incident's most durable output: the ORM-mapping defect lesson became operating knowledge *and*
  a test, so `be:build`/CI now catch its class (§10.4).
- **The Verifier and Security still run** — read-only, adversarial. Speed does not suspend adversarial
  verification; a bad hotfix is how one incident becomes two.
- **The human go on the prod step** — G7 expedited (§18.6). Compressed proposal, verbal go captured
  verbatim, but the human still authorizes the irreversible act.
- **Change record + guarded-write + audit + residency discipline** — never bypassed.

If the fix cannot be made expand-contract safe or the change is genuinely large, it is **not** a hotfix —
mitigate with a lever (§17.10) and route the real fix through the normal train.

---

## 5. The human gate on every prod-touching action

The incident context is exactly where the autonomy line is most load-bearing. Reversible diagnostics and
lever-pulls on non-prod are agent-autonomous; **every irreversible, prod-mutating remediation is human-
gated** (D15 §5, §04.2.2). The mechanization holds even mid-incident: `guard_infra.py` blocks
`argocd sync`, `kubectl` against a cluster, `helm upgrade`, `flyway migrate`, `tofu apply` from an agent
session (§04.2.3) — there is no "emergency override" that lets an agent cross the line.

| Remediation | Autonomy | Gate |
|---|---|---|
| Correlate deploys/flags/traces; snapshot dashboards | Agent-autonomous | — |
| Flag kill-switch / canary retract (on the running system) | Prepared by agent; **human go on prod** | expedited G7 |
| Argo revert to previous revision (prod) | Prepared by agent; **human go** | expedited G7 |
| **Postgres failover / replica promotion** | Prepared by agent; **human-approved** | **always gated** |
| **Schema-change rollback / any migration on a real DB** | Prepared by agent; **human-approved** | **always gated** |
| **Production data fix** | Prepared by agent; **human-approved** | **always gated** |
| Widening a LiteLLM model allowlist / residency scope | **Never during an incident** — that is a gated change | gated change, not a mitigation |

The last row is a real trap the runbook calls out (D15 §6.7): under pressure, "just widen the allowlist"
looks like a fix — it is a residency-scope change and is **never** done as an incident mitigation. The
guardrail and the discipline agree.

---

## 6. The full incident sequence (monitoring → human → triage → fix → gated hotfix → verify)

```mermaid
sequenceDiagram
    autonumber
    participant Mon as Monitoring
    participant SRE as Claude-SRE<br/>(triage)
    participant Human as Incident sponsor
    participant Dev as Developer agent<br/>(fix)
    participant Ver as Verifier + Security
    participant CI as CI / Release
    participant Prod as Prod cell

    Mon->>SRE: P1 alert → incident auto-opened (sev, cell, start)
    SRE->>Prod: triage — "what changed?" (Argo/Unleash/content pack history, traces)
    SRE->>Human: declare P1; impact + hypothesis; propose mitigation
    Human-->>SRE: approve reversible lever (kill-switch / retract)
    SRE->>Prod: execute lever → impact stopped (mitigated, not fixed)
    Note over SRE,Human: service restored; now root-cause + real fix
    SRE->>Dev: open Jira Bug (RCA → code fix needed)
    Dev->>Dev: smallest viable fix + regression test reproducing the incident
    Dev->>Ver: hand off for adversarial + security review (still runs)
    Ver-->>Dev: PASS (or S1/S2 → bounce)
    Dev->>CI: PR (Bug key) → CI green → G4 auto-merge
    CI->>Human: expedited G7 — compressed release proposal
    Human-->>CI: final go (captured verbatim in change record)
    CI->>Prod: deploy (canary if time allows); Flyway only if human-gated migration go
    Prod-->>SRE: verify fix resolves incident; SLO steady; audit-chain green
    SRE->>Human: resolve; draft postmortem <48h → G8 sign-off
    SRE->>SRE: action items → preventive backlog (Jira, tagged postmortem)
```

Two distinct human interactions appear: the **mitigation go** (stop the bleeding) and the **G7 expedited
go** (ship the fix). Between them, the fix runs a real, adversarially-reviewed pipeline. The human is in
the loop twice and both times on the irreversible act — never on the investigation.

---

## 7. Blameless postmortem (template)

Blameless, always, for every P1/P2 (P3 optional). Claude-SRE drafts within 48h; the incident sponsor
signs off at **G8** — timeline + root cause + actions is exactly what G8 reviews (operating-model §3, D15
§7).

```
# Postmortem — <incident-id> — <short title>
Severity: P1|P2   Cell: <cell>   Duration: <detect→resolve>   SLO budget consumed: <mins / %>

## 1. Summary
One paragraph, impact in USER/TENANT terms (not internal jargon): who was affected, how, for how long.

## 2. Timeline (UTC)
Every action with ACTOR (Claude-role or human) and RATIONALE.
  HH:MM  <what happened / what was done>  — <actor>  — <why>
  … detect → declare → triage → mitigate → resolve …

## 3. Root cause(s)
Technique-agnostic (5-whys / causal). Contributing factors welcome. NO BLAME — systems and
processes, never people or a specific agent run. "What made this possible and undetected?"

## 4. What went well / what went poorly / where we got lucky
Honest, specific. "Where we got lucky" surfaces latent risk before it bites.

## 5. Action items
Each: OWNER (role) · DUE DATE · CLASS ∈ {prevent, detect-faster, mitigate-faster}.
Each becomes a Jira item tagged `postmortem` (§9).

## 6. SLO / error-budget accounting
Budget consumed; did the budget policy (§19.3) trip? Freeze recommendation?

## 7. Links
Incident record · change records implicated · PRs / Bug keys · ADR (if an architectural
decision resulted) · the regression test added.
```

**Blameless is structural, not polite.** In an Agent-First model the actor is often *a Claude role run*,
not a person — so blame is doubly pointless and doubly tempting to skip. The postmortem asks *what made
the failure possible and undetected* (a missing guardrail, an un-probed failure path, a gap in a
conformance suite), because the answer is a **new wall** (§05), not a reprimand.

---

## 8. Worked examples (from a product instance)

The method's defect/incident machinery is not hypothetical — a product instance already exercised it:

- **A concurrent-close write-skew (caught pre-prod → a write-skew Bug → its fixing PR).** The Verifier reasoned about
  *two child records resolving concurrently*, proved neither would close the parent (or both would race),
  logged it as a linked Bug, and it was fixed with a **pessimistic parent row-lock** before merge. Had it
  reached prod it would have been a P2 data-consistency incident; the adversarial Verifier turned a
  would-be incident into a pre-merge Bug — the cheapest place to catch it (§01.2.3, §13.4).
- **an ORM column-mapping defect (CI-only) (caught in CI → an ORM-mapping Bug).** A `@Column` with no explicit
  name derived `basis_json`, failing Hibernate schema-validation against the DDL — **invisible to
  `be:build`, caught only by the CI integration job**. Fixed with an explicit `@Column(name=…)`; the
  lesson was promoted into `HANDOFF.md` §8 operating knowledge (a *detect-faster* action) so its class is
  caught early forever (§10.4, §13.4).

Both illustrate the postmortem action classes: the write-skew defect was a *prevent* (a row-lock closes the race);
the ORM-mapping defect was a *detect-faster* (rely on the CI integration gate, and encode the lesson). Every incident's
best output is a change to the walls or the tests that makes its class impossible or cheap to catch next
time.

---

## 9. Findings feed the preventive backlog

Postmortem actions are not a document that ages out — they are **tracked backlog work** (D15 §7):

```mermaid
flowchart LR
  PM["Postmortem action items<br/>(prevent / detect-faster / mitigate-faster)"] --> JIRA["Jira items tagged 'postmortem'<br/>(Bugs or Stories, traced in D17)"]
  JIRA --> DOR["DoR → per-story pipeline (§01.2)"]
  DOR --> MERGE["Merged fixes / new guardrails / new conformance tests"]
  MERGE -.->|"closes the class"| WALLS["Stronger walls (§05)"]
  JIRA --> REPORT["SRE reports open actions at each G3 gate"]
  REPORT --> BLOCK["Overdue P1 actions BLOCK the cell's next non-essential release (§17, D16 §3)"]
```

- Actions become Jira items tagged `postmortem`, traced in the traceability matrix (D17).
- The SRE role **reports open postmortem actions at each G3 sprint gate**; **overdue P1 actions block the
  cell's next non-essential release** (D16 §3 checklist) — an unclosed reliability action has real
  cadence teeth.
- ADR-worthy findings go to the ADR log (D4) as a new decision (§18.5).
- **Emergency-change frequency is a standing CAB metric** (§18.6): a rising rate of hotfixes/emergencies
  is itself a reliability signal that feeds a reliability review.

---

## 10. RACI — incident / production-issue resolution

Columns: SRE (Orch-carried) · Developer (Dev) · Tech Lead (TL) · Verifier (Ver) · Security Reviewer (Sec) ·
DevOps (Orch-carried) · Human sponsor (Human).

| Activity | SRE | Dev | TL | Ver | Sec | DevOps | Human |
|---|---|---|---|---|---|---|---|
| Detect + declare (open incident record) | **R/A** | I | I | | I | C | I |
| Triage — "what changed?" + hypothesis | **R/A** | C | C | | C | C | I |
| Execute reversible mitigation (lever, non-prod) | **R/A** | I | C | | C | R | I |
| **Mitigation touching prod (kill-switch/retract/revert)** | R(prep) | | C | | C | R(prep) | **A** |
| **Failover / schema rollback / prod data fix** | R(prep) | C | R(design) | | C | R(prep) | **A** |
| Open Bug for the fix (defect→bug) | R | **R** | C | I | C | | I |
| Implement hotfix + regression test | I | **R** | C | I | I | | A |
| Adversarial + security review of hotfix | | I | I | **R** | **R** | | A |
| **Expedited G7 deploy of hotfix** | R(prep) | | C | | C | R(prep) | **A** |
| Verify resolution (SLO steady, audit-chain green) | **R/A** | C | C | | C | R | I |
| Draft blameless postmortem | **R** | C | C | C | C | C | A |
| **G8 postmortem sign-off + accept actions** | R | | C | | C | | **A** |
| Track actions → preventive backlog | **R/A** | R | C | | C | | I |

Exactly one **A** per row; the sponsor is **A** on every prod-touching and every gate row. The Verifier and
Security remain **R** for *reviewing* the hotfix and never **R** for the fix itself — the read-only stance
holds even in a hotfix (§03 rule 2).

---

## 11. Honest state

- **Real today:** the defect→bug machinery (the write-skew defect, the ORM-mapping defect are real); the severity model and postmortem
  discipline as ratified artifacts; the guardrail walls that make the always-P1 classes detectable; the
  expedited-pipeline discipline (a hotfix is a fast story, not a hand-edit).
- **Aspirational / not-yet-built:** automated incident-record auto-open on P1/P2, a live status page, 24×7
  human pager rotation, and the audit-chain *continuous* verification job at prod scale are **designed**
  (D15 §4/§5) but not fully stood up in the burst. The *model* is practiced; the *tooling* is being built.
  Stated per honesty-over-optics (§00.7).

---

*Trailer.* Sources: `docs/sre-runbook.md` (D15) §4–§7, `docs/release-change-mgmt.md` (D16) §9,
`docs/program-operating-model.md` §3 (G8), `CLAUDE.md` §2/§5, `.claude/hooks/guard_infra.py`. Worked
examples: the write-skew defect, the ORM-mapping defect, from `HANDOFF.md` §2/§8 + §13.4. Diagrams: 4
(1 flowchart, 1 flowchart, 1 sequence, 1 flowchart) + 1 template block. Last authored 2026-08-14
(v1.1 / Agent-First Development).
