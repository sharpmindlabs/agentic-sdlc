# 03 — RACI Matrix

> Part of the ASDLC KB. This section gives a concrete RACI (Responsible · Accountable · Consulted ·
> Informed) for the lifecycle activities against the agent personas and the human sponsor. It
> operationalizes the role interaction map (§02.4) and the gate-package ownership matrix
> (`docs/role-charters.md` §12.1).

---

## 1. Legend

- **R — Responsible.** Does the work.
- **A — Accountable.** Owns the outcome; one and only one per row. For anything crossing a HITL gate,
  the **Human sponsor** is Accountable — accountability cannot be delegated to an agent.
- **C — Consulted.** Two-way input before the work is done.
- **I — Informed.** Told after the fact.

**Columns.** Orchestrator (Orch) · Business Analyst (BA) · Tech Lead (TL) · Developer (Dev) · Test
Engineer (Test) · Verifier (Ver) · Security Reviewer (Sec) · UX Designer (UX) · Human sponsor (Human).

> Where an activity crosses a HITL gate, the sponsor is **A**; the agent that assembles the gate package
> is **R**. Where an activity is autonomous under the ratified policy, the Orchestrator or the owning
> agent is **A**.

---

## 2. Discovery & requirements

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Capture sponsor intent → BRD | R | C | I | | | | | | **A** |
| Decompose FRs → backlog stories | R | R | C | | | | | C | A |
| Write/sharpen acceptance criteria | | **R** | C | I | C | | | | A |
| Maintain traceability matrix | | **R** | C | I | C | | | | I |
| G0 requirements sign-off | R | C | C | | | | | | **A** |

## 3. Design

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Solution/module design | C | C | **R** | C | | | C | C | A |
| Author ADR (Proposed) | | | **R** | I | | | C | | I |
| **Ratify ADR (Proposed→Accepted)** | R | | C | | | | | | **A** |
| Schema/migration design (expand-contract) | | C | **R** | C | | | C | | A |
| Effective-dating / snapshot design | | | **R** | C | | C | | | I |
| Screen/component design vs. prototype | | C | C | | | | | **R** | A |
| G1 architecture & design approval | R | C | R | | | | C | C | **A** |

## 4. Plan

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| DoR check (story ready?) | C | **R** | C | I | C | | | | A |
| Backlog prioritization / sequencing | **R** | C | C | | | | | | A |
| Parallelization + worktree plan | **R** | | C | I | | | | | I |
| G3 release/burst scope approval | R | C | C | | | | | | **A** |

## 5. Build

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Implement story + unit tests | C | | C | **R** | I | | | | A |
| Frontend implementation | C | | C | | | | | **R** | A |
| Docs-in-code (dictionary/API deltas) | | C | C | **R** | | | | R | I |
| Emit audit envelope on mutation | | | C | **R** | | I | C | | I |
| Route guarded writes via AdjustmentService | | | C | **R** | | I | C | | I |
| Open PR (Jira key in title/body) | **R** | | C | R | | | | | A |
| G4 merge — auto-policy path | **R/A** | | I | I | | I | I | | I |
| G4 merge — exception (high-risk) | R | | R | | | C | C | | **A** |

## 6. Test & verify

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Integration/contract/E2E suites | C | C | | I | **R** | | | | A |
| Conformance + golden fixtures | | C | C | | **R** | | C | | A |
| Adversarial verification | | | I | I | I | **R** | I | | A |
| Security review | | | C | I | C | I | **R** | | A |
| Raise defect→Jira Bug + link | R | C | C | R | R | R | R | | I |
| G5 security sign-off | R | | C | | C | | R | | **A** |

## 7. Release & operate

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Assemble release/change record | **R** | C | C | I | C | | C | | A |
| Rollback plan + rehearsal | **R** | | C | C | C | | | | A |
| G6 CAB / deploy-window approval | R | | C | | C | | C | | **A** |
| **Apply migration to a real DB** | R(prep) | | R(design) | | | | | | **A** |
| **G7 production deploy** | R(prep) | | C | | | | C | | **A** |
| Post-deploy smoke + SLO watch | **R** | | C | I | R | | C | | I |
| G8 incident/postmortem sign-off | R | | C | I | C | | C | | **A** |

## 8. Governance & knowledge

| Activity | Orch | BA | TL | Dev | Test | Ver | Sec | UX | Human |
|---|---|---|---|---|---|---|---|---|---|
| Update `HANDOFF.md` at merge/stop | **R/A** | C | C | R | R | | | | I |
| Jira transitions + Confluence brief | **R** | C | C | I | I | | | | I |
| KB session journal (the decision journal) verbatim | **R** | R | | | | | | | **A** (quotes) |
| Update sponsor preferences (sponsor preferences) | R | R | C | | | | | C | **A** |
| **Maintain THIS ASDLC KB** | R | C | **R/A** | I | I | | C | C | A (for gate/autonomy changes) |

---

## 9. Operational RACI matrices (release · change · incident · maintenance)

