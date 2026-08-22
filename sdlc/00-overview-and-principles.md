# 00 — Overview and Principles

> Part of the ASDLC KB. Read `README.md` first. This section defines *what* ASDLC is, *why* it exists,
> how it differs from a traditional SDLC, the HITL philosophy, and the ten core principles that every
> later section elaborates.

---

## 1. What ASDLC is

**ASDLC (Agentic Software Development Life Cycle)** is a method, authored by Prabhu Balakrishnan (Principal Architect), for building
enterprise-grade software in which **AI agents perform every role of the software lifecycle** — Product
Manager, Business Analyst, Tech Lead/Architect, UX Designer, Developer, Test/QA Engineer, Security
Engineer, DevOps, Release Manager, SRE — and **humans set direction and decide at defined
Human-In-The-Loop (HITL) gates**. It is the operating philosophy stated in
`docs/program-operating-model.md` §0, made concrete and enforceable.

The one-line thesis (from `docs/build-execution-playbook.md`): *requirements are already executable
specifications; agents turn each requirement into code and tests; hooks and CI turn the guardrails into
walls; humans decide at gates. Nothing needs re-deriving — only executing.*

ASDLC is not "use an LLM to write some code." It is a full governance model:

- a **per-story agent pipeline** where each SDLC role is a separately-scoped subagent
  (BA → Tech Lead → Developer → Test Engineer → Verifier → Security Reviewer → PR → CI → merge →
  closeout);
- a **gate model** (G0–G8) where a named human approves every high-consequence step;
- **mechanized guardrails** — the invariants that make the numbers defensible are enforced by hooks and
  CI, not by good intentions;
- **traceability by construction** — every change chains requirement → spec → ticket → branch → PR →
  test → release;
- **honest hand-off** — a living `HANDOFF.md`, a KB, and structured returns let a fresh agent or human
  inherit the current truth without archaeology.

---

## 2. Why it exists

Three forces make a disciplined agentic method necessary rather than optional:

1. **Speed without a method produces unreviewable, undefendable output.** Agents can generate large
   volumes of code quickly. In a high-consequence domain — where the output is **figures a client will
   file with an authority and defend under audit**, or any decision that must withstand scrutiny —
   "it compiles and the tests pass" is not enough —
   the numbers must be *defensible*: reproducible, provenance-bearing, and produced only through
   sanctioned paths. The method exists to make speed safe.

2. **Agents are fallible in specific, catchable ways.** They hallucinate a jurisdiction branch, forget
   an audit emission, write a guarded field directly, or present a stub as finished. ASDLC answers each
   failure mode with a specific control: an adversarial Verifier whose only job is to *disprove*; hooks
   that block guarded-write bypasses at authoring time; a CI job that fails on the same class of bug; a
   stub-disclosure protocol.

3. **Accountability must stay human.** Regulatory, contractual, and reputational accountability cannot be
   delegated to an agent. HITL keeps a named human (the sponsor) as the decider on everything
   irreversible or high-consequence, on a fully-reasoned, agent-prepared proposal.

---

## 3. Agentic vs. traditional SDLC

| Dimension | Traditional SDLC | ASDLC |
|---|---|---|
| Who does the work | Human specialists per role | **Agents** per role, each a scoped subagent with its own toolset |
| Parallelism | Bounded by headcount | Bounded by dependency + merge-conflict analysis; agents fan out in isolated worktrees |
| Cadence | Sprints/ceremonies over weeks | **Burst mode** — an intensive multi-day build; daily checkpoint replaces ceremonies |
| Review | Human peer review | **Adversarial Verifier** (read-only, tries to disprove) + Security Reviewer, both agents; human at G4/G5 |
| Guardrails | Convention + human vigilance | **Mechanized** — hooks block at authoring, CI fails the build, ArchUnit fails on drift; three independent mechanisms per invariant |
| Traceability | Manual, often lossy | **By construction** — Jira key in branch/PR/commit; requirement→FR→story→PR→test chain |
| Hand-off | Tribal knowledge, standups | `HANDOFF.md` + structured agent returns + this KB; a fresh session inherits current truth |
| Accountability | Distributed across a team | **Concentrated at HITL gates** on a named human |
| Source of truth | Often the running system + people | **The docs** — normative docs are law; reality diverging from a doc is a defect in one or the other |

**What does *not* change.** ASDLC keeps every enterprise discipline a mature SDLC has: architecture
decision records, effective-dated schema, expand-contract migrations, contract tests, conformance
suites, threat models, SLOs, change control, rollback rehearsal. Agents execute these disciplines; they
do not replace them. The method is *more* rigorous than a typical human process precisely because agent
speed would otherwise outrun human review.

---

## 4. The HITL philosophy

