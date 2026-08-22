# 12 — Branching, Merging, and Traceability

> Part of the ASDLC KB. Branch naming with the Jira key, the create-only ruleset, PR/commit conventions,
> migration serialization, and the GitHub↔Jira link. Sources: `docs/devops-cicd.md` (D14) §2,
> `HANDOFF.md` §4, `CLAUDE.md` §5, `.claude/hooks/guard_infra.py`.

---

## 1. Trunk-based, PR-only

- **`main` is the only long-lived branch.** Trunk-based development, short-lived branches (target
  lifetime ≤ 2 days), **PR-only, no direct commits to `main`.**
- Branch protection on `main`: PR required, checks required, linear history, signed commits.
- `guard_infra.py` blocks `git push … main|master` from an agent session — the PR-only policy is
  mechanized, not just documented (§04.2.3).

---

## 2. Branch naming — the Jira key is mandatory

**`claude/<jira-key>-<slug>`** (this KB's own branch: `claude/PROJ-42-example-slug`). The general repo
convention is `{type}/{jira-key}-{slug}` with `type ∈ feat|fix|chore|content pack|docs`; the agent build
branches use the `claude/…` prefix. **The Jira key is always present** so GitHub and Jira link
automatically and every branch is traceable to its ticket.

---

## 3. The `claude/**` create-only ruleset (operating knowledge — easy to get wrong)

**`claude/**` branches are CREATE-ONLY** (`HANDOFF.md` §4). You can push a new branch **once**; an
in-place update ("push more commits to the same branch") is **rejected**:

> *"Changes must be made through a pull request."*

**To revise a branch that is already pushed**, you do **not** force-push or amend — you create a
**superseding branch** (`<branch>-v2`, `-v3`), push it, open a new PR, and close the old one with a
pointer. This is why **merged PRs are often numbered higher than their story order** (a story early in the
backlog can land as a much later PR number). Plan the branch so the first push is the intended one; keep
revisions to a superseding branch.

Implication for the pipeline: run the full per-story pipeline (BA → … → Verifier → Security) **before**
the first push, so the branch you push is already clean. A late Verifier/Security fix means a superseding
branch, not an amend.

---

## 4. PR and commit conventions

- **Every PR title and body references the Jira key** (e.g. `[PROJ-###]`), and so does **every commit**.
  This is the GitHub↔Jira link and the traceability spine.
- **PR template** (required sections, G4 input, `docs/devops-cicd.md` §2): *What/Why (Jira + FR-IDs)* ·
  *Risk* (blast radius, guarded-path touched? migration? content pack?) · *Test evidence* (levels touched
  per D13, new tests) · *Rollback* (revert-safe? flag-gated? migration contract phase). CI fails a PR
  with empty required sections.
- **Commit style:** conventional-ish prefixes (`docs(asdlc): …`, `feat:`, `fix:`, `chore:`) with the
  Jira key. A story-scoped commit style, e.g.
  `PROJ-###: Per-record outcome capture + parent auto-close (module.record, an ADR, guarded approved_amount) (#NN)`.
- **Small PRs** (~400 lines diff where feasible) — reviewable, revertible, and less likely to collide.
- **Defect fixes carry the Bug key** in the fix commit/PR (the defect→bug rule, §13).

---

## 5. Migration serialization and numbering

Migrations are the one place where parallel branches genuinely conflict, so they are serialized:

- **One migration per story**, flat sequential `V<n>__…`.
- **Only one migration-bearing story in flight at a time** — otherwise two branches both claim the same
  `Vn` and collide at merge.
- The number is the **next free lane at MERGE time**: rebase onto latest `main` and **re-confirm the
  number before opening the PR**. A branch that planned `V16` may find `V16` taken by a story that merged
  first, and must move to `V17` (this has genuinely happened: one story planned `V16`, another story
  activated and claimed `V16` first, so the first story re-confirms its number at PR time).
- **Migrations are immutable once merged** — fix forward with a new `V<n>` file; CI's "Migrations are
  immutable" job fails any PR that edits/deletes an existing one (§11.3).
- **ADR numbers also collide across parallel branches** — renumber at merge (`HANDOFF.md` §4).

---

## 6. The traceability chain (both ways)

**"Traceability or it didn't happen."** Every work item carries its chain in both directions:

```
BR (brd.md) ──► FR (fsd.md) ──► Story/Bug (tracker key PROJ-###) ──► Branch (claude/PROJ-###-slug)
   ──► PR (#nn, references PROJ-###) ──► Commit(s) (reference PROJ-###) ──► Test(s) ──► Release/change record
```

- The **BA** maintains the requirement↔spec↔story↔test links (D17 traceability matrix) and runs a gap
  audit before every gate — **orphans block the gate package.**
- The **Jira key in branch + PR + commit** is what makes the GitHub half of the chain automatic.
- A story that cannot be traced to an FR does not enter the pipeline (DoR); a change that cannot be traced
  both ways is not done (DoD).

---

## 7. GitHub ↔ Jira ↔ the governance surfaces

The Jira key is the join key across every surface (see §13 for the full governance model):

| Surface | Carries the key how |
|---|---|
| Jira | the issue itself (PROJ-###) |
| GitHub branch | `claude/PROJ-###-slug` |
| GitHub PR | title `[PROJ-###]` + body |
| GitHub commit | message references PROJ-### |
| Confluence brief | links the PROJ-### issue(s) |
| `HANDOFF.md` | board rows cite story + Jira key + PR # + migration + ADR |

Keep all of them in sync **as you work, not just at merge** (`HANDOFF.md` §0 governance note).

---

*Trailer.* Sources: `docs/devops-cicd.md` (D14) §2, `HANDOFF.md` §0/§4, `CLAUDE.md` §5,
`.claude/hooks/guard_infra.py`, and real branch/PR history from a product instance. Last updated
2026-08-14 (v1.0).
