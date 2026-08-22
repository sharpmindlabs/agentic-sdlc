# 23 — KPIs & Reports Catalog

**The consolidated metrics-and-reports view across the lean-8 roles.** This section pulls each role's
KPIs-with-targets out of its operating doc into one place, adds the **per-process** KPI families that cut
across roles, and catalogs the **standard reports** each role produces and consumes. It is a rollup, not a new
source: every number below is owned by, and must stay consistent with, the role doc it links to.

> **When this section and a role doc (or a normative doc) disagree, the source wins and this rollup is the
> defect.** Role docs live in [`roles/`](roles/README.md); targets ultimately trace to the NFRs
> ([`../sad-nfr.md`](../sad-nfr.md) §4), the charters ([`../role-charters.md`](../role-charters.md)), and
> [`../../CLAUDE.md`](../../CLAUDE.md) §5.

---

## 1. Per-role KPI tables

### 1.1 Product Manager — [`roles/product-manager.md`](roles/product-manager.md) §17
| Metric | Target |
|---|---|
| Requirement → delivery lead time | trending down burst-over-burst |
| Stories traceable both ways (BR↔FR↔story↔PR↔test) | 100% |
| Sponsor decision-turnaround (memos/acceptances answered) | ≤ 1 checkpoint |
| Silent-scope incidents | 0 |
| Stories recommended for acceptance with an unresolved S1/S2 or red check | 0 |
| BRD↔FSD consistency drift at any gate | 0 |
| Release notes / increment narratives BR-traceable + honest real-vs-stubbed | 100% |
| Checkpoint delivered per burst day | 100% |

### 1.2 Business Analyst — [`roles/business-analyst.md`](roles/business-analyst.md) §17
| Metric | Target |
|---|---|
| Gate packages traceability-clean | 100% |
| Orphan FRs / stories | 0 |
| ACs meeting the quality bar (observable · threshold · failure path) | 100% |
| Glossary drift (a term redefined elsewhere) | 0 |
| RAID review cadence kept | 100% of scheduled sweeps |
| Stories entering the pipeline that fail a later DoR check | ~0 |

### 1.3 Architect / Tech Lead — [`roles/architect-tech-lead.md`](roles/architect-tech-lead.md) §17
| Metric | Target |
|---|---|
| Spine changes for a new content pack (NFR-12 — the thesis metric) | 0 |
| ArchUnit boundary + guarded-write suite green streak | unbroken on `main` |
| ADR coverage (no significant decision found only in code) | 100% |
| p95 latency held (NFR-2) on new surfaces | meet or exceed budget |
| Reproducibility designed-for (NFR-7 — snapshot/PDF) | 100% of finalization paths |
| Second guarded-write paths / jurisdiction branches approved | 0 |
| Design ref present before implementation (DoR) | 100% of non-trivial stories |
| Code↔SAD/D3b drift open at gate | 0 |

### 1.4 Software Engineer — [`roles/software-engineer.md`](roles/software-engineer.md) §17
| Metric | Target |
|---|---|
| ACs demonstrably met per story (DoD) | 100% |
| Every mutation path emits its audit event | 100% |
| Guarded-field writes routed through `AdjustmentService` | 100% (0 direct) |
| Undeclared stubs (a stub not named/declared/fail-safe) | 0 |
| CI green after merge (no red `main` introduced) | 100% |
| Docs-in-code delta shipped in the same PR | 100% |
| PR size (diff, where feasible) | ~≤ 400 lines |
| Edits outside the assigned module path | 0 |

### 1.5 Test Engineer — [`roles/test-engineer.md`](roles/test-engineer.md) §17
| Metric | Target |
|---|---|
| Escaped S1/S2 defects to prod | 0 / near-0 |
| Golden-fixture coverage per program (F1–F6) | 100% complete before "done" |
| Flake rate (quarantined same-day) | < 1% |
| Conformance suites green streak | unbroken on `main` |
| Coverage vs D13 targets (per level) | meet or exceed per level |
| AC → test traceability | 100% (every AC has a test) |
| Reproducibility (snapshot value-identical / PDF byte-identical) | 100% per release |
| Test-exit reports attached to G5/G6 packages | 100% |

### 1.6 Security Engineer — [`roles/security-engineer.md`](roles/security-engineer.md) §17
| Metric | Target |
|---|---|
| Patch-SLA adherence (critical ≤ 72h · high ≤ 2wk) | 100% |
| Unreviewed risk-tagged PRs | 0 |
| Open suppressions (all justified + expiring) | trending down; none expired-and-live |
| P1 security incidents (residency / chain / guarded-bypass) | 0 (drill-tested response if ever not) |
| Critical/high vuln SLA breaches | 0 |
| G5 gate pass-rate (assembled + recommendation on time) | 100% of releases |
| Findings actionable (fix + owner) | 100% |
| Mean time to remediate (MTTR) — critical / high | ≤ 72h / ≤ 2wk |