**"AI proposes, human disposes."** (`docs/program-operating-model.md` §0.2.) The principle operates at
the *program* level, not just inside the product. Every gate is a human decision on a Claude-prepared,
fully-reasoned proposal. The human is never asked to originate the analysis — the agent assembles the
options, the recommendation, the trade-offs, and the reversibility assessment — but the human always
makes the call on anything that is:

- **irreversible or hard to reverse** (a prod deploy, a schema migration applied to a real DB), or
- **high-consequence** (accepting a security risk, a scope change, publishing a content pack to prod).

Conversely, agents act **autonomously** on the **low-risk and reversible**: docs, non-prod CI, low-risk
PRs under the ratified merge policy, test environments. The boundary between the two — the
**auto-vs-gated policy** — is itself a human-ratified artifact (`docs/release-change-mgmt.md` §1,
ratified 2026-08-11). See §04 of this KB for the full list and the escalation procedure.

The governing tie-breaker, stated in `CLAUDE.md` §5 and every role charter: **when unsure, treat as
gated.**

---

## 5. The ten core principles

These are the invariants of the *method*. (The invariants of the *product* — guarded writes, config-not-
code, effective-dating, tenancy, audit, module boundaries, determinism — are in `CLAUDE.md` §2 and
detailed in §05 of this KB.)

1. **AI proposes, human disposes.** Every high-consequence step is a human decision on an agent-prepared
   proposal. When unsure, treat as gated.

2. **Documentation-as-code, single source of truth.** Every artifact is versioned, cross-referenced,
   and traceable (BRD → FSD → story → code → test → release). No fact lives in two places; others
   cross-reference, never copy. A role that finds reality diverging from a doc **stops** and fixes the
   doc (if it owns it) or raises to the owner — it never codes around the doc silently.

3. **Guardrails are walls, not signs.** Every non-negotiable invariant is mechanically enforced by at
   least one hook and one CI check, and where possible three independent mechanisms (hook + ArchUnit +
   DB constraint). Prompts express intent; hooks and CI enforce it. Agents must never route around a
   guardrail — if a hook seems wrong, stop and report it.

4. **Traceability or it didn't happen.** Every work item carries its chain both ways. A requirement that
   exists only in chat does not exist; a story that cannot be traced to an FR does not enter work; a
   commit that does not reference its Jira key is incomplete.

5. **Adversarial verification.** Before any PR, a read-only Verifier agent tries to *disprove* that the
   change meets spec and invariants. A finding it can prove is worth more than a paragraph of approval.
   **Nothing merges over an unresolved Verifier S1/S2.**

6. **Determinism and reproducibility over cleverness.** Money and percentages use BigDecimal +
   HALF_EVEN, never floats. Filed claims never recompute. A snapshot re-run is value-identical; a form
   re-render is byte-identical. Decisions (ADRs), changes (change log), and runs (CI, deploys) are
   recorded with provenance.

7. **Honesty over optics.** Real-vs-stubbed is always reported truthfully. A stub is named `*Stub`,
   registered, carries a `TODO(<story-id>)`, and is disclosed in the agent's return and the daily
   checkpoint. A red status reported early beats a green status corrected late.

8. **Small, isolated, reversible units of work.** One story at a time through the pipeline; short-lived
   branches; small PRs (~400 lines where feasible); one migration per story; parallel work isolated in
   git worktrees so agents never collide on the same files.

9. **Escalate rather than guess.** Blocked for ~30 minutes, or facing a decision outside the role's
   charter → write a decision memo (context · options · recommendation · consequences) and raise it.
   Never guess on high-consequence items.

10. **The hand-off is part of the work.** `HANDOFF.md` is updated at every story merge and before any
    stop; agent returns are structured; the KB is kept current. A stale hand-off note is treated as a
    defect. The next person — human or a fresh agent session — must inherit the current truth without
    asking "what is this?"

---

## 6. How the principles show up downstream

| Principle | Where enforced / elaborated |
|---|---|
| AI proposes, human disposes | §01 gates, §04 HITL, the `/gate` command |
| Docs single source of truth | §13 governance, `docs/README.md`, `CLAUDE.md` §1 |
| Guardrails are walls | §05, `.claude/hooks/*`, `.github/workflows/ci.yml`, ArchUnit tests |
| Traceability | §12, §13, the Jira-key-in-branch/PR/commit rule |
| Adversarial verification | §02 Verifier persona, `.claude/agents/verifier.md` |
| Determinism/reproducibility | §05, §07, `CLAUDE.md` §2.3/§2.7 |
| Honesty over optics | §02 stub protocol, §14 checkpoint, the `/checkpoint` command |
| Small isolated units | §12 branching, §15 orchestration |
| Escalate rather than guess | §04 escalation/decision-memo |
| Hand-off is the work | §15, `HANDOFF.md` |

---

*Trailer.* Sources: `docs/program-operating-model.md` §0–§4, `docs/build-execution-playbook.md`,
`docs/role-charters.md` §0, `CLAUDE.md` §2/§5. Last updated 2026-08-14 (v1.0).
