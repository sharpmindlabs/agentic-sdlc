# 04 — Human-in-the-Loop and Gates

> Part of the ASDLC KB. This section is the authoritative reference for what agents may do autonomously
> versus what requires the human sponsor, the full always-gated list, the escalation / decision-memo
> procedure, and the shape of a gate package. Sources: `docs/program-operating-model.md` §3–§4,
> `docs/release-change-mgmt.md` §1 (ratified auto-vs-gated policy), `CLAUDE.md` §5, `.claude/hooks/
> guard_infra.py`, `.claude/commands/gate.md`.

---

## 1. The core rule

**AI proposes, human disposes.** Agents plan, design, implement, test, secure, and document; **nothing
high-consequence advances without the relevant human sign-off.** The dividing line — the
**auto-vs-gated policy** — is itself a human-ratified artifact (ratified by the sponsor, 2026-08-11,
`docs/program-operating-model.md` §9). The tie-breaker is absolute: **when unsure, treat as gated.**

---

## 2. Autonomous vs. gated

### 2.1 Autonomous (agents act without waiting for a human)

Low-risk **and** reversible:

- Documentation and knowledge-base updates.
- Non-prod CI (build, unit, arch, integration, conformance on branch/test envs).
- Low-risk PR merges **under the ratified auto-merge policy** (see §3).
- Test-environment provisioning and use; dev/stage promotion under GitOps auto-sync.
- Backlog grooming, story decomposition, RAID/traceability upkeep.
- Authoring an ADR as `Proposed` (ratification is gated — see §2.2).

### 2.2 Always gated (the sponsor only — never autonomous)

Irreversible **or** high-consequence. This list is exhaustive and load-bearing — memorize it:

1. **Production deploy.**
2. **Production schema migration.**
3. **Applying *any* migration to a real database** (even non-prod, if it is a real DB — merging a
   migration PR never runs it against a real DB; that execution is a separate gated step).
4. **Security-risk acceptance** (the Security Reviewer *recommends*; only the human accepts risk).
5. **Scope change** (anything that grows or shrinks committed scope routes PM → sponsor).
6. **Content pack publish-to-prod.**
7. **ADR ratification** (`Proposed → Accepted`) — the design commitment is the human's, at the story's
   G-gate.

> **When unsure, treat as gated.** A "tiny" prod change is still a prod change. A migration that "surely
> won't matter" is still a migration.

### 2.3 How the boundary is mechanized

The autonomy line is not merely documented — it is enforced by `.claude/hooks/guard_infra.py`, a
PreToolUse(Bash) hook that **blocks** the commands that would cross it, exit code 2:

| Blocked command class | Why (gate) |
|---|---|
| `kubectl` against a cluster (not `--context kind`) | cluster mutation — G6/G7 |
| `tofu`/`terraform apply`\|`destroy` | IaC apply/destroy — G6/G7 |
| `helm install`\|`upgrade`\|`uninstall` | release change — G6/G7 |
| `argocd app sync`\|`delete`\|`set` | GitOps mutation — G6/G7 |
| `flyway ... migrate`\|`clean`\|`undo`, `gradlew flywayMigrate` | **migration run** — always gated |
| `az ... create`\|`delete`\|`update` | Azure resource mutation — G6/G7 |
| `gh release`\|`workflow create`\|`run`\|`delete` | release/workflow trigger |
| `git push ... main`\|`master` | direct push to main — PR-only policy |

Commands scoped to `localhost`, `docker compose`, Testcontainers, or `--dry-run` are allowed. The hook's
message tells the agent to *prepare the change and hand it to the sponsor — do not attempt an alternate
route.* This is the "guardrails are walls" principle applied to the autonomy line itself.

---

## 3. The auto-merge policy (the routine G4 path)

The sponsor-approved merge policy (`HANDOFF.md` §1; `docs/program-operating-model.md` §9): **auto-merge a
PR to `main` when it is CI-green + Verifier-clean + Security-clean.** That is the whole condition. If any
of the three is not satisfied, the PR is not auto-mergeable and needs either a fix (bounce) or an
explicit sponsor decision (G4 exception).

- **CI-green** = every required CI job passed (guardrails, backend build+unit+arch, integration,
  frontend, e2e, design-conformance). See §11.
- **Verifier-clean** = no unresolved S1/S2 findings.
- **Security-clean** = Security Reviewer verdict PASS, or PASS_WITH_RISKS with the risks explicitly
  accepted by the sponsor at G5.

**Operational caution (learned, `HANDOFF.md` §4).** The GitHub MCP `merge_pull_request` can merge even
when required checks are red or pending — it bypasses branch protection. **Always verify all checks are
green yourself (get_check_runs) before merging. Never merge a red or pending PR.** The policy is the
gate; the tool does not enforce it for you.

