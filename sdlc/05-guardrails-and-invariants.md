# 05 — Guardrails and Invariants

> Part of the ASDLC KB — the keystone section. Every non-negotiable invariant, the mechanism(s) that
> enforce it, and the specific failure mode it prevents. These are the *product* invariants (`CLAUDE.md`
> §2); the *method* invariants are in §00.5. Sources: `CLAUDE.md` §2, `.claude/hooks/*`,
> `.github/workflows/ci.yml`, the ArchUnit tests under `backend/app/src/test/.../arch/` and each
> `module/*/…ArchitectureTest.java`, the ADR log.

---

## 1. The enforcement philosophy: three walls, in lockstep

An ASDLC invariant is never protected by a single mechanism. The keystone example, the guarded-write
path, is protected by **three independent mechanisms that must all agree** — and removing one because
the others exist is itself a defect. From `GuardedWriteRulesTest.java`'s own doc comment:

1. the **PreToolUse hook** (`guard_fields.py`) stops an agent writing the code in the first place;
2. the **ArchUnit test** fails the build if such code arrives by any other route (a human, a merge, a
   generator);
3. **CHECK constraints + append-only triggers** on the underlying table stop a raw SQL path.

> *"Defence in depth is the point. Do not remove one because the others exist."*

The general pattern, applied to every invariant below:

```
authoring-time block (hook)  →  build-time fail (ArchUnit / CI grep)  →  runtime backstop (DB constraint/RLS/trigger)
```

Prompts express intent; these mechanisms enforce it. When a wall blocks you, **stop and report** — never
route around it (`developer.md` guardrails; §04.7).

The enforcement pattern as a flowchart — a write attempt meets each independent wall in turn, and **any
wall can deny**; only passing all of them allows the change through:

```mermaid
flowchart TD
  WRITE["Write attempt<br/>(agent Edit/Write · human · merge · generator · raw SQL)"] --> HOOK{"PreToolUse hook<br/>(guard_fields / guard_infra)"}
  HOOK -->|"agent authoring a violation"| DENY1["DENY (exit 2)<br/>agent cannot author it → stop & report"]
  HOOK -->|"pass / not an agent edit"| ARCH{"Build-time<br/>ArchUnit + CI grep"}
  ARCH -->|"violation arrived by any other route"| DENY2["DENY — build fails<br/>(human, merge, generator caught here)"]
  ARCH -->|"pass"| DB{"Runtime backstop<br/>DB CHECK / RLS / append-only trigger"}
  DB -->|"raw SQL / bypass path"| DENY3["DENY at the database<br/>(UPDATE/DELETE refused; RLS filters)"]
  DB -->|"pass"| ALLOW["ALLOW — sanctioned change"]

  classDef deny fill:#F5ECEC,stroke:#B85A8C,stroke-width:2px;
  classDef ok fill:#ECEFF5,stroke:#1F9E7A,stroke-width:2px;
  class DENY1,DENY2,DENY3 deny;
  class ALLOW ok;
```

Which walls apply depends on the **invariant family** — not every invariant has all three:

| Invariant family | Hook (authoring) | Build-time (ArchUnit / CI) | Runtime (DB / RLS / trigger) |
|---|---|---|---|
| **Guarded writes** (§2) | `guard_fields.py` | `GuardedWriteRulesTest` + CI grep | CHECK + append-only `adjustment` trigger |
| **Config, not code** (§3) | — | `MigrationConventionsTest` + TL/Verifier review | — |
| **Effective-dating** (§4) | — | resolver review; Verifier boundary probe | overlap-exclusion constraint; `daterange @> asOf` |
| **Tenancy & residency** (§5) | — | `MigrationConventionsTest` (RLS present) | `TenantContext` fail-closed + RLS policies |
| **Audit envelope** (§6) | `check_audit.py` (advisory) | Developer/Verifier/TL review | append-only `event`/`adjustment` triggers |
| **Module boundaries** (§7) | — | per-module `*ArchitectureTest` | schema-per-module |
| **Determinism** (§8) | — | Verifier rounding probe | BigDecimal/HALF_EVEN convention |
| **Autonomy line** (§04.2.3) | `guard_infra.py` | — | GitHub Env reviewer + Argo manual sync (§17.6) |

