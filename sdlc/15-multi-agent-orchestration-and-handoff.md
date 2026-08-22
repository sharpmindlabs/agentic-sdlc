# 15 — Multi-Agent Orchestration and Hand-off

> Part of the ASDLC KB. The Orchestrator model, parallelism, git-worktree isolation, scratchpad parking,
> `HANDOFF.md`, and context-window / multi-ID hand-off. Sources: `docs/build-execution-playbook.md`
> Phases B–D, `docs/role-charters.md` §R3/§12.2, `HANDOFF.md`, `.claude/agents/*`.

---

## 1. The Orchestrator model

The **Orchestrator** is the **main session loop** (not a `.claude/agents/*` file). It does not do the
role work itself — it **spawns role subagents** and sequences them. Its responsibilities:

- **Spawn** each pipeline role as a scoped subagent (§02) — parallel where stories are independent,
  serial where they depend.
- **Isolate** concurrent file-mutating work in **git worktrees** (see §3).
- **Park** queued-story documents in the **scratchpad** to avoid tree collisions (see §4).
- **Drive** PRs, watch CI, merge under the auto-merge policy, and run closeout.
- **Keep governance in sync** — Jira transitions, Confluence briefs, `HANDOFF.md`, the KB journal.
- **Carry** the not-yet-spun-out charters (PM, Scrum Master, DevOps, Release Manager, SRE) and the
  sponsor cadence (checkpoints, gate packages).

```
              ┌──────────────────────────── Orchestrator (main loop) ────────────────────────────┐
              │  plans parallelism · spawns subagents · isolates worktrees · drives PR/CI/merge   │
              │  keeps Jira/Confluence/HANDOFF/KB in sync · assembles gate packages for sponsor    │
              └───────────────┬───────────────┬───────────────┬───────────────┬──────────────────┘
       spawns (scoped)        ▼               ▼               ▼               ▼
                        business-analyst   tech-lead       developer       test-engineer
                                                            (worktree)     verifier / security (read-only)
```

The orchestration rendered as a sequence — two independent stories fanning out into isolated worktrees,
the read-only reviewers running in parallel, merges serialized by dependency, and the hand-off artifacts
updated at close:

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Orchestrator (main loop)
    participant WT_A as Worktree A (IB-α)
    participant WT_B as Worktree B (IB-β)
    participant CI as CI
    participant Human as Sponsor
    participant HO as HANDOFF.md / KB

    Orch->>Orch: build dependency map; pick parallel set (start 3–4); ≤1 migration-bearing story
    par independent stories, isolated on disk
        Orch->>WT_A: spawn pipeline (BA→TL→Dev→Test→Ver→Sec) on claude/IB-α-slug
        WT_A->>WT_A: Dev implements; Docker up → integration tests
        Note over WT_A: read-only Verifier + Security run in parallel (neither writes)
        WT_A-->>Orch: structured returns (FILES/TESTS/STUBS/AC_STATUS · VERDICT/FINDINGS)
    and
        Orch->>WT_B: spawn pipeline on claude/IB-β-slug
        WT_B-->>Orch: structured returns
    end
    Orch->>CI: open PR A (Jira key) → verify all checks green YOURSELF
    CI-->>Orch: green → merge A (dependency order, not authoring order)
    Orch->>CI: rebase B onto new main (re-confirm Vn lane); PR B → green → merge B
    Orch->>Human: gate packages / checkpoint as needed (ADR ratify · G4 exception)
    Orch->>HO: update board · gotchas · RAID · resume steps at every merge + before stop
    Note over Orch,HO: a fresh session/ID bootstraps from HANDOFF + docs + KB — inherits current truth
