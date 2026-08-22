# 19 — SRE, Observability, and SLOs

> Part of the ASDLC KB — Operations, Support & Release (§17–§22). The reliability model under Agent-First
> development: SLIs / SLOs / error budgets, the observability stack, the golden signals, the alerting →
> on-call flow, agent-assisted triage with a human incident sponsor, capacity/performance (k6), and the
> audit/event backbone as a first-class operational signal. Normative source: `docs/sre-runbook.md`
> (D15). Builds on §11.5 (observability wired at build time), §08 (environments), §20 (incidents).

---

## 1. The reliability model

Claude carries the **SRE / Observability** charter (R11, today held by the Orchestrator — §02.3.1) as the
**always-on first responder**: it watches, correlates, diagnoses, executes *pre-approved reversible*
diagnostics and mitigations, and prepares the incident narrative. **A named human is the incident
sponsor** for anything irreversible — the same HITL line as everywhere else (§04). Nothing in the SRE role
authorizes an ungated prod mutation (D15 preamble).

Reliability is **wired at build time, not bolted on** (§11.5): a new module ships with RED metrics, trace
spans on engine evaluations, and Operational-event feed wiring on failure paths, reviewed at the PR
(role-charters §R11). Observability is a Definition-of-Done concern, not an afterthought.

```mermaid
flowchart LR
  SLI["SLIs<br/>(what we measure)"] --> SLO["SLOs<br/>(targets, §2)"]
  SLO --> EB["Error budgets<br/>(1 − target, §3)"]
  EB --> POL["Budget policy<br/>(release cadence lever, §3)"]
  OBS["Observability stack<br/>OTel → Prom/Loki/Tempo/Grafana (§4)"] --> SLI
  OBS --> ALERT["Alerting (§6)"]
  ALERT --> ONCALL["Agent triage +<br/>human sponsor (§7)"]
  ONCALL --> INC["Incident mgmt (§20)"]
  INC --> PM["Postmortem → backlog"]
  PM -.feeds.-> SLO
```

---

## 2. SLIs and SLOs

An **SLI** is a measured ratio (good events ÷ valid events); an **SLO** is a target on an SLI over a
window. SLOs derive directly from the NFR table (D3 §4) and are measured **per cell** — SLI computation
happens in-cell (residency, §05.5); only the aggregate SLO numbers roll up to the fleet view (§4.4).

The SLO catalog (D15 §1.1), abbreviated to the load-bearing entries:

| ID | SLO | SLI (how measured) | Target | Window |
|---|---|---|---|---|
| SLO-1 | App availability / cell | non-5xx, non-timeout ÷ valid requests at APISIX | **99.9% monthly** | 30d |
| SLO-2 | API read latency | p95 server-side, `GET`, excl. compute jobs | **p95 < 300 ms** | 28d |
| SLO-3 | API write latency | p95 server-side, writes, excl. `202` async | **p95 < 600 ms** | 28d |
| SLO-4 | Calc-run completion | ComputationRuns completing < 30s (async) | **99% < 30s; 99.9% eventual** | 28d |
| SLO-5 | Ingestion success | IngestionRun ending `committed` ÷ started | **99%; staged→committed p95 < 15 min** | 28d |
| SLO-6 | Notification delivery | delivery rows `delivered` ÷ dispatched | **99.5% within 5 min** (in-app/email) | 28d |
| **SLO-7** | **Audit-chain integrity** | hash-chain verify job: verified ÷ total | **100% — any failure is a P1, not budget burn** | continuous |
| SLO-8 | Temporal workflow health | not-stuck ÷ running | **99.5%** | 7d |
| SLO-9 | Search freshness | event → OpenSearch visibility lag p95 | **< 60 s** | 7d |
| SLO-10 | Durability posture | PITR restore-point age; quarterly restore test | **RPO ≤ 15 min; RTO ≤ 4 h** | continuous/quarterly |