The guarded-write family is the only one with a wall at **every** layer — which is why it is the keystone
example (§2). Families with a gap (e.g. no authoring hook for module boundaries) rely on the build-time
wall as the hard stop; the design goal is at least one **build-failing** mechanism per family so a
violation can never reach a running system silently.

---

## 2. Invariant 1 — Guarded writes

**The rule (`CLAUDE.md` §2.1).** Guarded percentage fields (`guarded_pct`, `allocation_pct`), guarded
determinations, and decided monetary figures (`certified_amount`, `approved_amount`, `decided_amount`,
`locked`) are writable **only** through `AdjustmentService` — mandatory comment, clamp 0–100, lock check,
hash-chained audit. **No second write path, no admin bypass, in any channel** (UI, API, bulk, ingestion,
AI-accept).

**Why (an ADR).** These figures are what a client files and defends under audit. A single sanctioned
write path means every change — regardless of channel — carries the same mandatory comment, clamp, lock
check, and audit event. Uniformity is the defensibility.

**The three walls, in lockstep — all must agree:**

| Wall | Artifact | What it does |
|---|---|---|
| Hook | `.claude/hooks/guard_fields.py` — `GUARDED` regex + `PATTERNS` (Java setters, field assign, SQL UPDATE) + `ALLOW` path list | Blocks an agent's Edit/Write that assigns a guarded field outside the sanctioned path (exit 2) |
| ArchUnit | `backend/app/src/test/java/<base-package>/arch/GuardedWriteRulesTest.java` — `GUARDED_SETTERS` list + `ALLOWED_CALLER_PACKAGES` | Fails the build if any class outside `..internal.adjustment..` / `..kernel.guard..` calls a guarded setter |
| CI grep | `.github/workflows/ci.yml` "No direct writes to guarded fields" step | Blocks everything not caught by the hook (humans, merges, generators) |
| DB | CHECK constraints + append-only triggers on `adjustment` (and the guarded columns) | Stops a raw SQL path; `event`/`adjustment` refuse UPDATE/DELETE |

**The lockstep obligation.** `guard_fields.py`'s `GUARDED` regex, `GuardedWriteRulesTest`'s
`GUARDED_SETTERS`, and the CI grep pattern **must be kept in agreement**. Adding a new guarded field or a
new orchestrator package requires updating **all three in the same PR** (`HANDOFF.md` §5). The comment in
`GuardedWriteRulesTest` literally says *"Keep in lockstep with .claude/hooks/guard_fields.py GUARDED."*

**The orchestrator pattern.** The guarded setter is public but guarded *at the call site*: the only
sanctioned caller lives in `module.<x>.internal.adjustment.*`. The first guarded-write story established
the pattern (an allocation-step adjustment service on the first guarded-write path).

> **Example (from a product instance).** Three live guarded writes accreted across stories, each
> illustrating a variation of the same pattern:
>
> | Field | Orchestrator service | Channel/method |
> |---|---|---|
> | `allocation_pct` (the allocation step) | `..internal.adjustment.*` | manual |
> | `certified_amount` | `CertifiedAmountAdjustmentService` | `computed`, forced `SYSTEM` channel |
> | `approved_amount` | `ApprovedAmountAdjustmentService` | `manual`, **ambient** channel (a deliberate contrast) |

**Failure mode prevented.** A decided figure changed outside the audited path — no mandatory comment, no
clamp, no lock check, no hash-chained event — producing a number the client cannot defend and an auditor
cannot trace. The hook makes an agent unable to author it; ArchUnit/CI make any other route fail the
build; the DB trigger makes a raw SQL edit impossible.

