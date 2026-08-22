# 08 — Infrastructure and Environments

> Part of the ASDLC KB. Environment topology, Infrastructure-as-Code, GitOps promotion, and secrets —
> and where the HITL gates sit in the delivery chain. Normative source: `docs/devops-cicd.md` (D14) and
> `docs/sre-runbook.md` (D15); the environment/GitOps work is tracked as the DevOps story **the environments story**.

---

## 1. Environment topology

**Chain per regional cell:** `dev → test/QA → staging → prod` (operating model §4). **v1 = US cell
only**; other cells (UK/EU/CA/MENA/AU) are stamped later from the same OpenTofu modules — cell-stamping
is automation-ready from day one. The practical working topology the DevOps environment work (the environments story)
delivers is **Dev / Stage / Prod** with GitOps auto-sync on the lower tiers and a manual, gated Prod.

| Env | Cluster | Purpose | Data | Sync policy |
|---|---|---|---|---|
| **dev** | AKS `dev` (shared per program) | Trunk auto-deploy; ephemeral PR namespaces (`pr-{n}`, TTL ~2 h idle) | Synthetic seed | Argo CD **auto-sync** on merge to `main` |
| **test/QA** | AKS `test-us` | Stable integration; nightly full suites | Synthetic | Auto-sync, promotion tag |
| **staging** | AKS `staging-us` | Prod-shaped rehearsal: k6, chaos, ZAP full, UAT, **migration + rollback rehearsal** | Synthetic at scale | Auto-sync from release tag |
| **prod** | AKS `prod-us` | Production | Real (tenant, in-cell) | **Manual sync, gated G6/G7** |

Each cell env stamps the full data plane (SAD §3): AKS with 3 node pools (app / data-adjacent / jobs),
Postgres HA + PITR, Kafka (3 brokers), Redis, OpenSearch, Temporal, Keycloak, APISIX ingress +
ModSecurity WAF, Vault agent injection, and the OTel collector → Prometheus/Loki/Tempo/Grafana. The
**control plane** (tenant registry, router, licensing, provisioning) is a single global deployment with
its own dev/staging/prod chain, from the same repo (Spring profile `controlplane`).

---

## 2. Infrastructure as Code (OpenTofu + Helm)

- **OpenTofu** modules define the cell and control-plane infrastructure. A **new cell = one OpenTofu
  root-module instantiation** (`infra/tofu/envs/{cell}-{env}`) + one Argo CD app-of-apps instance +
  a Vault namespace + a region-pinned runner group. **No code changes** — the infra analog of NFR-12.
- **Helm** charts + Kustomize overlays per env define the workloads.
- **IaC or nothing.** No hand-edited infrastructure (`kubectl apply` of unversioned YAML, console
  changes). Break-glass changes are back-ported to IaC within 24h (`docs/role-charters.md` §R7).
- The autonomy line is mechanized: `guard_infra.py` blocks `tofu/terraform apply|destroy`,
  `helm install|upgrade`, `kubectl` against a cluster, and `argocd app sync|delete|set` from an agent
  session (§04.2.3). Agents **author** IaC; they never **apply** it to a real target.

---

## 3. GitOps promotion (Argo CD)

**Argo CD app-of-apps**, Kustomize overlays per env, Unleash flags, APISIX canary. One release train
runs through the chain; **images are built once and promoted by tag reference only — never rebuilt per
environment**, so what was tested is what ships (signature verified at admission in every cluster).

```
PR ──merge──▶ main ──auto──▶ dev ──nightly suites──▶ test/QA
                 │
                 └─ release/v{semver} tag ──auto──▶ staging ──G6──▶ prod overlay PR ──G7 manual sync──▶ prod-us
```

- **dev / test / staging:** Argo CD **auto-sync** — agent-autonomous promotion under the ratified policy.
- **prod:** **manual + gated.** Prod promotion is `workflow_dispatch`-only, through **GitHub Environments
  with required reviewers** — the deploy cannot run until a a human (the sponsor) approves. This is the G6/G7
  boundary expressed in the delivery machinery itself.

---

## 4. Database migrations across environments (Flyway)

- **Flyway** runs migrations **automatically on non-prod** (dev/test/staging) as part of the GitOps sync.
- **On prod, migrations fail closed until a human approves.** Merging a migration PR **never** runs it
  against a real database — applying any migration to a real DB is an **always-gated** step (§04.2.2),
  distinct from the deploy. Staging is where migration + rollback are **rehearsed** before prod.
- Migration discipline (one per story, flat sequential, immutable, serialized) is enforced in CI and
  detailed in §05.10 and §12. The `guard_infra.py` hook blocks `flyway migrate` / `gradlew flywayMigrate`
  from agent sessions entirely.

---

## 5. Secrets (Vault / Key Vault)

- **Vault or it doesn't exist.** Secrets live in Vault (agent injection into pods); never in code, env
  files committed to the repo, or docs. 90-day rotation; JIT flows for humans and Claude identities alike
  (`docs/role-charters.md` §R7).
- Azure **Key Vault** backs the cloud-managed secrets where a managed service is used; Vault is the
  portable primary.
- **Never commit secrets** (Developer guardrail); the Security Reviewer checks for secrets in
  code/env/logs and PII in error messages/notification bodies on every risk-tagged PR.
- Integration/connector credentials are Vault-held, never inline; egress is allow-listed per connector
  (`docs/security-compliance.md` §2.2).

---

## 6. Residency in the infrastructure

Residency is enforced by **provisioning, not code** (an ADR). Region-pinned runner groups keep CI/test
processing in-cell; region-pinned data plane keeps tenant data in-cell; the LiteLLM allow-list restricts
AI inference to **in-region endpoints only** (config-enforced, alerted). Cross-cell movement is
aggregates only. See §09 and §05.5.

---

## 7. Where the gates sit in the chain

| Transition | Autonomy | Gate |
|---|---|---|
| PR merge → dev (auto-sync) | Autonomous (auto-merge policy) | G4 |
| dev → test/QA → staging | Autonomous | — |
| staging: k6 / ZAP / migration rehearsal | Autonomous | feeds G5/G6 |
| Pre-release security sign-off | Human | **G5** |
| Release/CAB approval + deploy window | Human | **G6** |
| **Apply migration to real (prod) DB** | Human | **always gated** |
| prod promotion (workflow_dispatch + required reviewer) | Human | **G7** |
| Post-deploy incident/postmortem | Human sign-off | **G8** |

---

*Trailer.* Sources: `docs/devops-cicd.md` (D14) §1–§4, `docs/sre-runbook.md` (D15), `docs/sad-nfr.md`
§3, an ADR, `.claude/hooks/guard_infra.py`, DevOps environment story **the environments story**. Last updated
2026-08-14 (v1.0).