**SLO-7 is special — it is a binary integrity invariant, not a budgeted target.** The audit chain
(§05.6) either verifies or it does not; there is **no acceptable error budget** for a broken chain. It is
expressed as an SLO only so it is dashboarded, and its violation is a P1 security incident (§6, §20), not
budget erosion. This is the reliability model recognizing that some invariants are walls, not dials — the
same distinction the guardrails make (§05).

---

## 3. Error budgets (the release-cadence lever)

Budget = `1 − target` over the window. For SLO-1 (99.9% / 30d) that is **43.2 min / cell / month**. The
budget is not a vanity metric — it is a **direct input to release cadence** (D15 §1.2, §17.3), and the
policy is a proposed human-ratified artifact:

| Budget remaining | Consequence |
|---|---|
| **> 50%** | Normal release cadence (§17.3) |
| **10–50%** | Releases to the cell need explicit SLO-impact discussion in the G6 checklist; flag rollouts pause at current cohort |
| **Exhausted** | **Feature releases to the cell freeze** — fixes/security only, still via G6/G7; SRE prepares a reliability review for the G8 sponsor |

**Budget exhaustion is a feature-freeze *recommendation* to the sponsor — his call, SRE's data** (§11.5).
The agent brings the burn-rate evidence; the human decides whether to freeze. This is "AI proposes, human
disposes" applied to reliability economics.

**Burn-rate alerting** is multiwindow / multi-burn-rate (D15 §1.3): a fast burn (14.4× over 1h, confirmed
on a 5-min window) pages P2; steady erosion (1× over 3d) tickets P4. Both windows must exceed the rate to
fire, which suppresses flappy pages.

---

## 4. The observability stack and the golden signals

### 4.1 The pipeline (per cell, frozen stack)

```mermaid
flowchart TD
  APP["Spring Boot app<br/>OTel SDK (auto + manual spans)"] --> COL
  TW["Temporal workers<br/>OTel interceptors"] --> COL
  EDGE["APISIX · Kafka clients · JVM"] --> COL
  COL["OTel Collector (per cell)<br/>batch · tail-sample · PII redaction · route"]
  COL --> PROM["Prometheus<br/>(metrics)"]
  COL --> LOKI["Loki<br/>(structured logs, trace_id)"]
  COL --> TEMPO["Tempo<br/>(traces)"]
  PROM --> GRAF["Grafana (per cell)"]
  LOKI --> GRAF
  TEMPO --> GRAF
  PROM -.aggregate SLO only.-> FLEET["Control-plane Grafana<br/>(fleet view — no raw data crosses a cell)"]

  classDef res fill:#ECEFF5,stroke:#1F9E7A,stroke-width:2px;
  class COL,FLEET res;
```

The manual spans matter: OTel auto-instrumentation is supplemented with **manual spans around engine
evaluations** (D3b §12) — DMN eligibility, calc-DAG nodes, render, AI runs, ingestion stages — so the
*defensible-numbers* paths are traceable node-by-node.

### 4.2 The golden signals (RED per module)

The observability idiom is **RED — Rate, Errors, Duration** — one dashboard per module (D15 §3), labelled
by `module` + route template (never raw path, never `filing_id`/`run_id` on histograms — cardinality
control, D15 §2.3). This maps the classic golden signals onto the modular monolith:

| Golden signal | Where it lives |
|---|---|
| **Latency** | Duration (p50/p95/p99) per module + top routes → SLO-2/3 |
| **Traffic** | Rate per module route |
| **Errors** | Errors per module → SLO-1 |
| **Saturation** | DB pool, Redis hit rate, node-pool pressure, Kafka storage, connection saturation (§8) |

### 4.3 Standard attributes

Every span (and bounded metric) carries `tenant_id`, `program`, `filing_id`, `run_id` (where applicable),
`module`, `cell`, `env`, `workflow_type` (D3b §12). High-cardinality IDs live on **spans/logs** (where
per-entity investigation happens), not on histogram metrics.

### 4.4 Residency

**All telemetry stays in-cell** (NFR-5, §05.5): Prometheus/Loki/Tempo/Grafana are per cell; only
pre-computed **aggregate SLO recording rules** federate up to a control-plane Grafana. No raw logs,
traces, or events cross a cell boundary; CI/synthetic probes use synthetic data only. Residency is an
observability constraint, not just a data-plane one.