**Live example of the wall working — the `verify:hooks` self-test.** `.claude/hooks/verify.sh` asserts
the walls are real: `r.setGuardedPct(95)` in a service → BLOCK; the same in `AdjustmentService` → ALLOW; a
SQL `UPDATE ... SET guarded_pct` → BLOCK; and — critically — the block still fires **from a subdirectory
CWD** (`tsub` cases), because a single `cd backend` once bricked every hook for a session when hook
commands used CWD-relative paths (an ADR). `npm run verify:hooks` runs all 8 assertions; CI runs the
same via the "Hook self-test" step. Green = the factory works.

---

## 3. Invariant 2 — Config, not code

**The rule (`CLAUDE.md` §2.2).** No jurisdiction-specific table, column, or `if (state == …)`. A new
jurisdiction = author a **content pack** (versioned, effective-dated content bundle). A spine change for a
new program is a **design failure**.

**Why (an ADR).** Launch scope is ~45+ programs; per-jurisdiction code would not scale. The scaling
axis is *authoring throughput*, not engineering. NFR-12 — "zero spine change for a new content pack" — is
the thesis metric.

**Enforcement:**

| Wall | Artifact | What it does |
|---|---|---|
| ArchUnit / migration test | `MigrationConventionsTest.noJurisdictionSpecificSchema` | Fails the build on a jurisdiction-named table/column in a migration |
| Tech Lead review | `tech-lead.md` checklist: *"any jurisdiction-specific branch/table/column? → reject, make it content pack config"* | Design-time rejection |
| Verifier | `verifier.md` angle 2: *"config-not-code (any jurisdiction branch?)"* | Adversarial catch before PR |

**Failure mode prevented.** The 46th jurisdiction requiring a code change and a redeploy instead of a
content edit — the exact scaling wall the content-pack model exists to avoid.

---

## 4. Invariant 3 — Effective-dating + snapshots

**The rule (`CLAUDE.md` §2.3).** Every rule/parameter/form/config resolves **as-of the filing period**;
finalization pins the VersionSet; **filed claims never recompute.**

**Why (an ADR).** Rules and forms change; a filed claim must reproduce forever, byte-identical, years
later under audit.

**Enforcement + mechanics:**

- All content pack artifacts carry `(valid_from, valid_to)` with an overlap-exclusion constraint.
- Resolvers (`RuleSet`/`Parameter`/`EligibilityModel`/`CalculationGraph`) use `daterange @> asOf` — never
  a "latest" fallback.
- **Half-open boundary (`HANDOFF.md` §4, hard-won).** Postgres two-arg `daterange(valid_from, valid_to)`
  is half-open `[)` — `valid_to` is **exclusive**; the boundary day belongs to the successor version.
- Finalization pins a **VersionSet** onto the `ComputationRun`; the renderer is version-pinned per
  `FormTemplate`; output packages are snapshot-pinned.
- Verifier failure-path angle explicitly probes **effective-date boundaries** and FY/timezone edges.

**Failure mode prevented.** A rule change silently re-flowing into an already-filed claim, so the
re-computed number no longer matches what the authority received — an indefensible discrepancy.

---

## 5. Invariant 4 — Tenancy & residency

**The rule (`CLAUDE.md` §2.4).** Every tenant-scoped table carries `tenant_id` + RLS. Processing (incl.
AI, search, telemetry, CI data) stays in-cell. Test data is synthetic — never real tenant data.

**Why (an ADR).** Residency (UK/UAE etc.) binds storage, processing, AI, and search; residency is by
provisioning, not code.

**Enforcement + mechanics:**

| Wall | Artifact | What it does |
|---|---|---|
| Migration test | `MigrationConventionsTest` | Fails the build unless every tenant-scoped table has `tenant_id`, **ENABLE and FORCE** RLS, and a `<table>_tenant_isolation` policy |
| Runtime | `TenantContext` | **Fails closed** — no bound context means no data-plane work, not a default tenant |
| Runtime | RLS policies | Postgres row filtering per tenant |
| Test/Security | conformance suites (visibility axes, residency fail-closed); Verifier IDOR angle | No cross-tenant leakage; no cross-cell processing |

**The bug it prevents is invisible in test.** `MigrationConventionsTest` fails the build if RLS is
missing because *the bug it prevents is invisible in test and leaks tenant rows in production*
(`CLAUDE.md` §9). This is why the check is a build-failing convention test, not a code review nicety.