```

Two things the sequence makes explicit: **worktree isolation** means A and B never touch each other's
files (§3), and the **merge is serialized by dependency** even though authoring is parallel (§2) — with
the migration-lane re-confirmed on rebase (§05.10, §12.5). The queued-story docs that are *not* yet in a
worktree are parked in the scratchpad (§4).

---

## 2. Parallelism — how wide and when

- **Stories run in parallel, each in its own git worktree; only the merge order respects dependencies**
  (`build-execution-playbook.md` Phase D).
- **Start narrow (3–4 concurrent), widen only if merge conflicts stay near zero** (`role-charters.md`
  §R3). Two agents editing one module is a signal to **redesign the split**, not to push harder.
- **The one hard serialization: migrations.** Only one migration-bearing story in flight at a time (§12.5)
  — parallel migration branches collide on `Vn`.
- Within a story, the read-only reviewers (Verifier, Security) can run in parallel with each other since
  neither writes.
- The Scrum Master role owns the **dependency map / parallelization plan** per burst day and must **stop a
  fan-out that produces merge chaos**.

---

## 3. Git-worktree isolation (the mechanism that makes parallelism safe)

When agents mutate files concurrently, each works in an **isolated git worktree** so their edits never
collide on disk. The Developer agent definition says it plainly: *"Runs in an isolated worktree when
stories run in parallel."* This KB was itself authored in a worktree
(`/…/.claude/worktrees/agent-…`), branched from `origin/main`.

Worktree discipline:

- Each parallel unit gets its own worktree + its own `claude/<jira-key>-<slug>` branch off latest `main`.
- **A worktree-isolated agent's git operations must target its own worktree** — not the shared checkout.
  (The harness enforces this; commands that redirect to the shared checkout are refused.)
- **Docker is available in worktree agents** (`docker info`; start `dockerd` if down) so integration tests
  can run before the PR (§10.3).
- Merge order — not authoring order — respects dependencies; the Orchestrator sequences merges.

---

## 4. Scratchpad parking (avoiding tree collisions on queued work)

Documents for **queued** stories (a DoR draft, a design note not yet in flight) are **parked in the
scratchpad**, not committed into the working tree, so they do not collide with active worktrees or dirty
`main`. Example: *"the background-jobs story DoR drafted (parked)"* (`HANDOFF.md` §0) — a design was prepared ahead of time
but held in the scratchpad until the story activated. The scratchpad is the staging area for
work-not-yet-in-a-branch.

---

## 5. The hand-off model — `HANDOFF.md` + structured returns + this KB

ASDLC assumes any session can end and a **fresh agent or human must inherit the current truth without
archaeology.** Three artifacts carry the hand-off:

### 5.1 `HANDOFF.md` — the living pick-up-here note

The single most important hand-off artifact. It carries: the mission and standing decisions (§1), the
**pipeline board** with every story's stage/branch/migration/ADR (§2), the **operational knowledge**
learned the hard way (§4 — the create-only ruleset, the migration lane, the effective-dating boundary,
the Hibernate-column gotcha, the guarded-write keystone), open follow-ups/RAID (§6), the human gates
(§7), and **"how to resume right now"** (§8). **Keeping it current is part of the job** — updated at every
story merge and before any stop; a stale note is a **defect**.

### 5.2 Structured agent returns

Every agent returns a **structured block** (§02) — not prose. The Developer returns
`FILES_CHANGED / TESTS_ADDED / STUBS_DECLARED / DOCS_UPDATED / AC_STATUS / RISKS`; the Verifier returns
`VERDICT / FINDINGS / UNVERIFIED`; and so on. Structured returns are machine-and-human parseable, make the
hand-off between pipeline stages unambiguous, and satisfy the hand-off contract (§02.4): the receiver can
act without asking "what is this?"

### 5.3 Context-window / multi-ID hand-off

When a session's context window fills or a session ends, the work continues via a **"multi-ID
hand-off"**: a fresh session/agent bootstraps from `HANDOFF.md` + the normative docs + this KB, adopting
the current truth rather than the previous session's memory. The session-bootstrap procedure
(`role-charters.md` §12.4): read the operating model → read the charter → read the role's owned docs →
check the board/RAID for state → work under the guardrails → close by updating docs/traceability/KB.
This is why the hand-off artifacts must be *complete*: the next ID has only what is written down.

---

## 6. Honesty-over-optics in hand-off

The hand-off must be truthful or it is worse than nothing:

- **Stubs are disclosed.** A stub is named `*Stub`, registered in the real-vs-stubbed register, carries a
  `TODO(<story-id>)`, and is listed in the agent's return and the daily checkpoint. Never present a stub
  as working.
- **Parked/incomplete work is flagged**, not hidden — e.g. the parked `DemoAuthTenantFilter` with its
  unresolved failure preserved on a branch (`HANDOFF.md` §6).
- **Real-vs-stubbed is stated at every checkpoint** (§14.5). A red status reported early beats a green
  status corrected late.

---

## 7. Orchestration checklist (per burst day)

- [ ] Build the dependency map; mark the critical path; decide the parallel set (start 3–4).
- [ ] Ensure **at most one migration-bearing story** is in flight.
- [ ] Give each parallel story its own worktree + `claude/<key>-<slug>` branch off latest `main`.
- [ ] Park queued-story docs in the scratchpad.
- [ ] Run each story's full pipeline (BA→…→Verifier→Security) **before the first push** (create-only
      ruleset, §12.3).
- [ ] Verify CI green yourself before merging; never merge red/pending.
- [ ] On merge: update `HANDOFF.md`, Jira, Confluence; journal the KB.
- [ ] Deliver the daily checkpoint with the real-vs-stubbed table.

---

*Trailer.* Sources: `docs/build-execution-playbook.md` Phases B–D, `docs/role-charters.md` §R3/§12.2/§12.4,
`.claude/agents/developer.md`, `HANDOFF.md` §0/§2/§4/§6/§8. Orchestration sequence diagram added in v1.1
(§1). Last updated 2026-08-14 (v1.1).