### 1.7 Platform Engineer (DevOps / SRE) — [`roles/platform-engineer.md`](roles/platform-engineer.md) §17
**Build-and-ship (DevOps):**
| Metric | Definition | Target |
|---|---|---|
| Deploy frequency | Deploys reaching an environment / period | Trending up; on-demand to Stage |
| Deploy lead time | Merge → Stage available | Trending down |
| Change-fail rate | Deploys causing a rollback/hotfix ÷ deploys | < 15% ("elite" band) |
| Rollback / restore time | Time to execute the cheapest effective lever | **< 5 min** |
| Pipeline flake rate | Flaky CI runs ÷ runs | < 1%; quarantined w/ ticket |
| Env drift incidents | Non-IaC changes detected | **0** (back-ported ≤ 24h) |
| Prod-change record coverage | Prod changes with a G6/G7 record | **100%** |
| Renderer pin coverage | FormTemplate versions with a pinned renderer image | **100%** (NFR-7) |

**Run-and-reliability (SRE):**
| Metric | Definition | Target |
|---|---|---|
| SLO attainment | SLOs meeting target over window | Meet the NFR targets (§19.2) |
| Error-budget burn | Budget consumed ÷ available / window | Within policy band (§19.3) |
| MTTR by severity | Detect → resolve, per sev | Trending down; P1 fastest |
| Alert precision | Alerts that led to an action ÷ alerts fired | High; 2×-no-action → rewritten/deleted |
| Postmortem action closure | Closed postmortem actions ÷ opened | High; overdue P1 blocks next non-essential release |
| Missed P1 notifications | P1s where the sponsor was not engaged | **0** |
| Emergency-change frequency | Hotfixes/emergencies / period | Watched — a rising rate is a reliability signal |
| Audit-chain integrity (SLO-7) | Verified ÷ total | **100%** (any miss = P1) |

### 1.8 Release / Change Manager — [`roles/release-change-manager.md`](roles/release-change-manager.md) §17
| Metric | Definition | Target |
|---|---|---|
| Change-failure rate | Prod changes causing rollback/hotfix ÷ prod changes | Low; trending down |
| Prod-change record coverage | Prod changes (incl. config/content pack) with a record | **100%** |
| Rollback-rehearsal coverage | Releases with a rehearsed/provable rollback before G6 | **100%** |
| Emergency-change retro completion | Emergency changes with a completed retro | **100%** |
| Release lead time | Green scope → prod | Trending down |
| Reconciliation cleanliness | Prod changes matched to a record (Argo/Unleash/Flyway diff) | **100%** (any gap = P1) |
| Note accuracy | Release notes traceable to stories/FRs | 100% (changelog-by-construction) |
| Train adherence | Trains departing on cadence | On schedule (no holding the train) |