---

## 5. The audit/event backbone as an operational signal

The audit chain and event backbone (§05.6, §07.5) are not only evidentiary — they are **operational
telemetry**:

- **Audit-chain integrity (SLO-7)** is verified by a continuous job; any hash mismatch or gap is a **P1**
  (§6, alert AL-01) treated as potential tamper until proven a storage fault.
- **Reconciliation** diffs Argo/Unleash/Flyway history against change records; an unmatched prod change is
  a **P1 process breach** (§18.8) — the event backbone catches a change that skipped the gate.
- **Outbox depth and consumer lag** on the event topics (`domain.events.*`, `notify.requests`, `ingest.*`)
  are watched signals: the outbox is the source of truth, so a broker outage is *degradation, not loss* —
  events buffer and drain (§20 runbook 6.3).

The program treats its own event stream the way the product treats a tenant's: as the single, tamper-
evident record that drives Timeline, notifications, staleness, search — **and** operations.

---

## 6. Alerting → on-call flow

Severities (D15 §4): **P1** page immediately, incident opened, human notified regardless of hour · **P2**
page on-call · **P3** ticket next business day · **P4** informational/digest. Routing: Alertmanager per
cell → on-call page + `notify` to the program channel; **every P1/P2 auto-opens an incident record**.

The always-P1 security/integrity alerts (D15 §4) — no budget, immediate human engagement:

| Alert | Signal | First response |
|---|---|---|
| **Audit-chain verification failure** | hash mismatch/gap (SLO-7) | open incident, snapshot evidence, engage Security, escalate G8; treat as tamper until disproven |
| **Residency violation attempt** | egress denial / collector export outside cell / LiteLLM allowlist reject | confirm blocked; capture source+identity; Security notified; incident even if fully blocked |
| **Guarded-write bypass attempt** | direct UPDATE on guarded columns outside `AdjustmentService`, or `PATCH` on a guarded field | identify caller; block credential if suspicious; verify Timeline completeness; Security + G8 |

```mermaid
flowchart TD
  SIG["Signal: burn-rate rule · integrity job · capacity watermark · report"] --> AM["Alertmanager (per cell)"]
  AM --> SEV{"Severity?"}
  SEV -->|P1| P1["Page immediately + open incident<br/>human notified any hour"]
  SEV -->|P2| P2["Page on-call + open incident"]
  SEV -->|P3| P3["Ticket, next business day"]
  SEV -->|P4| P4["Digest / FinOps review"]
  P1 --> TRIAGE["Agent triage: what changed?<br/>(Argo syncs · flags · content pack publishes · traces)"]
  P2 --> TRIAGE
  TRIAGE --> MIT{"Reversible mitigation<br/>pre-approved?"}
  MIT -->|yes| AUTO["Agent executes lever<br/>(kill-switch → retract → revert)"]
  MIT -->|"irreversible (failover/schema/data fix)"| GATE{"Human sponsor<br/>approves (expedited §18.6)"}
  GATE --> EXEC["Execute"]
  AUTO --> RESOLVE["Resolve → postmortem (§20)"]
  EXEC --> RESOLVE

  classDef p1 fill:#F5ECEC,stroke:#B85A8C,stroke-width:2px;
  classDef gate fill:#E6E9F0,stroke:#B85A8C,stroke-width:2px;
  class P1 p1;
  class GATE gate;
```

---

## 7. Agent-assisted triage + human on-call (the interaction)

