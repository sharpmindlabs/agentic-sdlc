# ASDLC Role Library — the lean-8 operating manual

**The front door to the per-role operating docs.** This directory holds the durable, executable role
profiles for the **lean-8** Agentic SDLC roster — one 20-section doc per role, each mapped to a runnable
subagent under [`../../../.claude/agents/`](../../../.claude/agents/). It sits beside the ASDLC KB
([`../README.md`](../README.md)) and under the normative charters ([`../../role-charters.md`](../../role-charters.md)).

> **When a role doc and a normative doc disagree, the normative doc wins and the role doc is the defect.**
> Every role doc carries this clause and the same 20-section template (§ *Role-doc template* below). Role docs
> *cite and compress* [`../../../CLAUDE.md`](../../../CLAUDE.md), the `docs/` normative set, the charters, and
> the sibling ASDLC sections — they never restate or contradict them.

---

## The lean-8 roster

| # | Role | Charter doc | Operating doc | Runnable agent | Mission (one line) |
|---|---|---|---|---|---|
| 1 | **Product Manager** | [§R1](../../role-charters.md) | [`product-manager.md`](product-manager.md) | [`product-manager`](../../../.claude/agents/product-manager.md) | Own market / roadmap / outcomes / the BRD and the G0/G3 packages; carry the reserved Product-Owner authority (backlog priority + acceptance) to the sponsor. |
| 2 | **Business Analyst** | [§R2](../../role-charters.md) | [`business-analyst.md`](business-analyst.md) | [`business-analyst`](../../../.claude/agents/business-analyst.md) | Turn requirements into precise, testable, traceable stories; own the DoR verdict. |
| 3 | **Architect / Tech Lead** | [§R4](../../role-charters.md) | [`architect-tech-lead.md`](architect-tech-lead.md) | [`tech-lead`](../../../.claude/agents/tech-lead.md) | Keep the spine sound and numbers defensible — architecture (ADRs/NFRs) and the diff review of record, one role at two altitudes. |
| 4 | **Software Engineer** | [§R6](../../role-charters.md) | [`software-engineer.md`](software-engineer.md) | [`developer`](../../../.claude/agents/developer.md) | Turn an approved design into merged, tested, defensible code inside one module — guarded writes, tests, docs-in-code. |
| 5 | **Test Engineer** | [§R8](../../role-charters.md) | [`test-engineer.md`](test-engineer.md) | [`test-engineer`](../../../.claude/agents/test-engineer.md) | Execute the D13 strategy — pyramid, golden fixtures, conformance suites, reproducibility — and issue honest exit verdicts. |
| 6 | **Security Engineer** | [§R9](../../role-charters.md) | [`security-engineer.md`](security-engineer.md) | [`security-engineer`](../../../.claude/agents/security-engineer.md) | Threat-model, secure-design review, secrets/authz/crypto/supply-chain, and the G5 package — recommend; the sponsor accepts risk. |
| 7 | **Platform Engineer (DevOps / SRE)** | [§R7 + §R11](../../role-charters.md) | [`platform-engineer.md`](platform-engineer.md) | [`platform-engineer`](../../../.claude/agents/platform-engineer.md) | Build-and-ship (CI/CD, IaC, environments, the demo-VM drop path) **and** run-and-reliability (SLOs, observability, alerting, incidents, capacity). |
| 8 | **Release / Change Manager** | [§R10](../../role-charters.md) | [`release-change-manager.md`](release-change-manager.md) | [`release-change-manager`](../../../.claude/agents/release-change-manager.md) | Controlled change — release trains, G6/CAB gate packages, change classification + records, rollback/DR; assemble and route, the human decides. |

*Charter numbers refer to [`../../role-charters.md`](../../role-charters.md) §R1–§R11. All eight runnable
agents run `model: opus` except `business-analyst` (`sonnet`); tool grants are in each agent's frontmatter.*

---

## The lean-8 rationale — 12 → 8

The original charter set fielded **twelve** role docs. Lean-8 collapses them to **eight standing roles** by
three role-merges plus one fold-into-the-Orchestrator, because at the current build scale a session running
"as" two adjacent roles pays only coordination overhead for no separation-of-duties gain — the gates and hooks
already enforce the walls that the extra role boundaries were meant to. Each merge keeps **both** underlying
charters live and separable, so a role can split back out when the operation scales.

