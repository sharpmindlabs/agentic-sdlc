# Decision log (ADR-lite)

Numbered, dated, **immutable** records of workspace-level and methodology-direction calls.

- **Filename:** `NNN-<slug>.md`, zero-padded, monotonic (`001-…`, `002-…`).
- **Immutable once `Accepted`.** Changed your mind? Write a new decision that **supersedes** it, and
  set the old one's status to `Superseded by 0NN-<slug>.md`. Never rewrite history — the superseded
  reasoning is the record of *why* the reversal was needed.
- **Index it** in `../INDEX.md`.

## What belongs here

- How the workspace and the standard relate; repo structure calls.
- A methodology direction taken or abandoned (a section rewritten, a role merged, a pattern dropped).
- Every **promotion** from `workspace/` into the standard — what moved, and what version it landed in.

## What does not

- **Product-level architecture decisions.** Those are a consuming product's ADRs, in that product's
  repo — this repo is the method, not an instance.
- Anything moving a **gate boundary or an autonomy line** without sponsor ratification. Draft it
  `Proposed`; it becomes `Accepted` only once the sponsor has ratified it.