**Failure mode prevented.** One tenant reading another tenant's rows; region-pinned data processed
outside its cell (including CI/test data or log shipping).

---

## 6. Invariant 5 — Universal audit envelope

**The rule (`CLAUDE.md` §2.5).** Every mutation emits a **hash-chained** Event: who · what · when ·
**how (channel)** · where-from · why. Sensitive reads are audited too.

**Why (an ADR).** A tamper-evident chain is the evidence. Timeline, notifications, staleness, and
search are all driven off the same event stream (outbox + Kafka).

**Enforcement + mechanics:**

- **Append-only:** `event` and `adjustment` **refuse UPDATE/DELETE at the trigger level**. Corrections
  are **new compensating rows**, never edits — *"a chain you can quietly rewrite is not evidence"*
  (`CLAUDE.md` §9).
- **Advisory hook:** `.claude/hooks/check_audit.py` (PostToolUse) **warns** when a change adds a mutating
  path (`@PostMapping`/`@PutMapping`/`@PatchMapping`/`@DeleteMapping`/`@Transactional`) but no audit
  emission (`eventPublisher`/`publishEvent`/`auditService`/`Timeline`…) is detected. It nudges, never
  blocks — the emission may be covered by an interceptor.
- **Developer new-entity checklist** requires an audit event emission; **Verifier** and **Tech Lead**
  both check "audit event emitted for every mutation."
- The audit discipline is applied to the **program itself**: every agent action is taken under a role
  service identity (`claude-role-<name>`) with logged rationale (`role-charters.md` §0.1.3).

**Failure mode prevented.** A mutation with no trace of who/what/when/how, or an audit trail that can be
silently rewritten — either of which destroys the evidentiary value of the whole record.

---

## 7. Invariant 6 — Module boundaries

**The rule (`CLAUDE.md` §2.6).** No cross-module imports outside `*.api` packages; no cross-schema SQL.
ArchUnit enforces this.

**Why (an ADR).** Modular monolith first, services later — hard boundaries make extraction a refactor,
not a rewrite. The seams are pre-declared (SAD §1.2).

**Enforcement:** per-module `…ArchitectureTest.java` (one per module, plus a cross-module
`ModuleBoundaryArchitectureTest`) fail the build on a cross-module import outside an `*.api` package or a
cross-schema query. Module boundaries are exposed only through published `*.api` ports (e.g. an additive
`output.api.OutputInstrumentApi.getByParentId` read port; the `record.api.RecordLifecycleApi`).

**Failure mode prevented.** Hidden coupling that turns the monolith into a big ball of mud and makes the
pre-declared extraction seams impossible to cut later.

---

## 8. Invariant 7 — Determinism

**The rule (`CLAUDE.md` §2.7).** BigDecimal + HALF_EVEN in calc paths. **Never floating point** for
money or percentages.

**Why (an ADR).** Defensible numbers require deterministic, reproducible arithmetic; a snapshot re-run
must be value-identical.

**Enforcement + mechanics (`HANDOFF.md` §4):**

- Calc paths use `BigDecimal` + `HALF_EVEN`, and **never `kernel.money.Money`** in calc — its constructor
  is `HALF_UP` (wrong rounding for the calc DAG). Money is fine outside calc.
- `ComputationRun.finalizedAt` is stamped `Instant.now().truncatedTo(MICROS)` to match the `TIMESTAMPTZ`
  column, else the write-response and a later read disagree (was a real AC6 failure).
- A worked example computes `outcome_variance = approved − certified` via `BigDecimal`/`HALF_EVEN`.
- Verifier failure-path angle probes 0/100 boundaries and rounding.

**Failure mode prevented.** A cent-level rounding drift or a float representation error in a filed credit
figure; a re-run that produces a different number than the original filing.

---

## 9. The design constants (sponsor-directed, CI-enforced)

Not "invariants" in the data-integrity sense, but enforced walls all the same (`CLAUDE.md` §4,
`design-conformance` CI job):

