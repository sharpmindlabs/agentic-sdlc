# 07 — Architecture

> Part of the ASDLC KB. The architectural shape that the method presumes and protects: the modular
> monolith, module boundaries, spine-vs-content-pack (config-not-code), the event/audit/outbox backbone,
> and effective-dating. This section is a method-oriented tour — the normative sources are
> `docs/sad-nfr.md` (D3), `docs/technical-spec.md` (D3b), and the ADR log.

---

## 1. Modular monolith first (an ADR)

A **single deployable** with **hard module boundaries**: schema-per-module, imports only through
`*.api` packages, ArchUnit-enforced. Extraction seams are pre-declared (SAD §1.2) so a future service
split is a **refactor, not a rewrite**.

Why this matters to the method: agents can be given a **single module as their write scope** (the
Developer's "never edit outside your assigned module path"), and parallel stories can run in isolated
worktrees without stepping on each other — precisely because the boundaries are real and enforced.

```
                         ┌──────────────────────────────────────────────┐
                         │              single deployable                │
                         │  ┌─────────┐ ┌─────────┐ ┌─────────┐  …       │
   *.api ports only ───► │  │ module  │ │ module  │ │ module  │          │
   (no cross-module      │  │ record  │ │ output  │ │ downstr.│          │
    import elsewhere)    │  └────┬────┘ └────┬────┘ └────┬────┘          │
                         │       │ schema-   │ per-      │               │
                         │       │ per-module│ module    │               │
                         │  ┌────┴───────────┴───────────┴────┐          │
                         │  │        shared-kernel            │          │
                         │  │ TenantContext · Money · ids(v7) │          │
                         │  │ AdjustmentService SPI · audit   │          │
                         │  │ envelope · visibility Spec      │          │
                         │  └─────────────────────────────────┘          │
                         └──────────────────────────────────────────────┘
```

The same structure rendered, with the boundary rule drawn as the only legal cross-module edge (a `*.api`
port) and every illegal edge implicitly refused by ArchUnit (§1.2):

```mermaid
flowchart TD
  subgraph DEPLOY["single deployable (modular monolith)"]
    A["module: record (example)"]
    B["module: output (example)"]
    C["module: downstream (example)"]
    subgraph API["published *.api ports (the ONLY cross-module surface)"]
      P1["output.api.OutputInstrumentApi"]
      P2["record.api.RecordLifecycleApi"]
      P3["evidence.api.EvidenceItemApi"]
    end
    KERNEL["shared-kernel<br/>TenantContext (fail-closed) · Money · UUIDv7<br/>AdjustmentService SPI · event envelope · visibility Spec"]
  end
  A -->|"depends on"| KERNEL
  B -->|"depends on"| KERNEL
  C -->|"depends on"| KERNEL
  C -->|"legal: via port"| P1
  B -->|"legal: via port"| P2
  B -. "ILLEGAL: direct import → ArchUnit fails build" .-> A
```

### 1.1 The shared-kernel

The `shared-kernel` (Gradle module) holds what every module depends on and no module may fork:
`TenantContext` (fails closed), `Money`, UUID v7 ids, the RFC-9457 error model, the **event envelope**,
the **AdjustmentService SPI**, and the visibility-Specification interface. Domain modules depend on the
kernel; they never depend on each other except through `*.api`.

### 1.2 Module boundary enforcement

Each module ships a `…ArchitectureTest.java` (ArchUnit). They fail the build on: a cross-module import
outside an `*.api` package; a cross-schema SQL query. Cross-module needs are met by **published API
ports** — e.g. `output.api.OutputInstrumentApi`, `record.api.RecordLifecycleApi`,
`evidence.api.EvidenceItemApi`. Extending a boundary means adding an **additive** port (as the example
story added a `getByParentId` read port), not reaching into another module's internals. See §05.7.

---

## 2. Spine vs. content pack (config-not-code · an ADR)

The single most important architectural idea: the **spine** is program-agnostic; **per-jurisdiction (or
per-tenant/per-variant) behaviour is content**, delivered as a **content pack**.

- **Spine** = the modules, engines, schema, and invariants. It knows nothing about any specific
  jurisdiction or variant. It has no jurisdiction-specific table, column, or `if (variant == …)`.
- **Content pack** = a versioned, effective-dated content bundle: rules (DMN eligibility), evidence schema,
  calc DAG, forms, lifecycle, authority interaction, downstream rules, playbook, scripts, manifest.

```mermaid
flowchart LR
  subgraph SPINE["SPINE — program-agnostic (no jurisdiction table/column/if)"]
    ENG["engines: eligibility (DMN) · calc DAG · render"]
    SCH["schema + invariants (guarded writes · audit · RLS)"]
    RES["resolvers: daterange @&gt; as_of"]
  end
  subgraph CARTA["CONTENT PACK: Jurisdiction A (content, effective-dated)"]
    GA["rules · calc DAG params · forms · lifecycle · authority · downstream"]
  end
  subgraph CARTB["CONTENT PACK: Jurisdiction B"]
    NY["…"]
  end
  subgraph CART45["CONTENT PACK: Nth program"]
    N45["authored, not coded"]
  end
  CARTA -->|"resolved as-of filing period"| RES
  CARTB --> RES
  CART45 --> RES
  RES --> ENG
  SPINE -.->|"NFR-12: zero spine change for a new content pack"| CART45

  classDef spine fill:#ECEFF5,stroke:#4A5876,stroke-width:2px;
  class SPINE spine;
```

A new jurisdiction is a **new content pack**, authored — not new code. The metric is **NFR-12: zero spine
change for a new content pack**, the platform's thesis. `V1__baseline.sql` establishes only the invariant
spine; the first jurisdiction's content is a *content* migration + golden fixtures, not spine code.

> **Example (from a product instance).** `main` computed a real jurisdiction's figure purely from content
> pack content and effective-dated parameters — a base rate, an uplift, and a minimum-spend threshold —
> with **no jurisdiction-specific code**. Changing those statutory values is a pure effective-dated
> parameter edit (no code, no graph change).

---

## 3. The calculation DAG (an ADR)

Calculation is a **typed-node DAG** with **per-node provenance**. Parameters resolve as-of the filing
period; arithmetic is BigDecimal-deterministic; scenarios are parallel evaluations. Every figure is
traceable to the nodes and parameters that produced it — *defensible numbers, not just numbers.* The DAG
executor is core IP; fixture discipline (§10) is mandatory around it.

Eligibility is a separate engine: Flowable **DMN**, three-valued (true/false/needs-review), authored per
content pack. The eligibility result hands off to the calc DAG through a fixed gate-key/output-key
convention.

---

## 4. Effective-dating everywhere (an ADR)

Every rule/parameter/form/config carries `(valid_from, valid_to)` with overlap-exclusion. Resolvers use
`daterange @> asOf` — **never a "latest" fallback**. Finalization **pins a VersionSet** onto the
`ComputationRun`; the renderer is pinned per `FormTemplate` version; output packages are snapshot-pinned. The
consequence: **filed claims never recompute** and a historical re-render is trivial and byte-identical.

Half-open boundary reminder (`HANDOFF.md` §4): `daterange(valid_from, valid_to)` is `[)` — `valid_to`
is exclusive; the boundary day belongs to the successor version. This is the kind of edge the Verifier
probes. See §05.4.

---

## 5. Events, audit, and the outbox (an ADR)

Integration between modules is **event-driven** over a **transactional outbox** (Debezium / Kafka
Connect) publishing CloudEvents; consumers are idempotent. One event catalog (SAD §1.4) feeds Timeline,
notifications, staleness, and search — decoupling the modules while keeping a single source of activity.

The **audit envelope** rides the same discipline: every mutation emits a **hash-chained** Event (who /
what / when / how-channel / where-from / why). `event` and `adjustment` are **append-only** — UPDATE and
DELETE are refused at the trigger level; corrections are compensating rows. See §05.6.

```
   mutation in a module
        │  (same transaction)
        ▼
   domain row write  ──►  outbox row  ──►  Debezium/Kafka Connect  ──►  Kafka (CloudEvents)
        │                                                                    │
        ▼                                                          ┌─────────┼──────────┬─────────┐
   hash-chained event (append-only)                                ▼         ▼          ▼         ▼
   who·what·when·how·where·why                                  Timeline  notify     search   staleness/AI
```

The same backbone rendered — one transactional write fans out to every consumer, and the append-only
audit event is written in the **same transaction** as the domain row so a mutation can never exist without
its trace:

```mermaid
flowchart LR
  MUT["mutation in a module"] -->|"same transaction"| ROW["domain row write"]
  MUT -->|"same transaction"| EVT["hash-chained event<br/>(append-only: UPDATE/DELETE refused)"]
  ROW --> OUT["outbox row"]
  OUT --> DBZ["Debezium / Kafka Connect"]
  DBZ --> KAFKA["Kafka (CloudEvents)"]
  KAFKA --> TL["Timeline"]
  KAFKA --> NOTIFY["notifications"]
  KAFKA --> SEARCH["search (OpenSearch)"]
  KAFKA --> STALE["staleness / AI"]
  EVT -.->|"operational signal (§19.5): SLO-7 integrity · reconciliation"| OPS["SRE / audit-chain verify"]

  classDef append fill:#ECEFF5,stroke:#1F9E7A,stroke-width:2px;
  class EVT append;
```

The audit event is not only evidentiary — it is an **operational signal** (§19.5): the continuous
hash-chain verification job (SLO-7) and the change-reconciliation control (§18.8) both read this backbone.

---

## 6. Access model (an ADR) — architecture the security posture rests on

Composed, Salesforce-style, in-app manageable: **Profile ∪ PermissionSets** (capability) × **Role
hierarchy** × **Territory** × **Account subtree** × **ABAC/residency** (visibility, narrow-only).
OLS/FLS/UI-component security are admin-managed; closure tables model the hierarchies; **capability is
resolved server-side — never perms in a JWT**. This is why the Security Reviewer's first lens is "is
capability resolved server-side?" and why a list query without its visibility predicate is a finding.
See §09.

---

## 7. Control plane / data plane with regional cells (an ADR)

A **thin global control plane** (registry/routing/licensing) and **fat per-region cells** holding all
tenant data and processing; cross-cell movement is **aggregates only**. Residency is by **provisioning**,
not code. A first release is typically single-cell (one region). This is the architectural basis of the tenancy/residency invariant
(§05.5) and the environment topology (§08).

---

## 8. How the architecture and the method reinforce each other

| Architectural choice | Method consequence |
|---|---|
| Modular monolith + hard boundaries | Agents get a single module as write scope; parallel worktrees don't collide |
| Spine vs. content pack | "New jurisdiction = content" keeps agents out of spine `if`s; Verifier can flag any jurisdiction branch |
| Effective-dating + snapshots | Reproducibility is testable (snapshot re-run value-identical) — a real gate |
| Event/outbox + append-only audit | Every mutation is traceable; the audit hook can check for emission |
| Server-side capability resolution | Security review has a concrete, checkable rule (no perms in JWT) |
| Regional cells | Residency is a provisioning fact the migration test and `TenantContext` enforce |

---

*Trailer.* Sources: `docs/sad-nfr.md`, `docs/technical-spec.md` (D3b), the architecture ADRs,
`CLAUDE.md` §2/§9, `HANDOFF.md` §2/§4. Diagrams added in v1.1: module-boundary,
spine-vs-content-pack, event/audit/outbox backbone. Last updated 2026-08-14 (v1.1).
