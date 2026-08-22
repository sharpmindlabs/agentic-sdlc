<!--
  SESSION HANDOVER — standard template.
  COPY this file to  docs/handover/handover-YYYY-MM-DD-<outgoing-id>.md  and fill every section.
  Guidance is in <!-- comments --> and _italics_ — delete the guidance as you fill it in.
  Rules: no secrets (names only); honest state (real-vs-stubbed, green-vs-red); a silent gap is a defect.
  See docs/handover/README.md for the drill.
-->

# Session Handover

## 0. At a glance
| | |
|---|---|
| **Date / time (UTC)** | _YYYY-MM-DD HH:MM_ |
| **Outgoing id** | _session id / short ref_ |
| **Incoming id** | _if known, else "next id"_ |
| **Reason for handover** | _usage-limit ~90% · human-requested · deliberate stop_ |
| **Deployed demo** | _vNN · <deployed app URL> · login <user/role by name> · internal living-docs pages_ |
| **`main` / product-lineage state** | _e.g. "main at vNN-equiv via PR #NNN (merged / open / blocked)"_ |
| **Usage at handover** | _approx weekly % if known_ |

**State of the build (one paragraph):** _What's true right now. What just shipped, what's mid-flight,
what's blocked on whom. Written so the incoming id needs nothing else to orient._

---

## 1. Handover checklist — tick every box (link the evidence) or mark N/A with a reason
_This is the CLAUDE.md §5 living-docs mandate made concrete. A silent miss is treated as a defect._

**Living documentation**
- [ ] `HANDOFF.md` (root) — new top "PICK UP HERE" block + refreshed NEXT-UP queue → _branch/commit_
- [ ] Knowledge-base deploy-log page — deploy history + feature status current → _version #_
- [ ] Work tracker — ticket statuses/transitions reflect reality → _tickets touched_
- [ ] Product-management console page — stamped to deployed vNN + backlog/feature-status current
- [ ] User-guide page — stamped + any new user-facing feature documented
- [ ] Reference-guide page — stamped + method/roles/gates current
- [ ] KB `docs/**` — specs / ADRs / data-model / data-dictionary / traceability current
- [ ] Deploy manifest — `.version` + every living-docs-checklist entry true (after real refresh)
- [ ] Living-docs verification script exits 0 (if a drop happened this session)

**GitHub / source**
- [ ] Everything committed + pushed — no local-only work (container is ephemeral)
- [ ] Open branches listed with purpose (see §3)
- [ ] Open PRs listed with CI status + what's blocking + whose gate (see §3)
- [ ] Git worktrees noted — which are active vs disposable

**Deployment**
- [ ] Deployed version verified live (root 200, `/api/v1/` 401)
- [ ] Deploy channel documented + confirmed working (see §4)

**Scheduled triggers**
- [ ] Cadence heartbeat re-armed / handed to incoming id → _next fire time_
- [ ] 6-hour deploy trigger state noted
- [ ] Any `send_later` one-shots / other Routines listed (see §4)

---

## 2. What shipped this session (merged and/or deployed)
_Bullet list. For each: what, the ticket/ADR, the branch/PR/drop, and "merged to main? / deployed to demo vNN?".
Distinguish DEPLOYED from MERGED from BUILT-ONLY. Keep illustrative/SME-unratified figures labelled._

---

## 3. In-flight work — exact resume instructions
_For each stream the next id must continue. Be concrete enough to resume with no context._

| Stream | Branch / PR | State | **Next concrete step** | Gotchas |
|---|---|---|---|---|
| _e.g. Slice C_ | _claude/…-v2_ | _CI running / Verifier PASS / blocked_ | _e.g. "poll run #NNN; if green open merge PR"_ | _renumber V27→V37; ADR collision_ |

_Running CI (workflow_dispatch = NO webhook, must poll): list run ids + branches + ETA.
Running background agents: list agentId + task + how to resume (SendMessage) or that they're disposable._

---

## 4. Environment, credentials & deploy runbook (NO secrets — names + validity only)
- **Deploy channel:** _how the VM is driven (e.g. ARM REST `runCommand` via `scratchpad/armrun.sh`; SSH key present? az CLI? — state what's available and what's stale)._ 
- **Credential state:** _which env vars are valid vs stale, and why (e.g. "ARM_CLIENT_SECRET valid after archive/unarchive; a mid-session rotation leaves a running session stale — env injects at start only")._
- **VM / drop facts:** _RG, VM name, app dir on host, compose file, volume names (pgdata / cert), FRONTEND_PORT, the KC-gate `--no-deps` note, NEVER `down -v`._
- **Scheduled triggers:** _cadence trigger id + next fire; 6h deploy trigger id; any send_later ids._
- **Scratchpad state:** _what lives there and that it is EPHEMERAL (wiped on container recycle) — anything durable must be in the repo._

---

## 5. Open RAID / gotchas the next id MUST know
_The traps that will bite. Examples that have actually bitten before:_
- _Branch-protection ruleset requires PRs to update existing branches → push a NEW `-vN` branch per iteration._
- _The infra guard blocks `git push … \bmain\b` — a branch name containing "main" can't be pushed to._
- _Un-CI-gated lineage accumulated test debt — the integration/context-load tier is the real gate, not `be:build`._
- _ADR-number collisions across parallel branches → renumber before recording ratification._
- _Migration version collisions (branch-base vs lineage) → renumber the new `V<n>` before landing._
- _backend-integration timeout cap vs a fully-green (slower) suite._

---

## 6. Gated items awaiting the sponsor (decisions pending — never auto-approve)
_List each: what it is, what was prepared, and exactly what decision is owed. Keep these OUT of the
autonomous queue. (prod deploy/schema · external-IdP trust · external-unauthenticated go-live ·
content-pack publish-to-prod · security-risk (G5) acceptance · ADR ratification · merge-to-main.)_

---

## 7. NEXT-UP BUILD QUEUE (ordered — the incoming id works top-down)
_Mirror / update the queue in HANDOFF.md. Mark each item: autonomous-build vs gated-at-go-live.
Group: (a) finish in-flight, (b) next autonomous, (c) approved-to-build (gated at prod), (d) later._

---

## 8. How to resume (incoming id: do these first)
1. Read this snapshot, then `HANDOFF.md` (top block), then `docs/handover/README.md`.
2. Read `CLAUDE.md` (invariants + §5 living-docs + §6 HITL) and `docs/program-operating-model.md`.
3. Verify the live demo: `curl -sS -o /dev/null -w '%{http_code}' <deployed app URL>/` (expect 200) and `/api/v1/` (expect 401).
4. Poll any in-flight CI runs listed in §3 (no webhooks on workflow_dispatch).
5. Re-arm the cadence heartbeat if it isn't already (§4).
6. Pick up the top of the §7 queue.
