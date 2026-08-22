# 13 — Ticketing and Work Management

> Part of the ASDLC KB. The work-tracker model (epics → stories → subtasks → bugs), the defect→bug rule,
> the RAID log, the dual-numbering reality, and the knowledge-base + hand-off governance surfaces. Grounds
> in a product's hand-off note, its backlog, its RAID log, and its operating model.

---

## 1. The governance surfaces (four, kept in sync)

ASDLC governance lives on four surfaces, each with a distinct job. They are kept in sync **as work
happens, not just at merge**:

| Surface | Job | Authority |
|---|---|---|
| **Repo docs** (`docs/`) | Normative spec — what the product is | **Source of truth** |
| **Work tracker** (e.g. Jira) | Tickets — epics/stories/subtasks/bugs, transitions, links | Work tracking |
| **Knowledge base** (e.g. Confluence) | Human-readable briefs — module/flow docs, the delivery operating model | Human comms |
| **`HANDOFF.md`** (repo root) | Living "pick-up-here" note — build state, gotchas, RAID, resume steps | Current build truth |

The order of authority when they disagree: **repo docs → tracker → knowledge base → HANDOFF** for
*product* truth; but for *current build state*, `HANDOFF.md` is the freshest and the others catch up. A
stale `HANDOFF.md` is treated as a **defect**.

---

## 2. The tracker issue hierarchy

```
Epic (a module or a capability, e.g. "Supporting-modules gap closure")
  └─ Story (one unit of shippable behaviour)
       └─ Subtask ×5  (the pipeline split — see §3)
  └─ Bug (a defect found by Verifier/Security/Test, linked to its story — see §4)
```

- **Epic** = a module or a cross-cutting capability (e.g. a gap-closure epic that holds a cluster of
  supporting-module stories).
- **Story** = one unit of shippable behaviour, DoR-gated in, DoD-gated out. It runs the per-story pipeline
  (§01.2).
- **Subtask** = the pipeline split (§3).
- **Bug** = a linked defect (§4).

---

## 3. The 5-subtask pipeline split

A story's work is split into **five subtasks** mirroring the agent pipeline, so each stage is trackable:

| # | Subtask | Agent(s) | Produces |
|---|---|---|---|
| 1 | **Tech-Lead + ADR** | tech-lead | design verdict, ADR (Proposed) |
| 2 | **Developer** | developer | code + unit tests, docs-in-code |
| 3 | **Test Engineer** | test-engineer | integration/contract/conformance suites |
| 4 | **Verifier + Security** | verifier, security-reviewer | findings, G5 input |
| 5 | **DevOps + Docs + Release** | orchestrator | PR, CI, merge, closeout (tracker/KB/HANDOFF), release note |

(The BA/DoR check gates the story *into* this split; it is the story's entry condition, not a subtask.)

---

## 4. The defect→bug rule (first-class, non-negotiable)

**Any issue found by the Verifier, the Security Reviewer, or the Test Engineer becomes a linked
Bug, is then fixed, and the bug key appears in the fix commit/PR.** Verification findings are never
silently absorbed into a comment that ages out — they become tracked, auditable work.

**Example (from a product instance) 1 — a write-skew defect.** During a guarded-write story's pipeline,
the Verifier proved a **concurrent-write skew**: two related records resolving concurrently could each
read "not all siblings resolved yet" so a parent state-transition was missed (or raced). This became a
linked **Bug**, fixed with a **pessimistic row-lock** serializing the check, and merged with the bug key
in the fix. This is the canonical illustration of the whole rule: an adversarial finding → a tracked
bug → a real fix → merged with provenance.

**Example (from a product instance) 2 — an ORM column-mapping defect caught only in CI.** An ORM
`@Column` with no explicit name derived a column name that failed schema-validation against a
differently-named DDL column — invisible to the local unit build, caught only by the CI integration job.
Tracked as a linked **Bug**, fixed by an explicit `@Column(name=…)`, and the lesson promoted into the
hand-off note's operating knowledge (see §10.4).

**Severity ladder** (shared by Verifier/Test/Security): S1 data-integrity/guarded-bypass/security/
cross-tenant/wrong-money (stop-line) · S2 functionally wrong · S3 degraded/edge · S4 cosmetic. **Nothing
merges over an unresolved S1/S2.**

---

## 5. RAID log

`docs/raid-log.md` tracks **R**isks / **A**ssumptions / **I**ssues / **D**ependencies. Each entry:
ID · statement · severity/likelihood · owner · mitigation · review trigger. The BA logs new entries the
session they appear and sweeps them at review; a **blocking RAID entry fails DoR** (a story with a
blocker cannot enter the pipeline). Representative entry classes:

- **Assumption** — a statutory/configuration value is a placeholder pending SME confirmation; swapping it
  is a pure effective-dated parameter edit (no code).
- **Issue** — a time-boxed burst lands at functional-baseline depth, not production-hardened
  (sponsor-accepted).
- **Issue** — synchronous-vs-workflow-engine execution; the named remedy is a background-jobs substrate story.
- **Issue** — an interface hand-off convention or a provisional-input source resolved in a later
  Tech-Lead design.

A decision memo (§04.4) that raises a risk/issue is logged to RAID.

---

## 6. The dual-numbering reality (disambiguation matters)

A common trap: **two numbering spaces diverge**, and confusing them causes real errors:

- **Repo backlog number** — the story numbers used inside `docs/backlog-*.md`.
- **Tracker key** — the tracker issue keys, which are **not** 1:1 with the repo backlog numbers.

They map through the module Epics, but the integers differ (a repo backlog story often lands under a
higher tracker key, and a gap-closure cluster maps to one Epic with a run of consecutive story keys).

**Disambiguation convention:** always name the space explicitly (e.g. "tracker key ###" vs. "backlog
###"), and cite the pairing when both are in play. The `HANDOFF.md` board carries both columns for
exactly this reason. When you create or reference a ticket, state which space you mean.

> A KB or method-change effort should be its **own tracker ticket** — a genuinely new task, not a
> repo-backlog number reused.

---

## 7. Knowledge base + HANDOFF governance

- The **knowledge base** (e.g. a Confluence space holding the delivery operating model) holds the
  human-readable module/flow briefs. A story's closeout writes/updates its brief.
- **`HANDOFF.md`** is the living pick-up-here note. **Update it at every story merge** (move the story to
  ✅, bump "Last updated", record any new migration/ADR reference), **whenever a gotcha is learned** (add
  to the operational-knowledge section so it isn't re-discovered the hard way), **whenever a
  decision/follow-up opens or closes**, and **before you stop or hand off** (make the board and resume
  steps point cleanly at the next step, with branch names). Its update lands on `main` via a PR like any
  doc change.

The closeout of every story therefore touches all four surfaces: tracker transitions + the linked Bug(s)
resolved, the knowledge-base brief, the repo docs (dictionary/API/ADR deltas), and `HANDOFF.md`.

---

## 8. Story lifecycle in the tracker (transitions)

A typical workflow: **To Do → In Progress → In Review → Done**. The Orchestrator drives transitions as
the pipeline advances (e.g. In Progress when the Developer picks up, In Review at PR, Done at
merge/closeout). A linked Bug follows its own To Do → … → Done, closed when the fix merges.

---

*Trailer.* Grounds in a product's hand-off note, backlog, RAID log, and operating model. Worked examples
(write-skew defect, ORM column-mapping defect, gap-closure epic) are drawn from a product instance and
labelled as such. Last updated 2026-08-14 (v1.0).