```mermaid
sequenceDiagram
    autonumber
    participant Mon as Monitoring<br/>(Prometheus/Alertmanager)
    participant SRE as Claude-SRE<br/>(first responder)
    participant Sec as Security Reviewer
    participant Human as Incident sponsor
    participant Sys as Prod cell

    Mon->>SRE: P1/P2 alert fires → incident auto-opened
    SRE->>Sys: correlate — "what changed?" (Argo sync history, Unleash audit, content pack publishes)
    SRE->>Sys: pull traces (Tempo), logs (Loki), burn dashboards
    SRE->>SRE: form hypothesis + blast radius (one cell? NFR-13)
    alt reversible + pre-approved lever
        SRE->>Sys: execute (flag kill-switch / canary retract / Argo revert on non-prod)
    else irreversible (failover, schema rollback, data fix)
        SRE->>Human: expedited proposal (what · why · rollback · evidence)
        opt security-relevant
            Human->>Sec: consult (recommendation; risk acceptance stays human)
        end
        Human-->>SRE: go / no-go (captured verbatim)
        SRE->>Sys: execute smallest viable change
    end
    SRE->>Human: structured status every 30 min (P1) — state · impact · next update
    SRE->>SRE: resolve → draft postmortem within 48h → G8 sign-off (§20)
```

The division is exact: **the agent investigates and proposes; the human decides the irreversible act.**
The agent's first question is always *"what changed?"* — which is why the change records (§18.8) and the
Argo/Unleash/Flyway histories are the primary triage inputs.

**Honest note (§00.7):** real 24×7 human on-call tooling (pager rotation, escalation policies) is
**aspirational** at authoring — the burst is a small team with the sponsor reachable directly. The
*model* (agent first responder, human sponsor for irreversible) is real and practiced; the *paging
infrastructure* is designed (D15 §5), not fully stood up.

---

## 8. Capacity and performance (k6)

Capacity is watched against the NFR-3 envelope (200 pooled tenants/cell, 5k concurrent users, 10M cost
lines/tenant-FY, 500 concurrent workflows) — D15 §8:

- **k6 load baselines** are re-run before each filing-season peak and as a pre-flight load smoke on the
  release checklist (§17, D16 §4).
- **Watermark alerts** (node pool / PG connections / disk / Kafka storage > 80% sustained 1h) create P3
  tickets → a scaling change (standard change if within pre-approved HPA bounds; normal change if it
  changes topology — §18.2).
- **Unit economics per tenant** (API requests, AI tokens, storage, workflow-hours, render minutes,
  notification volume — D15 §8) feed FinOps cost-per-tenant / cost-per-filing dashboards; a finding that
  changes architecture goes through an ADR + G1-class review (§18.5).

---

## 9. RACI — SRE and observability

Columns: SRE (Orch-carried) · DevOps (Orch-carried) · Developer (Dev) · Security Reviewer (Sec) · Test
Engineer (Test) · Human sponsor (Human).

| Activity | SRE | DevOps | Dev | Sec | Test | Human |
|---|---|---|---|---|---|---|
| Define SLIs/SLOs from NFRs | **R/A** | C | C | C | C | I |
| Wire RED metrics + spans at build (PR) | C | C | **R** | C | C | A |
| Author alert rules (promtool-tested) | **R/A** | R | C | C | I | I |
| Watch burn rate / error budget | **R/A** | C | I | I | I | I |
| **Recommend feature freeze on budget exhaustion** | **R** | C | | C | | **A** |
| Audit-chain integrity watch (SLO-7) | **R** | C | I | **R** | I | **A**(G8) |
| Triage P1/P2 (what changed?) | **R/A** | C | C | C | I | I |
| Execute reversible mitigation (non-prod / lever) | **R/A** | R | C | C | | I |
| **Irreversible mitigation (failover / schema / data fix)** | R(prep) | R(prep) | C | C | | **A** |
| k6 capacity baseline + watermark response | **R/A** | R | C | | R | I |
| Draft postmortem (blameless) | **R** | C | C | C | C | **A**(sign-off) |

Exactly one **A** per row; the sponsor is **A** on every irreversible/gate row (freeze decision,
irreversible mitigation, G8 sign-off).

---

*Trailer.* Sources: `docs/sre-runbook.md` (D15) §1–§8, `docs/sad-nfr.md` §4 (NFR table), `docs/technical-
spec.md` (D3b §5/§12), `CLAUDE.md` §2.5, the architecture ADRs, §11.5. Diagrams: 4 (2 flowchart, 1 flowchart,
1 sequence). Honest notes on on-call tooling per §00.7. Last authored 2026-08-14 (v1.1 / Agent-First
Development).
