# Agentic SDLC — the enterprise standard for AI-agent software development

**Author:** Prabhu Balakrishnan — Principal Architect. This methodology is authored and maintained by the author as a personal body of work.

`agentic-sdlc` is a **product-agnostic methodology**, authored by **Prabhu Balakrishnan (Principal Architect)**, for building software with AI agents:
the lifecycle, the human-in-the-loop (HITL) gates, the roles & RACI, the guardrail patterns, the
multi-agent orchestration & handoff discipline, and the KPIs. It is the *method*; individual products
are *instances* that apply it.

This repo exists so the method is **reusable, versioned, and consumed by many products** — rather than
trapped inside one application's tree.

## What's here
| Path | What |
|---|---|
| `sdlc/` | The core knowledge base — `00`–`23` (lifecycle, HITL & gates, RACI, guardrails, tech/architecture/infra *as method*, testing, devops, branching, ticketing, PM, orchestration & handoff, KB maintenance, release, change, SRE, incident, enhancement, maintenance) + `sdlc/roles/` (per-role operating docs). |
| `charters/` | `role-charters.md` (the reserved-authority role charter) + `build-execution-playbook.md` (how execution runs). |
| `agents/` | The canonical AI agent role definitions (business-analyst, tech-lead, developer, test-engineer, security-engineer, platform-engineer, product-manager, release-change-manager, verifier, ux-designer, security-reviewer). Products vendor/pin these. |
| `standards/guardrails.md` | The **defence-in-depth guardrail pattern** — the generic standard products implement with their own concrete hooks. |
| `standards/handover/` | The **session-handover** process + template (id → id rotation). |
| `standards/templates/` | Role-gate / decision-memo templates. |
| `reference-guide/` | A small **redirect page** to the canonical guide. The rendered **ASDLC Reference Guide** now lives at `docs/index.html`, published via **GitHub Pages** (see [Reference guide hosting](#reference-guide-hosting)). |
| `docs/` | GitHub Pages source. `docs/index.html` is the hosted **ASDLC Reference Guide**; `docs/.nojekyll` disables Jekyll so the page is served verbatim. |
| `CLAUDE.md` | The **operating contract** for any agent or session working in this repo: where truth lives, the workspace quarantine, authoring conventions, change authority, git hygiene. Read it first. |
| `workspace/` | The author's working area — `inbox.md` (raw capture), `ideas/`, `processes/`, `notes/`, `decisions/` (ADR-lite log). **Not part of the consumed standard**: products never read it, and nothing in it is normative. Material reaches the standard only by deliberate promotion (`workspace/README.md` §3). |

## How a product consumes the standard
Pinned **git submodule**, in-tree, read-only — so agents and CI read the method directly, at an explicit
version:

```bash
# in the product repo
git submodule add https://github.com/sharpmindlabs/agentic-sdlc standards/agentic-sdlc
git -C standards/agentic-sdlc checkout <tag-or-sha>   # pin
git add .gitmodules standards/agentic-sdlc && git commit -m "chore: pin agentic-sdlc <tag>"
```
The product's `CLAUDE.md` "where truth lives" table points method rows at `standards/agentic-sdlc/…`; the
product keeps only its **concrete** instances (its data model, its content packs, its actual guardrail hooks,
its release config).

## Workspace vs. standard (read this before adding anything)
Two trees with opposite rules live in this repo:

- **The standard** — `sdlc/`, `standards/`, `agents/`, `charters/`, `docs/`. Product-agnostic, tagged,
  vendored read-only into every consuming product. Changes here are versioned and changelogged.
- **The workspace** — `workspace/`. The author's ideas, drafts, notes and decision log. Non-normative,
  never cited as authority, never read by a product.

Material crosses from workspace to standard only by **promotion**: a product-agnostic rewrite into a
named home, an index and changelog update, a `workspace/decisions/` record, and a version bump. The
reasoning is recorded in `workspace/decisions/001-quarantine-workspace-from-standard.md`.

## Reference guide hosting
The **ASDLC Reference Guide** is a single, self-contained, theme-aware HTML page hosted via **GitHub Pages**
from this repo's `docs/` directory:

- Canonical page: **`docs/index.html`** (edit this one). Self-contained, theme-aware, no external calls.
- `docs/.nojekyll` tells Pages to serve the directory verbatim (no Jekyll processing).
- `reference-guide/asdl-reference-guide.html` is now just a **redirect** to `docs/index.html` (kept so old
  links do not break) — there is no duplicate copy to keep in sync.

Once Pages is enabled, the guide is served at a URL of the form
**`https://sharpmindlabs.github.io/agentic-sdlc/`** (placeholder — confirm after enabling).

> **Manual step (repo admin, one-time):** in **Settings → Pages**, set **Source = Deploy from a branch**,
> **Branch = `main`**, **Folder = `/docs`**, and Save. Pages is not enabled by this repo's contents alone.

## Versioning
Tag releases (`v0.1.0`, …). A product pins a tag/sha; bumping the pin is a deliberate, reviewed change.

## Provenance & genericization (honest note)
Seeded 2026-08-22 by extraction from a first product build, then generalized. The method docs are written
as product-agnostic methodology. Where a general point is best shown with a concrete case, it is kept as a
clearly-labelled *"Example (from a product instance)"* — never presented as part of the standard itself.
The *standard* is product-agnostic; the *examples* illustrate it.

## The non-negotiables the method itself carries
- **HITL gates are never auto-inherited** — prod deploy/schema, external-IdP trust, external-unauthenticated
  go-live, security-risk acceptance, ADR ratification, and merge-to-main are always a human's call.
- **Defence in depth** — every invariant is protected at authoring time, build time, and runtime; don't
  remove one because the others exist (`standards/guardrails.md`).
- **Honesty over optics** — real-vs-stubbed, green-vs-red, done-vs-parked, stated plainly.
- **No secrets in repo artifacts** — reference credentials by name only.
