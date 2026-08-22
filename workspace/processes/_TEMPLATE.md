# <Process name — a verb phrase: "Promoting a draft into the KB">

| | |
|---|---|
| **Status** | Developing \| Ready \| Promoted \| Parked \| Personal |
| **Created** | YYYY-MM-DD |
| **Updated** | YYYY-MM-DD |
| **Kind** | Promotion candidate \| Personal working process |
| **Promotion target** | `sdlc/NN-<section>.md` \| `standards/<file>.md` \| n/a (personal) |

> **Product-agnostic check** (promotion candidates only): this draft names no product, no schema, no
> concrete stack choice — except inside a block explicitly labelled *"Example (from a product
> instance)"*. Tick it or fix it before `Ready`.

---

## 1. Purpose & scope

What this process is for, and — just as important — what it deliberately does **not** cover.

## 2. When it runs

The trigger. A cadence, a gate, an event, or a human asking. Be specific enough that "did it run?" has
a yes/no answer.

## 3. Roles

Who does what, in this repo's role vocabulary (`agents/`, `sdlc/roles/`). Name roles, never people.

| Role | Responsibility here |
|---|---|
| | |

## 4. The drill

Numbered, executable steps. Each step is an action with an observable result — not an intention.

1. …
2. …

```mermaid
flowchart TD
    A[Trigger] --> B[Step]
    B --> C{Decision}
    C -->|yes| D[Outcome]
    C -->|no| E[Other outcome]
```

## 5. Human-in-the-loop points

Every step that is **a human's call, not an agent's**. If this process touches prod deploy/schema,
external-IdP trust, external-unauthenticated go-live, security-risk acceptance, ADR ratification, or
merge-to-main, say so here — those are never auto-inherited (`sdlc/04-human-in-the-loop-and-gates.md`).

## 6. Outputs & where they land

The artifacts this process produces and their canonical path. An artifact with no home is a step that
won't survive.

## 7. Failure modes

What goes wrong when this process is skipped or done badly. This is the section that justifies the
process existing at all.

## 8. Open issues

What's unresolved in the draft itself.
