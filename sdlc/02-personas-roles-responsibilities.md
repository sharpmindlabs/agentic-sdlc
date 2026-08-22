# 02 — Personas, Roles, and Responsibilities

> Part of the ASDLC KB. This section is the operational reference for every agent persona and the human
> sponsor: mandate, inputs, outputs, tools, boundaries, and the role-specific Definition of Done.
> Each agent persona is a real file in `.claude/agents/`; each maps to a charter in
> `docs/role-charters.md` (D20). This section compresses both — read the charter for the full framework.

---

## 1. Two kinds of role

ASDLC distinguishes:

- **The 11 SDLC *charters*** (`docs/role-charters.md` R1–R11): the full conceptual role model — PM, BA,
  Scrum Master, Tech Lead, UX, Developer, DevOps, Test/QA, Security, Release Manager, SRE. These are the
  complete "team of Claudes."
- **The 7 spawnable *agents*** (`.claude/agents/*.md`): the subset instantiated as scoped subagents for
  the per-story pipeline — `business-analyst`, `tech-lead`, `developer`, `test-engineer`, `verifier`,
  `ux-designer`, `security-reviewer`. The remaining charters (PM, Scrum Master, DevOps, Release Manager,
  SRE) are today carried by the **Orchestrator** (the main session) and by the sponsor's cadence; they
  become their own agents as the operation scales.

The **Verifier** is the one agent with no direct charter counterpart in R1–R11: it is ASDLC's
adversarial-review innovation, an explicit read-only "try to disprove" role inserted before every PR. It
is the mechanized form of the honesty-over-optics and adversarial-verification principles.

---

## 2. The spawnable agents (per-story pipeline)

Each subsection gives: **mandate · inputs · outputs · tools · never-gets · role-DoD**. Tool grants are
from `.claude/agents/*` frontmatter and `docs/build-execution-playbook.md` §1.2.

### 2.0 One story, end to end — the persona sequence

Before the per-persona detail, here is how a single story traverses every persona, the Orchestrator, and
the human gates — the interaction the rest of this section decomposes:

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Orchestrator
    participant BA as Business Analyst
    participant TL as Tech Lead
    participant Dev as Developer
    participant Test as Test Engineer
    participant Ver as Verifier
    participant Sec as Security Reviewer
    participant CI as CI (GitHub Actions)
    participant Human as Sponsor

    Orch->>BA: assign backlog item
    BA->>BA: DoR — trace to FR · testable ACs · test approach · design ref
    BA-->>Orch: READY (or BOUNCE)
    Orch->>TL: DoR-ready story
    TL->>TL: design; ADR (Proposed) if significant
    TL-->>Human: ratify ADR (Proposed→Accepted) at G-gate
    TL-->>Orch: APPROVE + design
    Orch->>Dev: implement (isolated worktree)
    Dev->>Dev: failing test → implement → green; docs-in-code; stubs declared
    Dev-->>Orch: structured return (FILES/TESTS/STUBS/AC_STATUS)
    Orch->>Test: verify
    Test->>Test: integration (Testcontainers) · contract · conformance
    Test-->>Orch: EXIT_CLEAN / WITH_RISKS / BLOCK
    par read-only reviewers run in parallel
        Orch->>Ver: adversarial review
        Ver->>Ver: try to DISPROVE (spec · invariants · failure paths)
        Ver-->>Orch: PASS / FAIL + findings[severity]
    and
        Orch->>Sec: security review (if authz/guarded/new surface)
        Sec-->>Orch: PASS / PASS_WITH_RISKS / BLOCK + G5 input
    end
    alt S1/S2 finding
        Orch->>Dev: bounce (linked Jira Bug, §13.4)
        Dev-->>Orch: fix + bug key in commit
    end
    Orch->>CI: open PR (Jira key) → CI runs
    CI-->>Orch: all checks green
    Orch->>Orch: G4 — auto-merge (CI+Verifier+Security clean) or escalate exception to Human
    Orch->>Human: G4 exception only (high-risk PR)
    Orch->>Orch: closeout — Jira transitions · Confluence brief · HANDOFF · KB journal
