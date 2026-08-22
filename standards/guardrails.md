# Guardrail pattern — defence in depth (a standard)

A **guardrail** is an automated enforcement of a non-negotiable invariant. The standard is not *which*
invariants a product has (that's product-specific) — it is *how* every invariant is enforced: at
**three layers**, so no single bypass, refactor, or reviewer lapse can breach it.

> **Don't remove one layer because the others exist.** Each catches what the others structurally cannot.

## The three layers
| Layer | When it fires | Catches | Typical mechanism |
|---|---|---|---|
| **1 · Authoring-time** | as the change is written (agent/dev) | the mistake before it's committed | a pre-write hook (e.g. a `guard_*` script the agent runs), an editor/lint rule |
| **2 · Build-time** | in CI / local build, on every change | anything that slipped past layer 1, incl. non-agent contributors | a failing test (architecture test, convention test, grep gate), a required CI job |
| **3 · Runtime** | in the running system | anything that slipped past 1 & 2, incl. data-plane bugs invisible in tests | a DB constraint / trigger / row-level-security policy / fail-closed default |

A guardrail with only one layer is a documentation note, not a guardrail. Where a runtime backstop is
possible, it is mandatory — it is the only layer that holds when the code is wrong.

## What earns a guardrail
Anything whose breach is **silent, hard to reverse, or unauditable**: money/percentage/determination
writes, tenant isolation, immutability of an audit chain, effective-dated correctness, module boundaries,
determinism in filed figures, secrets handling. If getting it wrong wouldn't be obvious in a normal test
run, it needs the runtime layer especially.

## Companion disciplines (enforced alongside the layers)
- **Always-gated, never delegable.** A fixed list of actions requires an explicit human decision every
  time — prod deploy, real-DB (prod) migration, security-risk acceptance, scope change, content-pack/config
  publish to prod, ADR ratification, merge-to-main. Agents *prepare* the gate package; a human *decides*.
  These are never auto-inherited across a session handover.
- **Maker ≠ checker.** Where separation of duties is mandated, the actor who produced a change cannot be
  the one who approves it — route to a distinct human, or hold.
- **Fail closed.** Absence of context (no bound tenant, no resolved capability, an unhealthy dependency)
  means *no data-plane work / deny*, never a permissive default.
- **Never route around a hook.** A guard block is a signal to prepare the proper gate package — not an
  obstacle to bypass. Routing around it (a second write path, an admin bypass, a peer doing the blocked
  action for you) defeats the invariant and is itself a defect.
- **No secrets in repo artifacts.** Reference credentials/keys by name only, in any committed or published
  artifact (code, docs, PRs, pages).
- **Honesty over optics.** Report real-vs-stubbed, green-vs-red, done-vs-parked truthfully. A stub is named
  `*Stub` and registered. Greening a check you didn't run — or attesting a doc you didn't refresh — is
  falsifying a record.
- **Config, not code.** Variation between instances (jurisdictions, tenants, customers) lives in
  configuration/content, never in `if (instance == …)` branches or per-instance tables. A spine change to
  support a new instance is a design failure.
- **Determinism in decided figures.** Money and percentages use exact decimal arithmetic with a fixed
  rounding mode — never floating point — anywhere a value can reach a filed/decided artifact.

## Implementing it in a product (the seam)
The *pattern* is this standard; each product supplies the **concrete** enforcement:
1. List the product's invariants (its equivalent of a numbered invariant table in its `CLAUDE.md`).
2. For each, wire all three layers — name the authoring hook, the build-time test, and the runtime backstop.
3. Add a **self-test** that proves the hooks themselves work (a guardrail that can't be verified isn't one).
4. A CI job runs the invariant checks first and cheapest — if it fails, nothing else matters.

*Example (from a product instance):* guarded writes to a percentage/monetary field (e.g. `allocation_pct`
and decided amounts) are enforced by an authoring hook (`guard_fields.py`) + a CI grep + an architecture
boundary test + a DB trigger + a fail-closed tenant context — five mechanisms across the three layers for
one invariant. The *pattern* is what generalizes; the field names are the instance.
