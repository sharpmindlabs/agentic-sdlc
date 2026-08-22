# Processes (drafts & personal)

Two kinds of file live here, and the `Kind` field in the template distinguishes them:

| Kind | Meaning |
|---|---|
| **Promotion candidate** | A method the standard should eventually carry. Written product-agnostic from the start, aimed at a named home in `sdlc/` or `standards/`. |
| **Personal working process** | How *you* work — session habits, capture routines, review rituals. Useful, deliberately never promoted. Marked `Status: Personal`. |

Copy `_TEMPLATE.md`; add the row to `../INDEX.md`.

**The product-agnostic rule bites here hardest.** A promotion candidate written around one product's
specifics is not "nearly ready" — it's a different document. Generalize while drafting, and keep any
concrete case in a block labelled *"Example (from a product instance)"*, exactly as the published KB
does. A draft that can't survive that treatment is telling you it's a product doc, not method.

Promotion itself follows `../README.md` §3 — including the version bump, the changelog row, and the
`decisions/` entry.