The matrices above cover the **build** lifecycle. Operations has its own activities; these are the master
RACI set for §17–§22 (each section repeats its own slice for local reading). Columns add the operational
charters the Orchestrator carries today: Release/Change Mgr, SRE, DevOps (§02.6).

### 9.1 Release (elaborated in §17.11)

| Activity | Orch | DevOps | TL | Test | Sec | SRE | Human |
|---|---|---|---|---|---|---|---|
| Cut release tag / assemble train | **R/A** | R | C | C | C | C | I |
| Build-once image + promote by tag | R | **R/A** | I | I | C | I | I |
| Stage rehearsal (k6 · ZAP · migration+rollback) | R | R | C | **R** | C | C | I |
| Assemble G6 release/CAB package | **R** | C | C | C | C | C | **A** |
| **G6 window approval** | R | C | C | C | C | C | **A** |
| **G7 production deploy — final go** | R(prep) | R(prep) | C | | C | C | **A** |
| **Apply migration to real (prod) DB** | R(prep) | R(prep) | R(design) | | | | **A** |
| Canary + post-deploy SLO watch | R | R | C | R | C | **R** | I |
| Rollback (levers 1–3) on prod | R(prep) | R(prep) | C | | C | R | **A** |

### 9.2 Change (elaborated in §18.9)

| Activity | Orch | TL | Dev | Sec | SRE | Human |
|---|---|---|---|---|---|---|
| Raise / classify a change | **R/A** | C | C | C | C | I |
| Standard change (under pattern) | **R/A** | I | R | I | R | I |
| Assess normal change (G6 pkg) | **R** | C | C | C | C | **A** |
| **Ratify ADR (Proposed→Accepted)** | R | C | | | | **A** |
| **Security-risk acceptance** | R | C | | **R**(rec) | | **A** |
| **Scope change** | R(route) | C | | | | **A** |
| **Content pack publish to prod** | R | C | | C | | **A** |
| Reconcile changes vs Argo/Flyway/Unleash | **R/A** | I | I | C | R | I |

### 9.3 Incident / production-issue (elaborated in §20.10)

| Activity | Orch/SRE | Dev | TL | Ver | Sec | Human |
|---|---|---|---|---|---|---|
| Detect + declare (open record) | **R/A** | I | I | | I | I |
| Triage — "what changed?" | **R/A** | C | C | | C | I |
| Reversible mitigation (lever, non-prod) | **R/A** | I | C | | C | I |
| **Mitigation touching prod / failover / data fix** | R(prep) | C | C | | C | **A** |
| Implement hotfix + regression test | I | **R** | C | I | I | A |
| Adversarial + security review of hotfix | | I | I | **R** | **R** | A |
| **Expedited G7 deploy of hotfix** | R(prep) | | C | | C | **A** |
| **G8 postmortem sign-off + actions** | R | | C | | C | **A** |

### 9.4 Maintenance / support (elaborated in §22.9)

| Activity | Orch/SRE | Dev | TL | Test | Sec | Human |
|---|---|---|---|---|---|---|
| L1/L2 triage + reproduction | **R/A** | C | C | C | C | I |
| Confirmed defect → open Bug | **R/A** | R | C | R | C | I |
| Implement fix + regression test | I | **R** | C | C | I | A |
| **CVE assessment (reachability)** | C | C | C | | **R/A** | I |
| **Patch closing an exploited hole (emergency)** | R(prep) | R | C | C | R | **A** |
| Tech-debt register upkeep + disclosure | **R/A** | R | C | I | C | I |
| **Deprecation / EOL change** | **R** | R | **R/A**(design) | C | C | **A**(release) |
| Routine ops (rotation · reconcile · PITR · k6) | **R/A** | I | C | R | C | I |

Every row above keeps the two invariants of §10: exactly one **A**, and the sponsor is **A** on every
gated/prod-touching/risk-acceptance row.

---

## 10. Reading the matrix — three rules it encodes

1. **The human is Accountable for every gate row.** No agent is Accountable for a G0–G8 decision; the
   agent that owns the gate package is Responsible. This is the HITL model made explicit.
2. **Read-only reviewers are never Responsible for the fix.** Verifier and Security are **R** for
   *finding* and *raising the bug*, never for *fixing* it — the fix bounces to the Developer (§01.2.1).
   Their non-write tool scope enforces this.
3. **The always-gated rows are unmistakable.** "Apply migration to a real DB", "G7 production deploy",
   "Ratify ADR", "G5/G6 sign-off", and any scope change carry the sponsor as **A** and are the lines an
   agent must never cross alone (§04).

---

*Trailer.* Sources: `docs/role-charters.md` §12.1 (gate-package ownership), §0.2 (interaction map);
`.claude/agents/*`; `docs/program-operating-model.md` §3; `docs/release-change-mgmt.md` (D16);
`docs/sre-runbook.md` (D15). Operational matrices (§9) added in v1.1, master for §17–§22.
Last updated 2026-08-14 (v1.1).