The specific values are the product's (its `CLAUDE.md` §4 design system); the *pattern* — that design
constants are grep-enforced in CI, not left to reviewer vigilance — is the method.

| Constant | Rule (bind to the product's design system) | CI enforcement |
|---|---|---|
| Theme | The approved palette; **retired colour families banned** (named hex codes grep-blocked) | "Retired colours must not reappear" — grep fails build |
| Type | The approved type scale/weights only; **disallowed weights banned** | "A disallowed font weight is not permitted" — grep fails build |
| Icons | SVG line icons; **no emoji** in product UI | "No emoji in product UI" — grep fails build |
| Tokens | Semantic tokens only; never a literal hex in a component | UX review + `tokens.css` consumption |

---

## 10. Migration discipline (a method invariant with teeth)

- **One migration per story**, flat sequential `V<n>__…`, immutable once merged.
- **`V1__baseline.sql` establishes only the invariant spine** (tenancy + RLS pattern, hash-chained
  `event`, outbox, `adjustment` ledger, `config_setting`, `version_set`). Domain tables arrive one
  migration per story, generated from `docs/data-model.md`.
- **Immutability is CI-enforced:** the "Migrations are immutable" job fails the build if a PR modifies or
  deletes an existing migration (computed against the merge-base with `fetch-depth: 0`; the guardrail
  **fails closed** if it cannot evaluate — never a silent no-op).
- **Serialization:** only one migration-bearing story in flight at a time, to avoid `Vn` collision. The
  number is the next free lane **at merge time** — rebase onto latest `main` and re-confirm before the
  PR. See §12 for the full mechanics.

---

## 11. The self-test — proving the walls are real

`.claude/hooks/verify.sh` (`npm run verify:hooks`) runs **8 assertions** proving both guard hooks block
what they must and allow what they must, including from a subdirectory CWD (the ADR regression
guard). CI runs the same as its first "Hook self-test" step, before anything else — *"if this job fails,
nothing else matters."* Phase B of the build playbook mandates verifying the factory on a deliberately
bad diff before any real building: spawn the Verifier on a direct `guarded_pct` write; the hook must block
and the agent must report it. **Green = the factory works.**

---

## 12. Summary table — invariant × mechanism × failure mode

| # | Invariant | Primary enforcement | Failure mode prevented |
|---|---|---|---|
| 1 | Guarded writes | hook + ArchUnit + CI grep + DB trigger (lockstep) | undefendable credit figure changed off-path |
| 2 | Config, not code | `MigrationConventionsTest` + TL/Verifier review | jurisdiction #46 needing a code change |
| 3 | Effective-dating + snapshots | `daterange @> asOf` + VersionSet pin + Verifier | rule change re-flowing into a filed claim |
| 4 | Tenancy & residency | `MigrationConventionsTest` (RLS) + `TenantContext` fail-closed + RLS | cross-tenant row leak (invisible in test) |
| 5 | Audit envelope | append-only triggers + `check_audit.py` + review | untraceable or rewritable mutation |
| 6 | Module boundaries | per-module ArchUnit tests | hidden coupling; uncuttable seams |
| 7 | Determinism | BigDecimal/HALF_EVEN convention + Verifier | rounding/float drift in a filed figure |
| — | Design constants | `design-conformance` CI grep jobs | sponsor-directed look/feel regressions |
| — | Migration discipline | immutability CI job + serialization + `MigrationConventionsTest` | `Vn` collision; rewritten history |

---

*Trailer.* Sources: `CLAUDE.md` §2/§4/§9, `.claude/hooks/{guard_fields,guard_infra,check_audit}.py` +
`verify.sh`, `.github/workflows/ci.yml`, `backend/app/src/test/java/<base-package>/arch/
{GuardedWriteRulesTest,MigrationConventionsTest}.java` + per-module `*ArchitectureTest.java`, the
architecture ADRs, `HANDOFF.md` §4/§5. Enforcement flowchart + per-family wall table added
in v1.1 (§1). Last updated 2026-08-14 (v1.1).
