# Session handover — process & template

An enterprise build runs as a series of rotating autonomous sessions ("ids"). A session hands over to the
next id when it approaches a usage limit, when a human asks, or at any deliberate stop.
This directory standardizes that hand-off so the incoming id inherits the **current truth**
with zero archaeology.

## The three living records (don't confuse them)
| Record | Scope | Where |
|---|---|---|
| **`HANDOFF.md`** (repo root) | The *always-current* "pick-up-here" note — refreshed continuously, at every story merge and before any stop. Newest block on top. | `/HANDOFF.md` |
| **Handover snapshot** (this dir) | A *point-in-time*, dated hand-off record for one id→id transition, produced from the template below. Immutable once written — a permanent audit trail of who handed what to whom. | `docs/handover/handover-YYYY-MM-DD-<outgoing-id>.md` |
| **`HANDOVER-TEMPLATE.md`** (this dir) | The standard format. Copy it to produce each snapshot. Improve the template itself as the process evolves. | `docs/handover/HANDOVER-TEMPLATE.md` |

`HANDOFF.md` is the day-to-day working note; the handover snapshot is the formal shift-change
record. A handover produces **both**: refresh `HANDOFF.md` **and** write a dated snapshot.

## When to run a handover
- **Usage-limit handover** (CLAUDE.md §10.7 / mandate): a runtime warning indicates ~90% weekly usage.
- **Human-requested** ("hand over to another id").
- **Deliberate stop** at the end of a work block.

## How to run a handover (the drill)
1. **Finish or safely park in-flight work** — commit + push everything (no local-only work; the
   container is ephemeral). Note any running CI/agents with exact resume instructions.
2. **Copy the template** to `docs/handover/handover-YYYY-MM-DD-<outgoing-id>.md` and fill every section.
3. **Work the §1 checklist** — it is the CLAUDE.md §5 living-docs mandate made concrete. Every box is
   either ticked with a link or explicitly marked N/A with a reason. **A silent miss is a defect.**
4. **Refresh `HANDOFF.md`** — add a new top "PICK UP HERE" block + the refreshed NEXT-UP queue.
5. **Push** the snapshot + HANDOFF on a `claude/**` branch.
6. **Tell the incoming id where to start** — point at the snapshot + `HANDOFF.md` + this README, and
   (if usage-limit) alert the sponsor via push notification + message per the mandate.

## Non-negotiables carried across every handover
- **Never a secret in a repo artifact** — reference env vars / keys by name only.
- **Honest state** — real-vs-stubbed, green-vs-red, done-vs-parked, stated plainly. No optimistic rounding.
- **Gated items stay gated** — the incoming id inherits the same human-gate discipline (CLAUDE.md §5):
  prod deploy/schema, external-IdP trust, external-unauthenticated go-live, content-pack publish-to-prod,
  security-risk acceptance, ADR ratification, merge-to-main are the sponsor’s calls, never auto-inherited as "approved".