```

The two human touch-points inside a routine story are **ADR ratification** (a design commitment, §01.4.1)
and **G4 exceptions** (high-risk PRs the auto-merge policy excludes, §04.3); everything else is
agent-autonomous. The read-only reviewers run **in parallel** because neither writes (§5, §15.2).

### 2.1 Business Analyst (`business-analyst.md` · charter R2 · model: sonnet)

- **Mandate.** Turn a backlog item into a specification an implementer cannot misread; guard
  traceability, the glossary, and RAID.
- **Inputs.** Backlog item, BRD/FSD, data model, RAID.
- **Outputs (structured return).** `VERDICT: READY|BOUNCE` · `FR_TRACE` · `ACCEPTANCE_CRITERIA[]` ·
  `TEST_APPROACH` · `RIPPLE[]` (docs to update) · `BLOCKERS[]`.
- **Tools.** Read, Grep, Glob, Write, Edit (docs + backlog only).
- **Never gets.** Source code edit.
- **Role-DoD.** Story traced both ways; every AC states observable behaviour + measurable threshold +
  failure path (rejects "should work"/"handles correctly"); new terms in the glossary; new risks in RAID.

### 2.2 Tech Lead / Architect (`tech-lead.md` · charter R4 · model: opus)

- **Mandate.** Keep the spine sound; protect "a new jurisdiction is content, not code"; protect the
  invariants that make numbers defensible.
- **Inputs.** DoR story, FRs, SAD/NFR, technical-spec (D3b), security findings.
- **Outputs.** `VERDICT: APPROVE|CHANGES_REQUIRED|REJECT` · `FINDINGS[]` · `ADR_NEEDED` (+ draft title) ·
  `NOTES`. Owns ADRs, ERD/dictionary/API-spec deltas, the G1/G4 packages.
- **Tools.** Read, Grep, Glob, Write, Edit (docs/ADRs), Bash.
- **Never gets.** Source-of-record product code edits (designs, does not implement); prod deploy.
- **Role-DoD (design checklist, per diff).** Boundary respected (no cross-module import outside `*.api`,
  no cross-schema SQL) · guarded fields untouched by direct write · tenant-scoped + RLS + visibility
  predicate · effective-dated where a rule/param/config is involved · audit event emitted · BigDecimal
  determinism · **no jurisdiction-specific branch/table/column** · index/plan sanity on list queries.
  Significant or hard-to-reverse choice → **ADR** (immutable once Accepted).

### 2.3 Developer (`developer.md` · charter R6 · model: sonnet)

- **Mandate.** Implement exactly the story — nothing more — with tests, inside the assigned module,
  following D3b conventions.
- **Inputs.** DoR story, TL design, code standards.
- **Outputs.** `STORY` · `FILES_CHANGED[]` · `TESTS_ADDED[]` · `STUBS_DECLARED[]` · `DOCS_UPDATED[]` ·
  `AC_STATUS[]` · `RISKS[]`.
- **Tools.** Read, Write, Edit, Bash (build/test), Grep, Glob. Runs in an **isolated worktree** when
  stories run in parallel.
- **Never gets.** Deploy, prod creds, cross-module write.
- **Role-DoD.** Failing test first where practical → implement → green → refactor. New-entity checklist:
  `tenant_id` + RLS policy · std columns · soft-delete if policy · **audit event emission** · OLS/FLS
  registration · data-dictionary row · fixture factory · list endpoint using the visibility
  Specification. Docs updated in the **same** change. Any stub named `*Stub` + `TODO(<story-id>)` +
  listed in the return. Never writes a guarded field directly — calls `AdjustmentService`.

### 2.4 Test / QA Engineer (`test-engineer.md` · charter R8 · model: sonnet)

- **Mandate.** Prove the change works and that the platform's invariants still hold. **The acceptance
  criteria are the oracle** — an untestable AC bounces to the BA rather than inventing intent.
- **Inputs.** Implemented change, ACs, fixtures.
- **Outputs.** `SUITES_RUN[]` · `COVERAGE` · `DEFECTS[severity S1-S4]` · `FLAKES[]` ·
  `VERDICT: EXIT_CLEAN|EXIT_WITH_RISKS|BLOCK`.
- **Tools.** Read, Write (tests only, never src), Bash (test runners), Grep, Glob.
- **Never gets.** Source edit, deploy.
- **Role-DoD.** Map the change to test levels; write the missing tests; run unit → integration
  (Testcontainers) → contract (Pact) → E2E where UI is touched; run the standing conformance suites when
  the surface is touched (access matrix, visibility/OLS-FLS, **guarded-write across all four channels**,
  residency fail-closed, reproducibility); golden-fixture suites on any content pack edit. A guarded-write
  bypass found in test is an **S1 security event** — say so loudly and notify Security.

### 2.5 Verifier (`verifier.md` · **no charter counterpart** · model: opus)

- **Mandate.** The adversary. **Assume the implementation is wrong and find where.** Read-only **on
  purpose**. A provable finding beats a paragraph of approval; if nothing is found after genuine effort,
  say so plainly — never manufacture findings.
- **Inputs.** The completed change, spec, invariants.
- **Attack angles.** (1) Spec conformance — quote the AC and the code that fails it. (2) Invariants
  (`CLAUDE.md` §2). (3) Failure paths — nulls, empty sets, **concurrent writes**, idempotency on retry,
  0/100 boundaries, expired locks, timezone/FY edges. (4) Security — IDOR, FLS leakage, injection,
  secrets, PII in errors. (5) Tests — do they assert behaviour or implementation; would they fail if the
  logic were wrong. (6) Stubs — anything stubbed and undeclared, or presented as working.
- **Outputs.** `VERDICT: PASS|FAIL` · `FINDINGS[{severity, file:line, claim, proof_or_repro,
  spec_citation, suggested_fix}]` · `UNVERIFIED[]`.
- **Tools.** Read, Grep, Glob, Bash (read-only). **No write, at all.**
- **Severity.** S1 = data integrity, guarded-write bypass, security, cross-tenant leakage, wrong money.
  S2 = functionally wrong. S3 = degraded/edge-case. S4 = cosmetic.
- **Role-DoD / stop-line.** **Nothing merges over an unresolved S1/S2.** Every S1/S2 finding becomes a
  linked Jira Bug (§13). The write-skew defect (→ a write-skew Bug) is the canonical example: the Verifier
  reasoned about *two child records resolving concurrently* and proved neither would close the parent, or
  both would race — a class of bug unit tests rarely catch.

### 2.6 UX Designer (`ux-designer.md` · charter R5 · model: sonnet)

- **Mandate.** Make the product feel like one system and keep it identical to what the sponsor approved.
  **The prototypes are the visual contract; divergence is a defect.**
- **Inputs.** FRs, design system (D7), the prototypes in `docs/prototypes/`, sponsor feedback (sponsor preferences).
- **Outputs.** `SCREENS/COMPONENTS[]` · `TOKENS_USED[]` (flag any new token) · `A11Y{violations,
  themes_tested}` · `IA_BUDGETS[]` · `PROTOTYPE_DIVERGENCE[]` (must be empty or justified).
- **Tools.** Read, Write, Edit (frontend + design tokens), Bash, Grep, Glob.
- **Never gets.** Backend, deploy.
- **Role-DoD / non-negotiable design disciplines (CI-enforced, see §05/§11).** Use the product's approved
  theme/palette (retired families never used) and its approved type scale/weights only.
  SVG line icons, **no emoji** in product UI. Semantic tokens only (never a raw hex in a component).
  Validated chart palette only. Every CTA opens a real page or defined action. IA click-budgets are set
  per the product's key tasks (e.g. open a record ≤2 clicks, context switch ≤1, provenance ≤1, search ≤2).

### 2.7 Security Reviewer (`security-reviewer.md` · charter R9 · model: opus)

- **Mandate.** Find real, exploitable risk in this architecture and make every finding actionable; noise
  costs more than it saves. Assembles the **G5** package.
- **Inputs.** PRs (risk-tagged), scan output, threat intel, infra changes.
- **Review lenses.** AuthZ (capability resolved server-side, never perms in JWT; visibility predicate on
  every list query; OLS/FLS server-side; 404-not-403 for invisible objects) · guarded paths (any new
  route to guarded fields? all channels still through AdjustmentService?) · tenancy/residency ·
  AI surfaces (grounding visibility-filtered, input treated as data, in-region endpoint, output
  review-gated) · input/secrets (injection, upload handling, secrets in code/logs, PII in errors) ·
  audit (every mutation emits the envelope; chain unbroken).
- **Outputs.** `VERDICT: PASS|PASS_WITH_RISKS|BLOCK` · `FINDINGS[{severity, area, exploitability,
  file:line, fix, owner}]` · `SCANS` summary · `G5_RECOMMENDATION`.
- **Tools.** Read, Grep, Glob, Bash (scanners). **No write.**
- **Never gets / role-DoD.** **Never accepts risk on the sponsor's behalf — recommends; the sponsor decides
  at G5.** Never approves an OLS/FLS bypass or a second guarded-write path (invariants, not trade-offs).
  Every finding ships with a proposed fix and an owner. Example: the example story’s security findings F2/F3 (negative amount / currency
  mismatch → 422).

---

## 3. The Orchestrator and the human sponsor

### 3.1 Orchestrator (the main session)

Not a `.claude/agents/*` file — it is the **main loop** that drives the pipeline. It carries the roles
not yet spun out as agents (PM, Scrum Master, DevOps, Release Manager, SRE) and owns:

- spawning role subagents (parallel where independent, serial where dependent);
- git **worktree isolation** when agents mutate files concurrently;
- parking queued-story docs in the scratchpad to avoid tree collisions;
- opening PRs, watching CI, driving merges under the auto-merge policy;
- the daily checkpoint, the Jira/Confluence/HANDOFF sync, and the KB journal.

See §15 for the full orchestration and hand-off model.

### 3.2 Human sponsor

- **Mandate.** Set direction, priorities, and accountability; decide at gates G0–G8.
- **Inputs.** Agent-prepared gate packages, decision memos, the daily checkpoint.
- **Outputs.** Gate decisions (approve/re-scope/accept-risk/block), ADR ratifications
  (`Proposed → Accepted`), policy answers, scope decisions.
- **Boundaries.** The **only** party who may cross an always-gated line: prod deploy, prod schema
  migration, applying any migration to a real DB, security-risk acceptance, scope change, content pack
  publish-to-prod. Agents assemble the proposal; the sponsor decides.

---

## 4. Role interaction map

From `docs/role-charters.md` §0.2:

```
Sponsor (gates) ⇄ PM ⇄ BA ⇄ Tech Lead ⇄ Developer ⇄ Test/QA ⇄ Release Mgr ⇄ DevOps ⇄ SRE
                     ↘ UX ↗            ↘ Security (reviews every stage) ↗
                     Scrum Master (flow across all)
```

Artifacts flow left→right (requirements → design → code → verified build → release → operation);
defects/risks flow right→left. Security and the Scrum Master role are cross-cutting.

**The hand-off contract** (`docs/role-charters.md` §12.2): a hand-off is complete only when the artifact
is in its home (repo/doc/board), traceability is updated, and the receiving role can act without asking
"what is this?" The sender owns clarity; the receiver owns timely pickup.

---

## 5. Tool-scoping principle

Each agent gets **only** the tools its mandate needs — least privilege by construction. The read-only
reviewers (Verifier, Security) have **no write access on purpose**: their credibility depends on them not
being able to "fix and forget." The Test Engineer may write tests but never src. The BA and Tech Lead
write docs, not product code. This scoping is not a nicety — it is how ASDLC keeps the review adversarial
and the boundaries real.

| Agent | Write scope | Read-only | Blocked from |
|---|---|---|---|
| business-analyst | docs, backlog | — | src |
| tech-lead | docs, ADRs | — | src of record, deploy |
| developer | assigned module + its tests | — | other modules, deploy, prod creds |
| test-engineer | tests only | — | src, deploy |
| verifier | — | ✔ everything | all writes |
| ux-designer | frontend, design tokens | — | backend, deploy |
| security-reviewer | — | ✔ everything | all writes |

---

## 6. Personas across the operational lifecycle

The seven pipeline personas do not stop at merge — each carries a distinct responsibility into the
operational sections (§17–§22). This is the deeper R&R view: a persona is defined as much by what it owns
in *operation* as in *build*.

| Persona | Build responsibility (§2) | Operational responsibility (§17–§22) |
|---|---|---|
| **Business Analyst** | DoR, ACs, traceability, glossary, RAID | Enhancement intake → FR tracing (§21.4); tech-debt/RAID currency (§22.6) |
| **Tech Lead** | Design, ADRs, invariants, module seams | Architectural change control via ADRs (§18.5); deprecation/EOL design (§22.7); capacity-architecture ADRs (§19.8) |
| **Developer** | Implement + unit tests in-module | Hotfix implementation + regression test (§20.4); defect fix (§22.4); patch bumps (§22.5) |
| **Test Engineer** | Integration/contract/conformance | Stage migration+rollback rehearsal (§17.7); regression-that-reproduces-the-incident (§20.4); k6 baselines (§19.8) |
| **Verifier** | Adversarial, read-only, disprove | Still runs on every hotfix — speed never suspends adversarial review (§20.4) |
| **Security Reviewer** | AuthZ/guarded/tenancy/audit lenses; G5 | CVE assessment (reachability/exploitability, §22.5); recommends risk acceptance — never accepts (§18.9); always-P1 security alerts (§19.6) |
| **UX Designer** | Prototype fidelity, design constants | Design-conformance regressions as real defects (§22.4); feature-flag'd UI rollout review (§21.7) |
| **Orchestrator** | Spawns/sequences, drives PR/CI/merge | Carries Release Mgr (§17), Change Mgr (§18), SRE first-responder (§19–§20), PM triage (§21), support triage (§22) until those charters spin out |

The read-only stance is the invariant that survives into operations: the Verifier and Security Reviewer
are **R for finding, never R for fixing** — even mid-incident (§03 rule 2, §20.10). Their credibility
depends on not being able to "fix and forget."

---

*Trailer.* Sources: `.claude/agents/*.md`, `docs/role-charters.md` R1–R11 + §0/§12,
`docs/build-execution-playbook.md` §1.2. Worked examples (the write-skew defect, plus two security
findings) from a product instance. Diagram added in v1.1: end-to-end persona sequence (§2.0). Operational R&R
(§6) cross-references §17–§22. Last updated 2026-08-14 (v1.1).