**Prod deploy and applying any migration to a real DB stay the sponsor’s explicit gate** — a merged migration
PR is *not* a run against a database.

---

## 4. Escalation and the decision memo

When an agent is **blocked for ~30 minutes of genuine effort**, or faces a **decision outside its
charter**, it does **not guess** on anything high-consequence. It writes a **decision memo** and raises
it to the sponsor or the owning role, and logs it to RAID if it is a risk or issue.

**Decision-memo template** (`docs/role-charters.md` §R1, `program-operating-model` discipline):

```
CONTEXT      — what is true, what is blocked, why it matters now
OPTIONS      — at least two, each with its trade-offs and reversibility
RECOMMENDATION — the agent's recommended option and why
CONSEQUENCES — what follows from each option; what is hard to reverse
ASK          — the specific decision requested, and by when
```

The memo is the unit of escalation. It keeps the human's job to *decide*, not to *investigate* — which
is the entire HITL bargain. A memo that only presents a problem without options is incomplete.

---

## 5. The gate package

Every gate is decided on an **agent-assembled gate package**. The `/gate` command
(`.claude/commands/gate.md`) assembles G0–G8 packages. General shape:

| Element | Content |
|---|---|
| **Gate + decision asked** | Which gate (G0–G8); the exact go/no-go or approve/re-scope decision |
| **Context** | What this covers; what changed since last gate; what is at stake |
| **Evidence** | Diffs, CI results, Verifier + Security verdicts, conformance/fixture status, scans, traceability, migration plan + rollback, blast radius |
| **Options + recommendation** | Where there is a choice (risk accept/mitigate/block; deploy now/defer) |
| **Consequences / reversibility** | What is reversible, how fast (rollback time), what is not |
| **Real-vs-stubbed** | Honest statement of what is genuinely done vs. stubbed (honesty-over-optics) |
| **The ask** | Explicit, decidable, with the decision recorded afterward (Jira/ADR status/change record) |

Gate-specific packages:

- **G4 (merge):** diff + tests + Verifier/Security verdicts + CI status + risk notes.
- **G5 (security):** scans (new/waived/fixed) + threat-model deltas + abuse-case test status + secrets
  audit + residency spot-check + open risks with recommendation (accept/mitigate/block).
- **G6 (release/CAB):** contents traced to stories/FRs + migrations named + rollback rehearsed + flags
  default state + canary plan + health gates + blast radius + comms plan.
- **G7 (deploy):** go/no-go + health-gate definitions + auto-rollback armed + named rollback command.
- **G8 (postmortem):** blameless timeline + root cause (5-whys/causal) + actions with owners + due dates.

The decision, once made, is **recorded with provenance** — a Jira transition, an ADR status change, or a
change record in the DCC — mirroring the product's own audit discipline.

---

## 6. Gate ownership (who assembles what)

From `docs/role-charters.md` §12.1:

| Gate | Package owner (R) | Contributors (C) | Sponsor decides (A) |
|---|---|---|---|
| G0 Requirements | PM/Orchestrator | BA | scope |
| G1 Architecture/design | Tech Lead | UX, BA | design baseline |
| G2 Stack | Tech Lead | DevOps, Security | stack (FROZEN ✓) |
| G3 Sprint/burst plan | PM/Orchestrator | Scrum Master | scope + sequence |
| G4 Merge | Tech Lead (arch) / auto-policy | Dev, Security (risk-tagged) | policy exceptions |
| G5 Security | Security | QA, TL | risk accept/block |
| G6 Release/CAB | Release Mgr/Orchestrator | DevOps, QA, Security | deploy window |
| G7 Prod deploy | DevOps (executes) | RM, SRE | final go |
| G8 Incident/postmortem | SRE | all involved | sign-off + actions |

---

## 7. Anti-patterns (do not do these)

- **Routing around a hook.** If `guard_infra.py` or `guard_fields.py` blocks you, **stop and report** —
  never find an alternate command. A blocked action is a signal to prepare a gate package, not an
  obstacle to bypass.
- **Silent scope creep.** Implementing "just a bit more than the story" is a scope change without a gate.
  One story, nothing more.
- **Accepting risk as an agent.** The Security Reviewer recommends; it never accepts. Presenting
  "PASS_WITH_RISKS" as merge-ready without the sponsor's acceptance is crossing the line.
- **Merging on a pending/red check** because the MCP tool allowed it.
- **Treating "when unsure" as "probably fine."** When unsure, it is gated.

---

*Trailer.* Sources: `docs/program-operating-model.md` §3–§4/§9, `docs/release-change-mgmt.md` §1,
`CLAUDE.md` §5, `.claude/hooks/guard_infra.py`, `.claude/commands/gate.md`, `docs/role-charters.md`
§0.1/§12.1, `HANDOFF.md` §1/§4/§7. Last updated 2026-08-14 (v1.0).
