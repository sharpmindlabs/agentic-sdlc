# 001: Quarantine the workspace from the consumed standard

| | |
|---|---|
| **Date** | 2026-08-22 |
| **Status** | Accepted |
| **Decider** | Prabhu Balakrishnan (Principal Architect) |
| **Scope** | Repo structure |
| **Affects** | new `workspace/` tree; `README.md` "What's here"; new root `CLAUDE.md` |

---

## Context

This repo is consumed by products as a **pinned, read-only git submodule** at
`standards/agentic-sdlc`. Everything in it is therefore vendored into every consuming product tree at
an explicit tag, and a tag bump is meant to signal "the method changed."

The author also needs a single place to build ideas, documentation, and processes — a thinking
surface. Those two purposes conflict directly: raw capture and half-formed drafts are exactly what a
pinned standard must not contain. Kept in separate repos, the drafts drift away from the standard they
feed and the promotion path becomes archaeology. Kept loose in this tree, every product vendors the
scratch pad and tag bumps stop meaning anything.

## Decision

The workspace lives in **this repo**, confined to **`workspace/`**, which is **explicitly not part of
the consumed standard**. Products read `sdlc/`, `standards/`, `agents/`, `charters/`, `docs/` and
**never** `workspace/`; nothing under `workspace/` is normative or citable as the method. Material
crosses into the standard only by **deliberate promotion** — product-agnostic rewrite, a named home,
an index and changelog update, a decision record here, and a version bump — per `workspace/README.md`
§3.

## Consequences

**Accepted:** consuming products still vendor the `workspace/` bytes at their pinned sha (a size and
noise cost, not a correctness one). Promotion is deliberate friction — moving a draft into the
standard costs more than a copy-paste, by design. The quarantine boundary is a convention held by
documentation, not enforced by tooling; a future guardrail hook could assert it (see **Gate check**).

**Gained:** one repo for the whole chain from raw thought to published method, with the reasoning
adjacent to the artifact. Tag semantics survive — a version bump still means the method moved. Raw,
`Parked`, and `Dead` material can be recorded honestly instead of being suppressed to keep the
published tree clean.

## Alternatives rejected

| Alternative | Why not |
|---|---|
| A separate `sml-workspace` repo | Splits the promotion path across repos; drafts drift from the standard they feed; the reasoning behind a published section ends up somewhere else. |
| Ideas and drafts loose in `sdlc/` | Products vendor unfinished method; a reader cannot tell normative from speculative; tag bumps become meaningless. |
| A long-lived `workspace` branch | Permanent divergence from `main`, and merge pain forever. Ideas and the standard are edited in the same sessions. |
| A `.gitignore`d local directory | Not versioned, not pushed — lost the moment an ephemeral container is reclaimed. The whole point is durability. |

## Gate check

**No gate boundary or autonomy line moves.** This is additive repo structure: it creates a new
non-normative tree and changes nothing about the HITL gates, the guardrail pattern, the role charters,
or any published section. Not a sponsor decision.

Noted for later, not decided here: an authoring-time guardrail asserting that no file under
`sdlc/`, `standards/`, `agents/`, or `charters/` references a `workspace/` path — the defence-in-depth
way to enforce the quarantine rather than trust it (`standards/guardrails.md`).
