# CLAUDE.md — operating contract for this repo

**Repo:** `sharpmindlabs/agentic-sdlc` — the **Agentic SDLC method**, authored and maintained by
Prabhu Balakrishnan (Principal Architect).

This file is what an agent or a fresh session reads first. It says what this repo is, where truth
lives, and the rules that hold regardless of the task.

---

## 1. What this repo is (and is not)

**It is the *method*** — the lifecycle, HITL gates, roles & RACI, guardrail patterns, orchestration
discipline, KPIs. Product-agnostic, versioned, tagged.

**It is not a product.** There is no application here: no schema, no service, no build. Products are
*instances* that pin this repo as a read-only submodule at `standards/agentic-sdlc` and keep their own
concrete artifacts. When you find yourself writing a product specific into a method doc, stop — it
belongs in the product repo, or in a block labelled *"Example (from a product instance)"*.

## 2. Where truth lives

| Concern | Canonical home |
|---|---|
| The method KB — lifecycle, gates, RACI, guardrails, testing, devops, release, change, SRE, incident, maintenance, KPIs | `sdlc/00`–`23` + `sdlc/README.md` (the index and changelog) |
| Per-role operating docs | `sdlc/roles/` (front door: `sdlc/roles/README.md`) |
| Runnable agent role definitions products vendor | `agents/*.md` |
| Reserved-authority role charter; execution playbook | `charters/role-charters.md`, `charters/build-execution-playbook.md` |
| The defence-in-depth guardrail pattern | `standards/guardrails.md` |
| Session-handover process + template | `standards/handover/` |
| Role-gate / decision-memo templates | `standards/templates/` |
| The rendered ASDLC Reference Guide (GitHub Pages) | `docs/index.html` (`reference-guide/` is a redirect only) |
| Ideas, drafts, personal processes, research, decision log | `workspace/` — **non-normative**, see §3 |

**If two of these disagree, the more normative one wins and the other is the defect.** Precedence:
published method docs (`sdlc/`, `standards/`, `charters/`, `agents/`) → this file → `workspace/`.
`workspace/` never wins anything.

## 3. The workspace quarantine — the rule that is easiest to break

`workspace/` is the author's thinking surface: `inbox.md`, `ideas/`, `processes/`, `notes/`,
`decisions/`. It is **not part of the consumed standard** (`workspace/decisions/001-…`).

- **Never cite `workspace/` as authority** — not in a method doc, not to a product, not to a user.
- **Never let a published file reference a `workspace/` path.** `sdlc/`, `standards/`, `agents/`,
  `charters/`, and `docs/` must not link into it.
- **Material crosses only by promotion** — the drill in `workspace/README.md` §3: product-agnostic
  rewrite → named home → index + changelog → a `workspace/decisions/` record → version bump.
- **Draft status is never an exemption** from the non-negotiables in §6. Git history is permanent.

Working in the workspace: raw thought → `workspace/inbox.md` (newest on top, zero ceremony). Anything
developed gets a file from that zone's `_TEMPLATE.md`, and **a row in `workspace/INDEX.md` — adding
the row is part of creating the file.** Status vocabulary is fixed (`workspace/README.md` §4) and
`Parked` / `Dead` **require a reason**.

## 4. Authoring conventions

- **Markdown**, GitHub-flavoured. Tables for RACI, decision matrices, and any "which one do I read"
  index.
- **Mermaid** fenced blocks for diagrams — `flowchart TD/LR`, `sequenceDiagram`, `stateDiagram-v2`.
  Renders natively on GitHub and Confluence, so no external image assets. Every process section
  carries at least one flowchart, and a sequence diagram where roles interact.
- **Product-agnostic prose.** A concrete case is allowed only as a labelled *"Example (from a product
  instance)"* — never presented as part of the standard.
- **Name roles, never people.** Use this repo's role vocabulary (`agents/`, `sdlc/roles/`).
- **Changelog discipline.** A change to the KB updates `sdlc/README.md` §3 (index) and §5 (changelog),
  plus the affected section's own trailer. Semantic `MAJOR.MINOR`: MINOR additive, MAJOR reverses or
  materially reshapes the method.
- **`docs/index.html` is self-contained and theme-aware** — no external calls, no CDN. `docs/.nojekyll`
  must stay. Edit `docs/index.html`; never resurrect a second copy under `reference-guide/`.

## 5. Change authority — what is *not* an agent's call

A method change that **moves a gate boundary or an autonomy line is a sponsor decision** — draft it,
journal it, and reflect it in the KB only once ratified (`sdlc/04-human-in-the-loop-and-gates.md`,
`sdlc/README.md` §4). Editorial and additive doc changes are autonomous.

The method's own non-negotiable gates are never auto-inherited as "approved": prod deploy/schema,
external-IdP trust, external-unauthenticated go-live, security-risk acceptance, ADR ratification, and
merge-to-main are always a human's call.

## 6. Non-negotiables

- **No secrets in repo artifacts** — reference credentials by name only. Applies to drafts, notes, and
  inbox lines identically.
- **Defence in depth** — every invariant protected at authoring time, build time, and runtime. Don't
  remove one layer because the others exist (`standards/guardrails.md`).
- **Honesty over optics** — real-vs-stubbed, green-vs-red, done-vs-parked, stated plainly. No
  optimistic rounding. `Parked` is not `Developing`; `Dead` is not silence.
- **The enforced reality is authoritative.** If a doc disagrees with the actual hooks, CI, or charters,
  **fix the doc**.

## 7. Git & session hygiene

- Work on a `claude/**` branch. **Never push to `main`** without explicit permission; merge-to-main is
  a human gate.
- **Commit and push before stopping.** The session container is ephemeral — local-only work is lost
  work.
- **No pull request unless explicitly asked.**
- Conventional commit subjects (`docs:`, `chore:`, `feat:`) with a body saying *why*, not just what.

## 8. Session start — the short version

1. Read this file.
2. Read `README.md` (what's here, how products consume it, versioning).
3. For method work: `sdlc/README.md` §2 routes you to the right section.
4. For workspace work: `workspace/README.md`, then `workspace/INDEX.md`.
5. Then do the task.
