# 14 — Product and Project Management

> Part of the ASDLC KB. Backlog, Definition of Ready / Definition of Done, prioritization, the sponsor
> cadence and checkpoints, and scope control. Sources: `docs/program-operating-model.md` §4/§9,
> `docs/role-charters.md` §R1–R3, `docs/build-execution-playbook.md`, `.claude/commands/checkpoint.md`.

---

## 1. The backlog

- The backlog decomposes FRs (FSD) into **epics → stories** with acceptance criteria, ordered by the
  walking-skeleton dependency sequence first (`technical-spec.md` D3b §13), sponsor value second, risk
  burn-down third.
- The build backlog lives in `docs/backlog-*.md`; a supporting-modules gap-closure set can be a sub-epic
  within it (the gap-closure Epic). Each story row carries: id · FR trace · title · dependency · size ·
  module · status.
- **The backlog is source of truth until Jira is provisioned; then Jira mirrors it** — remember the
  dual-numbering reality (§13.6).

---

## 2. Definition of Ready (DoR) — the entry gate

A story may enter the pipeline only when all are true (`program-operating-model.md` §4; the BA enforces):

- [ ] Traced to an **FR-ID** in `docs/fsd.md`.
- [ ] **Acceptance criteria** present and **testable** — observable behaviour, measurable threshold,
      failure path. (Rejects "should work", "handles correctly", "as appropriate".)
- [ ] A **test approach** named (which levels + which fixtures).
- [ ] A **design ref** linked.
- [ ] **No blocking RAID** entry.

A story failing DoR gets a **BOUNCE** verdict from the BA, not a "we'll sort it later."

---

## 3. Definition of Done (DoD) — the exit gate

A story is done only when (`program-operating-model.md` §4, `role-charters.md` §0.1.8):

- [ ] Code + unit tests written.
- [ ] **CI green** (all jobs).
- [ ] **Role-reviewed** (Tech Lead where arch-relevant) and **Verifier-clean** (no unresolved S1/S2).
- [ ] **Security-clean** (PASS, or PASS_WITH_RISKS with sponsor-accepted risk).
- [ ] **Docs updated in the same change** — data-dictionary, API spec, module README, ADR if any.
- [ ] **Traceability updated** (requirement↔story↔PR↔test).
- [ ] **Acceptance criteria demonstrably met.**
- [ ] `HANDOFF.md` updated; Jira transitioned; Confluence brief written.

---

## 4. Prioritization

The tie-breaker order (`role-charters.md` §R1):

1. **Walking-skeleton dependency** (`technical-spec.md` D3b §13) — the thing everything else needs comes
   first.
2. **Sponsor-stated preference** — e.g. "one jurisdiction's full lifecycle first, then reassess the rest."
3. **Business value / impact.**
4. **Effort.**

Dependency always beats preference; preference beats value; value beats effort.

> **Example (from a product instance).** A dependency-first build order ran: a background-jobs substrate →
> ingest / bulk → config → identity → notifications → dashboards → forms → CRM → a second-domain UI —
> a pure dependency-first ordering.

---

## 5. Cadence — burst mode, not sprints

The sponsor directed the first release be built in an **intensive multi-day burst** rather than sprint
cadence (`program-operating-model.md` §9). Consequences:

- **G3 collapses** into a single Release-1 scope agreement.
- **A daily checkpoint replaces sprint ceremonies** — assembled from the board (not from memory) and
  delivered to the sponsor.
- G4 operates per the ratified auto-merge policy; sprint ceremonies (retro, planning) compress to
  checkpoint + a post-burst retro.

**Checkpoint template** (`role-charters.md` §R1, the `/checkpoint` command):

```
Shipped ✅        — what merged since last checkpoint (with Jira keys / PR #s)
In-flight 🔄      — what is mid-pipeline and where it is
Blocked ⛔        — what is blocked, since when, who owns the unblock
Real-vs-stubbed 📊 — honest table of what is genuinely done vs. stubbed (honesty over optics)
Decisions needed 🎯 — the specific asks for the sponsor (decision memos)
```

The **real-vs-stubbed table is the control** on the burst — the honesty that keeps speed safe
(`build-execution-playbook.md`). A stub is named `*Stub`, registered, and disclosed here.

---

## 6. Scope control

- **No silent scope change.** Anything that grows or shrinks committed scope routes **PM → sponsor**; it
  is an **always-gated** decision (§04.2.2). Implementing "just a bit more than the story" is a scope
  change without a gate — don't.
- **A change request produces a ripple list first** (BA): BRD? FSD? data-model/ledger? dictionary? API
  spec? flows? tests? prototype? KB? — every doc the change touches — **before** the change is approved.
- **Example (from a product instance) — a scope-audit → gap-closure Epic.** The sponsor confirmed a set
  of supporting capabilities (CRM / data-imports / monitors / configurations) were in scope. A
  scope-coverage audit found an earlier G3 decision had scheduled only the *wiring* stories but never the
  enabling *cores*, plus several unacknowledged gaps. The remedy was **a batch of new stories under a
  gap-closure Epic**, registered in the backlog with a dependency-first build order — a scope change
  surfaced honestly, gated to the sponsor, and turned into tracked backlog rather than quietly absorbed.
  Two of the stories (prod-auth, tenancy/licensing) were flagged **human-gated / deferrable**.

---

## 7. Honest expectations (the R1 discipline)

The build sets expectations truthfully up front. For a time-boxed first-release burst (sponsor-accepted):
**every module present, wired, demo-able at functional-baseline depth**; content-pack coverage limited to
a first tranche plus a skeleton of the next; **production hardening (full perf, complete conformance
matrix, multi-cell, pen-testing) follows in later releases.** Each checkpoint restates real-vs-stubbed.
Setting the expectation honestly is itself a PM deliverable, not an afterthought.

---

## 8. The roles that carry PM/PjM today

Until spun out as their own agents, the **Product Manager**, **Scrum Master/Delivery**, and **Release
Manager** charters are carried by the **Orchestrator** (main session) with the sponsor's cadence (§02.3).
Their charters (`role-charters.md` §R1/§R3/§R10) remain the reference for how backlog, flow, and change
are managed; the KPIs there (requirement→delivery lead time, blocked-age, change-failure rate) are the
health metrics of the operation.

---

*Trailer.* Sources: `docs/program-operating-model.md` §4/§9, `docs/role-charters.md` §R1/§R3/§R10,
`docs/build-execution-playbook.md`, `docs/backlog-*.md`, `.claude/commands/checkpoint.md`,
`HANDOFF.md` §0. Worked example: a scope-audit → gap-closure Epic. Last updated 2026-08-14 (v1.0).
