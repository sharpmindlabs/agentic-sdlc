# ASDLC — the Agentic Software Development Life Cycle

*Also referred to as **Agent-First Development** — the two names are interchangeable in this KB.*

**A methodology knowledge base, authored by Prabhu Balakrishnan (Principal Architect).** This is the central, reusable reference for how
teams build **and operate** enterprise-grade software with AI agents under a Human-In-The-Loop
(HITL) decision model. It was distilled from a first end-to-end product build and generalized, and is
written to govern **all products, enhancements, and maintenance** built this way.

> **Version 1.1.** The KB covers the full delivery lifecycle plus the operational lifecycle (§17–§22:
> release, change, SRE, incident, enhancement, maintenance), with rendered Mermaid diagrams across the KB.
> See a product's hand-off note (`HANDOFF.md`) for its live build state, which moves faster than this KB.

> **Diagrams.** This KB uses **Mermaid** fenced blocks (```` ```mermaid ````) for flowcharts
> (`flowchart TD/LR`), sequence diagrams (`sequenceDiagram`), and state diagrams (`stateDiagram-v2`),
> with RACI and decision tables as Markdown. Mermaid renders natively on **GitHub and Confluence**, so
> every process diagram is live where the KB is read — no external image assets. Every process section
> carries at least one flowchart and, where roles interact, a sequence diagram.

---

## 1. What this is (and is not)

**This KB is the *method*.** It describes the process, roles, gates, guardrails, and machinery that
turn a requirement into merged, tested, defensible code with a human at every consequential decision.

**It is not the *product spec*.** What a given product does, how its schema is shaped, which NFRs bind — all
of that lives in that product's normative doc set under `docs/` (see the truth-map in `../../CLAUDE.md` §1 and
`docs/README.md`). This KB *cites* those documents; it never restates or contradicts them. When the
method and a normative doc disagree, the normative doc wins and this KB is the defect.

**Relationship to the existing method docs.** Three documents already describe the operating model at
different altitudes. This KB is the **synthesis and the durable reference layer** above them:

| Doc | Altitude | This KB's relationship |
|---|---|---|
| `docs/program-operating-model.md` | The keystone: roles, gates G0–G8, ground rules | ASDLC is the executable elaboration of it |
| `docs/role-charters.md` (D20) | Per-role charters (R1–R11) | §02 personas cite and compress these |
| `docs/build-execution-playbook.md` (D21) | Step-by-step from requirements to deploy | §01 lifecycle traces its phases |

If those three and this KB ever drift, reconcile in this order: normative product docs → operating
model → charters/playbook → this KB.

---

## 2. How to use this KB

**If you are a fresh agent or human starting a session on any build that adopts this method:**
1. Read `HANDOFF.md` (repo root) — the living "pick-up-here" note; it is the current truth of build state.
2. Read `../../CLAUDE.md` — the invariants, stack, design constants, working agreements.
3. Read `docs/program-operating-model.md` — the entry point to the normative set.
4. Read **this file**, then the section(s) relevant to your role or task below.
5. Adopt your role's charter (`docs/role-charters.md` §R*) and its agent definition
   (`.claude/agents/<role>.md`) and work under its guardrails.

**If you are here to do a specific thing**, jump straight to the section:

| I need to… | Read |
|---|---|
| Understand the philosophy and why agentic ≠ traditional SDLC | `00-overview-and-principles.md` |
| Know the phases and the G0–G8 gate model | `01-lifecycle-and-phases.md` |
| Know exactly what each agent persona does and may touch | `02-personas-roles-responsibilities.md` |
| See who is Responsible/Accountable for each activity | `03-raci.md` |
| Know what agents may do alone vs. what needs the sponsor | `04-human-in-the-loop-and-gates.md` |
| Understand each invariant and how it is enforced | `05-guardrails-and-invariants.md` |
| Know the frozen stack and why | `06-tech-stack.md` |
| Understand the architecture (spine/content pack, events, effective-dating) | `07-architecture.md` |
| Understand environments, IaC, GitOps, promotion | `08-infrastructure-and-environments.md` |
| Understand the security posture and honest stubs | `09-security.md` |
| Know the test regimes and the local-vs-CI Docker reality | `10-testing-strategy.md` |
| Understand the CI pipeline and migration gating | `11-devops-cicd.md` |
| Know branch naming, PR/commit conventions, migration serialization | `12-branching-merging-traceability.md` |
| Understand the work-tracker model, defect→bug rule, RAID, governance | `13-ticketing-and-work-management.md` |
| Understand backlog, DoR/DoD, prioritization, sponsor cadence | `14-product-and-project-management.md` |
| Orchestrate multiple agents, worktrees, hand-off | `15-multi-agent-orchestration-and-handoff.md` |
| Keep THIS KB current | `16-knowledge-base-maintenance.md` |
| Version, promote, and deploy a release (gated prod) | `17-release-management.md` |
| Classify, approve, and record a change | `18-change-management.md` |
| Run SLOs, observability, error budgets, on-call | `19-sre-observability-and-slos.md` |
| Resolve a production issue / run an incident + postmortem | `20-incident-management-and-production-issue-resolution.md` |
| Take a new enhancement from idea to release | `21-enhancements-and-feature-lifecycle.md` |
| Support tiers, defect fixes, patches, tech-debt, EOL | `22-maintenance-support-and-operations.md` |

---

## 3. Section index

| # | File | Covers |
|---|---|---|
| 00 | `00-overview-and-principles.md` | What ASDLC is; agentic vs. traditional SDLC; HITL philosophy; the ten core principles |
| 01 | `01-lifecycle-and-phases.md` | The phase model (intake → closeout → deploy); the G0–G8 gate model with entry/exit criteria |
| 02 | `02-personas-roles-responsibilities.md` | Every agent persona + the human sponsor: mandate, inputs, outputs, tools, boundaries, role-DoD |
| 03 | `03-raci.md` | RACI matrix: lifecycle activities × personas + human |
| 04 | `04-human-in-the-loop-and-gates.md` | Autonomous vs. gated; the gate list; escalation/decision-memo; the gate package |
| 05 | `05-guardrails-and-invariants.md` | Each invariant + its enforcement mechanism + the failure mode it prevents |
| 06 | `06-tech-stack.md` | The G2-frozen stack (an ADR) and the deviation procedure |
| 07 | `07-architecture.md` | Modular monolith, module boundaries, spine-vs-content-pack, event/audit/outbox, effective-dating |
| 08 | `08-infrastructure-and-environments.md` | Dev/Stage/Prod topology, IaC, GitOps, promotion, secrets |
| 09 | `09-security.md` | AuthZ model (incl. honest fail-closed stubs), RLS/tenancy/residency, secrets, G5, threat posture |
| 10 | `10-testing-strategy.md` | Test regimes; the local-vs-CI Docker reality; coverage philosophy |
| 11 | `11-devops-cicd.md` | The CI pipeline, migration gating, release management |
| 12 | `12-branching-merging-traceability.md` | Branch naming w/ Jira key, create-only ruleset, PR/commit conventions, migration serialization, GitHub↔Jira |
| 13 | `13-ticketing-and-work-management.md` | Work-tracker epic/story/subtask/bug model, defect→bug rule, RAID, dual-numbering, knowledge-base + HANDOFF governance |
| 14 | `14-product-and-project-management.md` | Backlog, DoR/DoD, prioritization, sponsor cadence, scope control |
| 15 | `15-multi-agent-orchestration-and-handoff.md` | Orchestrator model, parallelism, worktree isolation, scratchpad parking, HANDOFF, context-window hand-off |
| 16 | `16-knowledge-base-maintenance.md` | How this KB stays current: cadence, ownership, versioning, changelog |

### Operations, Support & Release (§17–§22, added v1.1)

The operational lifecycle — what happens after, and around, the build pipeline. Each section carries
flowcharts, a sequence diagram where roles interact, and a RACI matrix.

| # | File | Covers |
|---|---|---|
| 17 | `17-release-management.md` | Semver; release trains; artifact→Dev→Stage→Prod promotion; the triple-locked gated prod deploy; Flyway per-env (prod fail-closed); release notes; feature flags; rollback/roll-forward |
| 18 | `18-change-management.md` | Change taxonomy (standard/normal/emergency); the CR lifecycle; the ADR as architectural change-control; the CLAUDE.md §5 gate list as change-authority matrix; the emergency path; config-not-code + effective-dating as change |
| 19 | `19-sre-observability-and-slos.md` | SLIs/SLOs/error budgets; OTel→Prometheus/Loki/Tempo/Grafana; golden signals (RED); alerting→on-call; agent-assisted triage; k6 capacity; the audit backbone as an operational signal |
| 20 | `20-incident-management-and-production-issue-resolution.md` | Sev1–4 matrix; detect→declare→triage→mitigate→resolve→RCA→postmortem; hotfix as an expedited pipeline; human gates on prod-touching actions; blameless postmortem template; findings→preventive backlog |
| 21 | `21-enhancements-and-feature-lifecycle.md` | Intake→triage→backlog+DoR→the full agent build pipeline→release; where the HITL decisions (scope, ADR, release) sit; measure-and-learn loop |
| 22 | `22-maintenance-support-and-operations.md` | L1/L2/L3 support + escalation; defect→Bug→fix→verify→release; CVE→assess→patch→release; tech-debt register & paydown; deprecation/EOL; routine ops; support→engineering hand-off |
| 23 | `23-kpis-and-reports.md` | Consolidated KPI + reports catalog: per-role KPI tables (with targets), the per-process KPI families (delivery/flow · quality · security · reliability/SRE · release/change), and the standard reports each role produces/consumes |

### Role library (`roles/`, added lean-8, 2026-08-21)

The durable, executable per-role operating docs — one 20-section profile per role, each mapped to a runnable
subagent — sit under `roles/`. Start at the master index.

| File | Covers |
|---|---|
| `roles/README.md` | **The role-library front door:** the lean-8 roster (role → charter → operating doc → runnable agent → mission), the 12→8 merge rationale, the **Orchestrator** section (main session; folds in the former Scrum-Master flow/cadence/impediment duties + the 30-min HANDOFF and ~6h deploy heartbeats), the functional sub-agents (Verifier · UX Designer · Security Reviewer), a consolidated RACI, and the role-doc template |
| `roles/product-manager.md` | Market/roadmap/outcomes/BRD + G0/G3; the reserved Product-Owner authority (§4a) |
| `roles/business-analyst.md` | Precise, testable, traceable stories; the DoR verdict |
| `roles/architect-tech-lead.md` | Architecture (ADRs/NFRs) + diff review of record — one role, two altitudes |
| `roles/software-engineer.md` | Design → merged, tested, defensible code inside one module |
| `roles/test-engineer.md` | D13 strategy: pyramid, golden fixtures, conformance, reproducibility, exit verdicts |
| `roles/security-engineer.md` | Threat model, secure design, secrets/authz/crypto/supply-chain, the G5 package |
| `roles/platform-engineer.md` | DevOps + SRE merged: build-and-ship **and** run-and-reliability (may split at prod scale) |
| `roles/release-change-manager.md` | Release trains, G6/CAB packages, change classification + records, rollback/DR |

---

## 4. Maintenance procedure (summary — full detail in `16-knowledge-base-maintenance.md`)

This KB is a **living reference**, maintained on the same discipline as the code it governs.

- **Owner:** the Tech Lead role (as steward), with the Product Manager role accountable for currency.
- **Cadence:** reviewed at every gate-cluster closeout and whenever a durable *method* change occurs
  (a new guardrail, a new gate, a changed pipeline, a new agent persona, a changed branching/ticketing
  rule). Product-feature changes do **not** touch this KB — they touch the normative docs.
- **Trigger examples that DO update this KB:** a new hook is added; a gate's entry/exit criteria change;
  the auto-merge policy changes; a new agent role is introduced; the migration serialization rule
  changes; the environment topology changes.
- **Versioning:** semantic — `MAJOR.MINOR`. MINOR for additive clarification; MAJOR for a change that
  reverses or materially reshapes the method (e.g. abolishing a gate, changing the auto-merge policy).
- **Changelog:** every change is recorded in §5 below and in the affected section's own trailer.
- **Change control:** a method change that moves a **gate boundary or an autonomy line** is itself a
  sponsor decision (the sponsor) — journal it (the decision journal) and reflect it here only once ratified. Editorial and
  additive changes are autonomous under the docs-are-low-risk policy.
- **Never contradict the source.** If a section here disagrees with `CLAUDE.md`, the normative docs, the
  charters, or the actual hooks/CI, **fix this KB** — the enforced reality is authoritative.

---

## 5. Changelog

| Version | Date | Author (role) | Change |
|---|---|---|---|
| 1.0 | 2026-08-14 | Lead Methodologist (Tech Lead steward) | Initial authoring of the full ASDLC KB (README + sections 00–16), synthesized from the operating model, role charters, build-execution playbook, SAD/NFR, technical spec, ADR log, and the agent/hook/CI sources. |
| 1.1 | 2026-08-14 | Lead Methodologist (Tech Lead steward) | **Operational lifecycle + diagrams.** Added the "Operations, Support & Release" grouping — six new sections: §17 release management, §18 change management, §19 SRE/observability/SLOs, §20 incident management & production-issue resolution, §21 enhancement/feature lifecycle, §22 maintenance/support/operations — each with Mermaid flowcharts, a cross-role sequence diagram, and a RACI matrix. Added rendered Mermaid diagrams and depth to §01 (pipeline + G0–G8 + end-to-end flowcharts), §02 (persona sequence + operational R&R), §03 (four operational RACI matrices), §05 (guardrail-enforcement flowchart + per-family wall table), §07 (module-boundary, spine-vs-content-pack, event/audit/outbox), §15 (orchestration sequence). Recorded the "Agent-First Development" alias and the Mermaid/GitHub-Confluence diagram convention. Grounded in the SRE runbook, release/change design, the gate list, `guard_infra.py`, the environments work, and real incident archetypes. Additive (MINOR) — no gate boundary or autonomy line moved. |

---

*Grounding note.* Every claim in this KB traces to a real artifact in a consuming product's repository —
`CLAUDE.md`, the `docs/` normative set, `.claude/agents/*`, `.claude/hooks/*`, `.github/workflows/ci.yml`,
`HANDOFF.md`, or the ticketing/knowledge-base governance surfaces. Where a section uses a worked example
(e.g. a concurrent-write / write-skew defect, or an ORM column-mapping defect caught only in CI), it is
drawn from a real event in a product instance and labelled as such.