### 1.9 Orchestrator (flow/cadence — folds the former Scrum Master §R3)
Carried by the main session ([`roles/README.md`](roles/README.md#the-orchestrator)); tracked as flow health,
not a spawnable role's KPI slice.
| Metric | Target |
|---|---|
| Median blocked-age during bursts | < 4h |
| Checkpoint delivered per burst day | 100% |
| "Surprise" slips (late without prior blocked/flag) | 0 |
| Merge-conflict rate across parallel worktrees | near 0 |
| Migration-bearing stories in flight at once | ≤ 1 |
| HANDOFF.md freshness (updated at every merge + before stop) | 100% |
| Impediments escalated within the 30-min clock | 100% |

---

## 2. Per-process KPI families

The cross-role families the checkpoint and gate packages roll up. Each maps to the roles that own its inputs.

### 2.1 Delivery & flow
Lead time (requirement→delivery, merge→Stage, green→prod), deploy frequency, WIP / blocked-age, merge-conflict
rate, checkpoint cadence. **Owners:** Orchestrator (flow) · PM (lead time) · Platform Engineer (deploy freq /
lead time). Sources: §1.1, §1.7, §1.9; [`14-product-and-project-management.md`](14-product-and-project-management.md) §5.

### 2.2 Quality
AC→test traceability, escaped S1/S2, golden-fixture + conformance coverage, flake rate, reproducibility
(value-identical snapshot / byte-identical PDF), ADR coverage, docs-in-code delta, "no red `main`". **Owners:**
Test Engineer · Software Engineer · Architect/Tech Lead · Verifier (gate). Sources: §1.3–§1.5;
[`10-testing-strategy.md`](10-testing-strategy.md).

### 2.3 Security
Patch-SLA adherence (critical ≤ 72h / high ≤ 2wk), MTTR critical/high, unreviewed risk-tagged PRs, open
suppressions (justified + expiring), P1 security incidents (residency / audit-chain / guarded-bypass), G5
pass-rate. **Owners:** Security Engineer · Security Reviewer (per-PR gate). Sources: §1.6;
[`09-security.md`](09-security.md).

### 2.4 Reliability / SRE
SLO attainment + error-budget burn (per cell), MTTR by severity, alert precision, postmortem-action closure,
missed-P1 notifications, audit-chain integrity (SLO-7, no budget), capacity watermarks. **Owner:** Platform
Engineer (run-and-reliability half). Sources: §1.7; [`19-sre-observability-and-slos.md`](19-sre-observability-and-slos.md),
[`20-incident-management-and-production-issue-resolution.md`](20-incident-management-and-production-issue-resolution.md).

### 2.5 Release / change
Change-failure rate, prod-change record coverage (incl. config + content pack), rollback-rehearsal coverage,
reconciliation cleanliness, release lead time, emergency-change frequency + retro completion, note accuracy,
train adherence. **Owners:** Release / Change Manager · Platform Engineer (mechanics). Sources: §1.7, §1.8;
[`17-release-management.md`](17-release-management.md), [`18-change-management.md`](18-change-management.md).

---

## 3. Standard reports — who produces / consumes what

| Report | Produced by | Consumed by | Cadence / trigger |
|---|---|---|---|
| **Daily checkpoint** (Shipped / In-flight / Blocked / Real-vs-stubbed / Decisions-needed) | Orchestrator + PM | Sponsor, all roles | Per burst day |
| **BRD / roadmap / release notes / increment value narrative** | [PM](roles/product-manager.md) | Sponsor, BA, Release/Chg Mgr | On change / per release |
| **G0 / G3 scope packages** | [PM](roles/product-manager.md) | Sponsor (decides) | Per requirements / per burst |
| **DoR verdict + traceability (BR→FR→story)** | [BA](roles/business-analyst.md) | Arch/TL, Orchestrator, Test | Per story |
| **ADRs · design notes · G1/G2 packages · `VERDICT/FINDINGS/ADR_NEEDED/NOTES`** | [Arch/TL](roles/architect-tech-lead.md) | Sponsor, SWE, Verifier | Per significant decision / per story |
| **Structured implementation return + docs-in-code delta** | [SWE](roles/software-engineer.md) | Arch/TL (review), Test | Per story |
| **Test-exit report (`EXIT_CLEAN/WITH_RISKS/BLOCK`) + fixture/conformance status** | [Test Engineer](roles/test-engineer.md) | Sec, Release/Chg Mgr, sponsor (G5/G6) | Per story / per gate |
| **Adversarial review findings** | Verifier (sub-agent) | Orchestrator, SWE, Arch/TL | Pre-PR |
| **Threat models · scans · G5 security package + recommendation** | [Security Engineer](roles/security-engineer.md) | Sponsor (accepts risk), Release/Chg Mgr | Per new surface / per release |
| **Deploy records · deploy-log page · SBOMs · drift reports** | [Platform Eng](roles/platform-engineer.md) (DevOps half) | Release/Chg Mgr, sponsor, HANDOFF | Per drop / weekly |
| **Weekly SLO / error-budget report · incident records · blameless postmortems + tracked actions · G8 package** | [Platform Eng](roles/platform-engineer.md) (SRE half) | PM (freeze rec.), sponsor, Release/Chg Mgr | Weekly / per incident |
| **G6 gate package · change records · release notes · reconciliation report** | [Release / Change Mgr](roles/release-change-manager.md) | Sponsor (decides), Platform Eng | Per release / per change |
| **HANDOFF.md** (build state, decisions, gotchas, RAID, resume) | Orchestrator (steward) — all roles contribute | Next session (human or agent) | Every merge + before any stop |

---

*Trailer.* Sources: the eight role docs in [`roles/`](roles/README.md) (§17 each) and
[`roles/README.md`](roles/README.md); [`../role-charters.md`](../role-charters.md) §R1–§R11;
[`../sad-nfr.md`](../sad-nfr.md) §4 (NFR/SLO targets); [`03-raci.md`](03-raci.md);
[`14-product-and-project-management.md`](14-product-and-project-management.md) §5;
[`17-release-management.md`](17-release-management.md); [`18-change-management.md`](18-change-management.md);
[`19-sre-observability-and-slos.md`](19-sre-observability-and-slos.md);
[`20-incident-management-and-production-issue-resolution.md`](20-incident-management-and-production-issue-resolution.md);
[`../../CLAUDE.md`](../../CLAUDE.md) §5. Authored 2026-08-21 as part of the lean-8 bible assembly.