| Merge / fold | Before → after | Why | Seam preserved |
|---|---|---|---|
| **Product Manager + Product Owner → Product Manager** | 2 → 1 | The PM already owns scope/roadmap; PO acceptance and backlog-priority are *sponsor* decisions the PM assembles and routes, not a standing second seat. | The **Product Owner authority is reserved to the human sponsor** ([`product-manager.md`](product-manager.md) §4a) — backlog re-priority that changes committed scope, and story acceptance, are gated. |
| **Technical Architect + Technical Lead → Architect / Tech Lead** | 2 → 1 | One person decides the architecture and then reviews the diffs against it; splitting them just adds a hand-off. | **One role, two altitudes** ([`architect-tech-lead.md`](architect-tech-lead.md)) — system architecture (ADRs/NFRs) and per-story design + diff review of record. |
| **DevOps Engineer + Site Reliability Engineer → Platform Engineer** | 2 → 1 | The same person who wires observability at build time is best placed to defend it at run time; build-and-ship and run-and-reliability share the same IaC, gates, and `guard_infra.py` wall. | **Two halves, one role** ([`platform-engineer.md`](platform-engineer.md)); both KPI tables kept; **may split back into DevOps + SRE at prod scale** along the §R7 / §R11 seam. |
| **Scrum Master → folded into the Orchestrator** | 1 → 0 standing roles | Flow, cadence, and impediment removal are the *main session's* job in an agent-first build, not a separate seat. | The [**Orchestrator**](#the-orchestrator) carries the former Scrum-Master duties (below). |

