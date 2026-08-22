# Workspace — the author's working area

**Owner:** Prabhu Balakrishnan (Principal Architect). This is *his* thinking surface: ideas,
documentation drafts, and processes in development.

> **This directory is NOT part of the consumed standard.** Products pin this repo as a read-only
> submodule and read `sdlc/`, `agents/`, `charters/`, `standards/`, `docs/`. They must never read
> `workspace/`. Nothing here is normative, versioned as method, or safe to cite as the standard.
> It is the room where the standard is *made*, not the standard.

---

## 1. Why this exists

The published parts of this repo (`sdlc/`, `standards/`, `agents/`, `charters/`) are a **frozen,
tagged, product-agnostic method**. That discipline is exactly what makes them useless for thinking
out loud: half-formed ideas, open questions, and rejected options can't live in a document that
products pin.

`workspace/` is the other half of the same repo — **one place to capture, develop, and decide**,
with an explicit door out into the standard.

## 2. The zones

| Zone | Holds | Lifetime |
|---|---|---|
| `inbox.md` | **Raw capture.** One append-only file. Newest on top. A line, a link, a fragment — zero ceremony, zero structure required. | Until triaged out into a zone below (or deleted as dead). |
| `ideas/` | **One idea per file**, developed past a one-liner: the problem, the shape of the answer, what's unresolved. | Until it graduates, parks, or dies — recorded either way. |
| `processes/` | **Draft processes and methods** in development — candidates for `sdlc/` or `standards/`, plus purely personal working processes that will never graduate. | Until promoted, or kept as a personal process indefinitely. |
| `notes/` | **Research, reading notes, teardowns, scratch analysis.** Reference material, not deliverables. | Indefinite. Prune when stale. |
| `decisions/` | **Decision log (ADR-lite)** for workspace-level and methodology-direction calls: what was decided, why, what was rejected. | Permanent. Immutable once accepted — supersede, never rewrite. |

Templates live as `_TEMPLATE.md` in each zone. Copy, don't edit in place.

## 3. The lifecycle — capture → develop → graduate

```mermaid
flowchart LR
    C[Capture<br/>inbox.md] --> T{Triage}
    T -->|worth developing| I[ideas/*.md]
    T -->|reference only| N[notes/*.md]
    T -->|dead| X[Delete<br/>+ note why in the idea if one existed]
    I --> D[Develop:<br/>problem · shape · open questions]
    D --> Q{Is this method<br/>the standard should carry?}
    Q -->|yes| P[processes/*.md<br/>draft to standard shape]
    Q -->|no, personal| K[processes/*.md<br/>kept personal, marked so]
    Q -->|no, not now| PK[Park:<br/>status Parked + reason]
    P --> G[Promote into<br/>sdlc/ or standards/]
    G --> V[Version bump<br/>+ changelog + decisions/ entry]
```

**Promotion is a deliberate act, not a copy-paste.** To move something from `workspace/` into the
standard:

1. The draft is complete in standard shape — **product-agnostic**, no product specifics except as a
   clearly-labelled *"Example (from a product instance)"*.
2. It lands in the right home: a lifecycle/method concern in `sdlc/`, a cross-cutting pattern in
   `standards/`, a role definition in `agents/`, an authority statement in `charters/`.
3. The affected index and changelog are updated (`sdlc/README.md` §3 and §5 for KB sections).
4. A `decisions/` entry records the promotion and what it changed.
5. Version bump per `README.md` → **Versioning** (MINOR additive, MAJOR if it reverses or reshapes
   the method). A change that **moves a gate boundary or an autonomy line is a sponsor decision** —
   see `sdlc/README.md` §4.
6. The workspace draft is marked `Status: Promoted` with a link to its published home — kept, not
   deleted, so the reasoning survives.

## 4. Naming & status

- **Files:** `kebab-case.md`. Date-prefix only where chronology *is* the point
  (`notes/2026-08-22-<topic>.md`, `decisions/YYYY-MM-DD-<slug>.md`).
- **Every file except `inbox.md` and `notes/`** opens with the metadata block from its template.
- **Status vocabulary** — one of, and it means exactly this:

| Status | Means |
|---|---|
| `Raw` | Captured, not yet thought through. |
| `Developing` | Actively being worked. |
| `Ready` | Complete in standard shape; awaiting promotion. |
| `Promoted` | Lives in the standard now — link to where. |
| `Parked` | Deliberately not now. **A reason is mandatory.** |
| `Dead` | Rejected. **A reason is mandatory** — a rejected idea's reasoning is worth more than the idea. |
| `Personal` | A working process kept here on purpose; will never graduate. |

## 5. Index

`INDEX.md` is the front door — every non-inbox, non-notes file appears there with its status. If it
isn't in the index, it's invisible; adding the row is part of creating the file.

## 6. Non-negotiables (inherited from the repo, not softened here)

- **No secrets, ever** — in a draft, a note, or an inbox line. Reference credentials by name only.
  Draft status is not an exemption; git history is permanent.
- **Honesty over optics** — `Parked` is not `Developing`; `Dead` is not silence. State it plainly.
- **No product specifics leak into promotion candidates** except as labelled examples.
- **`workspace/` is never cited as authority** — not by an agent, not by a product, not by CI.
