# 09 — Security

> Part of the ASDLC KB. The security posture the method enforces: the authorization model (including the
> honest fail-closed stubs pending the real identity module), RLS/tenancy/residency, secrets, the G5
> review, and the threat posture. Normative source: `docs/security-compliance.md` (D12) and
> `docs/access-model-and-permissions.md`.

---

## 1. The authorization model (an ADR, normative in access-model doc)

Capability and visibility are **composed**, Salesforce-style, and **admin-managed in-app**:

- **Capability = Profile ∪ Permission Sets** — 14 profiles, 4 scopes; additive sets; time-boxable.
- **Visibility = Role hierarchy × Territory × Account subtree × ABAC/residency** — all **narrow-only**
  filters (a filter can only remove access, never grant it).
- **Enforcement layers = OLS → FLS → UI-component**, admin-managed, deny-at-coarser-wins; a hidden field
  **never leaves the API**. All of it sits over **Postgres RLS** tenant isolation.
- **Capability is resolved server-side — never perms in a JWT.** This is an invariant, not a performance
  trade-off; the Security Reviewer and Tech Lead both reject "perms in JWT for performance."
- **Authentication = Keycloak** (OIDC/SSO/MFA, BYO-IdP brokering, SCIM). **External parties** (client
  respondents, external signers) get **OTP-scoped sessions** with consent capture — short-lived
  audience-scoped JWTs (`aud=portal|signer`), server-side scope.
- **Guarded fields change only via the audited adjustment path regardless of privilege — no admin bypass
  exists by design** (§05.2).

---

## 2. Honest stubs — the fail-closed authz posture pending the identity module

**Honesty over optics** applies hardest to security. Until the full identity/authz module is built,
authorization is **stubbed honestly and fail-closed**, not faked as complete:

- A stub is named `*Stub`, registered in the real-vs-stubbed register, carries a `TODO(<story-id>)`, and
  is **disclosed** in the agent return and the daily checkpoint.
- `TenantContext` **fails closed**: no bound context ⇒ **no data-plane work**, never a default tenant.
  A stub that cannot resolve a principal must deny, not wave through.
- Real-vs-stubbed is reported truthfully at every checkpoint (`role-charters.md` §0.1.10). A demo never
  presents a stub as real.
- Concrete parked example (`HANDOFF.md` §6): the non-prod `DemoAuthTenantFilter` had an unresolved
  HTTP-round-trip account-creation failure — it is **preserved and disclosed** on a branch, not silently
  shipped. the prod-auth story (prod-auth wiring) and the tenancy story (tenancy/licensing) are explicitly **human-gated /
  deferrable**, not quietly stubbed-as-done.

The rule: a security stub must **fail safe and be visible**. An invisible or fail-open stub is a defect,
not a shortcut.

---

## 3. Tenancy, residency, and RLS

- Every tenant-scoped table: `tenant_id` + **ENABLE and FORCE** RLS + a `<table>_tenant_isolation`
  policy — build-enforced by `MigrationConventionsTest` (§05.5). The bug it prevents (a missing policy)
  is **invisible in test and leaks tenant rows in production**, which is why it is a build-failing
  convention.
- Processing (incl. AI, search, telemetry, CI data) **stays in-cell**; cross-cell movement is aggregates
  only. Region-pinned runners keep CI in-cell; the LiteLLM allow-list restricts inference to in-region
  endpoints (config-enforced, alerted).
- **Test data is synthetic — never real tenant data.** CI must never fetch real tenant data or cross a
  region boundary. This is both a Developer guardrail and a Test/QA guardrail.

---

## 4. Threat posture (STRIDE × surfaces)

From `docs/security-compliance.md` §2. Crown jewels, in order: tenant decided data (guarded percentages /
monetary values) → evidence vault (PII + client IP) → content pack rules corpus (vendor IP) →
AI transcripts → credentials → audit-chain integrity → license integrity. Key surface controls:

| Surface | Top threats | Controls (abridged) |
|---|---|---|
| Workbench / API | authz bypass, IDOR, injection | JWT verify at APISIX; **capability re-check server-side**; visibility predicates (raw IDs not honored); RSQL allow-list; RFC-9457 (no stack leaks); **404-not-403 for invisible objects**; rate limits |
| Client / external-signer portal | OTP brute force, session theft, scope escape | 6-digit OTP, 10-min TTL, 5 attempts, per-address rate limit; audience-scoped short JWT; server-side scope; no internal routes in the bundle |
| Evidence vault | malware, exfiltration, tampering | ClamAV on upload; hash-on-ingest; encryption at rest; short-TTL signed URLs; FLS/OLS on metadata; legal hold; access logged to Timeline |
| Content pack studio | malicious/erroneous rule content | maker-checker publish; fixtures gate; canon read-only to tenants; **CEL sandbox** (no side effects, time/complexity budget); signed content versions |
| AI layer | prompt injection, cross-tenant leakage, out-of-region inference | grounding retrieval **visibility-filtered per principal**; interaction inputs treated as **data, never instructions**; output review-gated; in-region endpoints only; no cross-tenant embeddings |
| Ingestion / integrations | credential theft, poisoned data, SSRF | Vault-held creds; per-connector egress allow-list; stage+validate before commit; **guarded targets via adjustments**; webhook signature verify |
| Bulk ops & deletes | mass destruction/exfiltration | preview→approve→apply; allow-listed fields; soft-delete + recovery window; DeletionImpact blocks; export-volume anomaly alerts |
| Control plane / licensing | privilege escalation, entitlement forgery | separate deployment + identity domain; signed license tokens (offline verify); cross-tenant platform actions audited |
| Infra / CI | supply chain, secret leakage | Semgrep/Sonar/Trivy gates; SBOM; image signing; Vault injection; no secrets in repo; region-pinned runners; branch protection + CODEOWNERS |

---

## 5. The G5 security gate

Security review is **continuous** (per risk-tagged PR) and **assembled at G5** (pre-release + on change).
The Security Reviewer (`security-reviewer.md`, read-only) produces a **G5 package**: scans (new / waived
/ fixed) · threat-model deltas · abuse-case test status · secrets audit · residency spot-check · open
risks with a recommendation (accept / mitigate-then-release / block).

**The Security Reviewer recommends; the sponsor decides.** Accepting a security risk is an always-gated HITL
decision — an agent never accepts risk on the sponsor's behalf. Suppressions require written
justification + an expiry. Patch SLAs: critical ≤ 72h, high ≤ 2 weeks.

**Worked example (the example story).** The Security Reviewer found F2/F3 — a negative amount and a currency
mismatch must return **422**, not be silently accepted into a guarded write. Fixed before merge; the
findings were tracked, not waved.

---

## 6. Security as an always-on invariant, not a phase

Several security properties are **invariants enforced mechanically**, not review checklist items:

- Guarded-write path across all four channels (manual/AI/bulk/ingest) — hook + ArchUnit + CI + DB (§05.2).
- Tenant isolation — `MigrationConventionsTest` + RLS + fail-closed `TenantContext` (§05.5).
- Audit chain integrity — append-only `event`/`adjustment` triggers; a chain-verification failure is a
  **P1 incident** with Security (`docs/role-charters.md` §R11).
- Residency — provisioning + config allow-lists; a residency violation is a **P1**.

The Verifier independently probes the security angles (IDOR, FLS leakage, injection, secrets, PII in
errors) on every change before the Security Reviewer's formal pass — two independent read-only adversaries
before any PR.

---

*Trailer.* Sources: `docs/security-compliance.md` (D12) §1–§2, `docs/access-model-and-permissions.md`,
an ADR, `.claude/agents/security-reviewer.md` + `verifier.md`, `CLAUDE.md` §2.4, `HANDOFF.md` §6.
Worked example the example story’s security findings F2/F3 from the fixing PR. Last updated 2026-08-14 (v1.0).