**Dropped role docs** (do not recreate): `product-owner.md`, `scrum-master.md`, `technical-architect.md`,
`devops-engineer.md`, `site-reliability-engineer.md` — and their runnable agents. Their content lives on: PO in
[`product-manager.md`](product-manager.md) §4a; Technical Architect in [`architect-tech-lead.md`](architect-tech-lead.md);
DevOps + SRE in [`platform-engineer.md`](platform-engineer.md); Scrum Master in the [Orchestrator](#the-orchestrator)
section below.

---

## The Orchestrator

The **Orchestrator is the main session** — the always-on coordinating context that spawns the eight role
subagents, drives the per-story pipeline (BA → Architect/Tech Lead → Software Engineer → Test Engineer →
Verifier → Security → PR → G4), and carries the PR/CI/merge machinery ([`../15-multi-agent-orchestration-and-handoff.md`](../15-multi-agent-orchestration-and-handoff.md),
[`../02-personas-roles-responsibilities.md`](../02-personas-roles-responsibilities.md) §1/§3.1). It is not a
role doc because it is not a spawnable subagent — it is the session that does the spawning. **In lean-8 it also
absorbs the former Scrum Master's charter (§R3):**

- **Flow & cadence.** Owns board hygiene and WIP honesty, the per-burst-day dependency DAG and the
  parallelization / worktree plan (start narrow at 3–4 concurrent, widen only while merge-conflict rate stays
  near zero), and **at most one migration-bearing story in flight** ([`../15-multi-agent-orchestration-and-handoff.md`](../15-multi-agent-orchestration-and-handoff.md) §2–§3).
- **Impediment removal — the 30-min clock.** A blocked item that isn't moving after ~30 min of genuine effort
  triggers a decision memo to the owning role / sponsor ([`../../../CLAUDE.md`](../../../CLAUDE.md) §5); a
  repeated impediment type becomes a proposed systemic fix.
- **The HANDOFF heartbeat.** Keeps [`../../../HANDOFF.md`](../../../HANDOFF.md) current — board, gotchas, RAID,
  and "how to resume" refreshed and committed at every meaningful step (each agent completion, each decision)
  and **at minimum at every story merge and before any stop**; a stale hand-off is a defect.
- **The ~6h deploy heartbeat.** During active demo prep, the demo-VM drop cadence is a **~6-hour** detached,
  `pgdata`-preserving redeploy, logged to the deploy page each time (executed by the Platform Engineer half —
  [`platform-engineer.md`](platform-engineer.md) §14); the Orchestrator keeps this heartbeat and the
  daily-checkpoint rhythm beating.
- **The daily checkpoint** replaces sprint ceremonies (Shipped / In-flight / Blocked / Real-vs-stubbed /
  Decisions-needed — [`../14-product-and-project-management.md`](../14-product-and-project-management.md) §5),
  assembled *from the board, not memory*.

The Orchestrator **never re-scopes or re-prioritizes** (that routes PM → sponsor) and **must stop a fan-out
that produces merge chaos** (redesign the split, don't push harder).

---

## Functional sub-agents

Three agents are **quality-gate functions**, not lifecycle roles — they are invoked at specific points in the
pipeline rather than owning a phase, and they keep their existing agent defs untouched:

| Sub-agent | Agent def | When invoked | Authority |
|---|---|---|---|
| **Verifier** | [`verifier`](../../../.claude/agents/verifier.md) | After implementation + tests, before PR | Adversarial review; **nothing merges over a Verifier S1**. |
| **UX Designer** | [`ux-designer`](../../../.claude/agents/ux-designer.md) | On any UI-bearing story | Design-system conformance (the sponsor-preferences entry constants), flows, no dead CTAs. |
| **Security Reviewer** | [`security-reviewer`](../../../.claude/agents/security-reviewer.md) | Per-PR adversarial security pass | The narrow per-PR pass; the broad posture (threat model, G5) is the [Security Engineer](security-engineer.md). |

---

## Consolidated RACI — the lean-8 across the lifecycle

R = Responsible · A = Accountable · C = Consulted · I = Informed. **The human sponsor is A on every
gated row** (scope/dates, risk acceptance, prod deploy, prod migration, content pack publish, ADR ratification —
[`../../../CLAUDE.md`](../../../CLAUDE.md) §5). Per-role detail lives in each doc's §18; the source matrix is
[`../03-raci.md`](../03-raci.md) and [`../../role-charters.md`](../../role-charters.md) §12.1.

| Lifecycle phase / activity | PM | BA | Arch/TL | SWE | Test | Sec | Plat | Rel/Chg |
|---|---|---|---|---|---|---|---|---|
| Discovery — intent → BRD | **R** | C | I | – | – | I | – | – |
| Plan — decompose FRs → backlog | **R** | R | C | – | I | – | – | – |
| Plan — DoR verdict | C | **R** | C | I | C | – | – | – |
| Plan — backlog value-order / acceptance (reserved) | R (sponsor A) | C | – | – | C | – | – | – |
| Design — architecture / ADRs | C | C | **R** | C | – | C | C | – |
| Build — implement in-module | I | C | C (review) | **R** | C | – | – | – |
| Test — suites, fixtures, conformance | I | C | C | C | **R** | C | C | – |
| Verify — adversarial review (Verifier) | I | – | C | C | C | C | – | – |
| Security — threat model / G5 | I | – | C | C | C | **R** | C | – |
| CI / pipeline / environments | – | – | C | C | C | C | **R** | C |
| Release — G6 package | C | – | C | – | C | C | R (mechanics) | **R** |
| Release — G7 prod deploy | I | – | I | – | I | I | R (prep) | R (route) |
| Run — SLOs / incidents / postmortem | C | – | C | C | C | C (co-R alarms) | **R** | C |
| Change — scope change | **R** | C | C | – | – | – | – | R (record) |
| Flow / cadence / impediments / HANDOFF | C | C | C | C | C | C | C | C — **[Orchestrator](#the-orchestrator) is R** |

---

## Role-doc template

Every role doc in this directory follows the same **20-section** template so a reader (or a fresh agent) finds
the same information in the same place across roles:

1. Header line · 2. Mission · 3. Autonomy posture · 4. Scope & decision rights · 5. Core skills &
competencies · 6. Process & workflow · 7. Tools & tech stack · 8. Inputs → Outputs (artifacts) · 9. Handoff
procedure · 10. Git / Jira / Confluence cadence · 11. Guidelines & best practices · 12. Guardrails &
invariants · 13. Escalation · 14. Environment & release responsibilities · 15. Observability / monitoring /
alerting responsibilities · 16. Reports · 17. KPIs & metrics · 18. RACI slice · 19. Runnable agent mapping ·
20. Anti-patterns / failure modes — closing with a *Trailer* of sources.

Consolidated KPIs and the reports catalog across all eight roles live in
[`../23-kpis-and-reports.md`](../23-kpis-and-reports.md).

---

*Trailer.* Sources: [`../../role-charters.md`](../../role-charters.md) §R1–§R11/§12, [`../README.md`](../README.md),
[`../02-personas-roles-responsibilities.md`](../02-personas-roles-responsibilities.md), [`../03-raci.md`](../03-raci.md),
[`../04-human-in-the-loop-and-gates.md`](../04-human-in-the-loop-and-gates.md), [`../14-product-and-project-management.md`](../14-product-and-project-management.md),
[`../15-multi-agent-orchestration-and-handoff.md`](../15-multi-agent-orchestration-and-handoff.md), [`../../../CLAUDE.md`](../../../CLAUDE.md) §5/§6,
[`../../../HANDOFF.md`](../../../HANDOFF.md). Lean-8 assembled 2026-08-21 from the four cluster branches
(product · qualsec · ops · engineering-v2).
