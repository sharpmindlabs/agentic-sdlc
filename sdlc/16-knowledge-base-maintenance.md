# 16 — Knowledge Base Maintenance

> Part of the ASDLC KB. How **this** KB stays current: ownership, cadence, what triggers an update, the
> versioning and changelog discipline, and the change-control boundary. This section governs the KB
> itself. Sources: `docs/program-operating-model.md` §4 (KB discipline), `docs/role-charters.md` §12.5
> (charter change control), `docs/kb-index.md`.

---

## 1. Why this section exists

The ASDLC KB is only useful if it matches the enforced reality — the hooks, the CI, the charters, the
gates. A KB that has drifted from the walls is not a reference; it is a trap. So the KB is maintained on
the same discipline as the code it governs: owned, versioned, changelogged, and reconciled against source.

**The prime directive:** *if this KB ever disagrees with `CLAUDE.md`, the normative `docs/` set, the
charters, or the actual `.claude/hooks/*` and `.github/workflows/*`, fix THIS KB — the enforced reality
is authoritative.* (§00.5 principle 2, §README §1.)

---

## 2. Ownership

| Responsibility | Role |
|---|---|
| **Steward** (keeps it accurate, applies edits) | Tech Lead role |
| **Accountable** for currency | Product Manager role / Orchestrator |
| **Contributors** (flag drift in their area) | every role — a role that finds its section stale raises it |
| **Ratifies** method changes that move a gate/autonomy line | **Sponsor** — HITL |

Any role may propose a change (retrospectively or ad hoc); the Tech Lead applies it; the sponsor is
informed at the next checkpoint and **must approve if the change moves a gate boundary or an autonomy
line** (§4).

---

## 3. What triggers a KB update (and what does not)

**DO update this KB** when a durable **method** change occurs:

- a new or changed **hook** (`.claude/hooks/*`) or a changed `verify:hooks` assertion set;
- a new or changed **CI gate** (`.github/workflows/*`);
- a change to the **auto-vs-gated policy** or the **auto-merge policy**;
- a new **agent persona** (`.claude/agents/*`) or a materially changed one;
- a change to the **gate model** (a gate added/removed, entry/exit criteria changed);
- a change to **branching/migration/ticketing** rules (e.g. the create-only ruleset, serialization);
- a change to the **environment topology** or the promotion/GitOps flow;
- a new **guardrail/invariant** or a change to how one is enforced;
- a new durable **sponsor preference** about *how we work* (as opposed to how the product looks —
  those go to the sponsor-preferences entry / the design system).

**Do NOT update this KB** for product-feature changes — a new module, a new FR, a schema change, a new
content pack, a UI screen. Those touch the **normative `docs/` set** (BRD/FSD/SAD/data-model/dictionary/API
spec/etc.), not the method KB. The line is: *the KB is the method; the docs are the product.*

**Litmus test:** "Would this change how the *next unrelated story* is built, reviewed, or gated?" If yes
→ the KB. If it only changes *what this one feature does* → the normative docs.

---

## 4. Change control and the autonomy line

Editing this KB follows the same auto-vs-gated logic as everything else:

- **Autonomous (docs are low-risk):** editorial fixes, added examples, clarifications, reconciling a
  section to a hook/CI change that has *already been ratified and merged*.
- **Gated (sponsor decision):** a KB change that **records a change to a gate boundary or an autonomy
  line** — e.g. changing the always-gated list, changing the auto-merge condition, abolishing a gate.
  The *method change itself* is the sponsor's decision (§04.2.2); the KB only reflects it **after**
  ratification. Journal the sponsor's verbatim decision (the decision journal) first, then edit here.

Never let the KB **lead** a gate/autonomy change — it **follows** the ratified decision. The KB is a
mirror of enforced reality, not a proposal for it.

---

## 5. Cadence

- **At every gate-cluster closeout** (a G4→G5→G6 sequence, or the end of a burst), the steward runs a
  **drift check**: does each section still match the hooks, CI, charters, and gates? Reconcile any drift.
- **On any triggering change** (§3), update the affected section **in the same PR** as the method change
  where possible (so the hook change and its KB entry land together), or immediately after.
- **KB discipline is a standing sponsor instruction** (`program-operating-model.md` §4): no session is
  complete until its *decisions* are journaled (the decision journal) and durable preferences captured (sponsor preferences). This ASDLC
  KB is the *method* layer above that journal; keep it in step.

---

## 6. Versioning and changelog

- **Semantic versioning `MAJOR.MINOR`** for the KB as a whole:
  - **MINOR** — additive clarification, new examples, a new subsection, reconciliation edits.
  - **MAJOR** — a change that reverses or materially reshapes the method (abolishing a gate, changing the
    auto-merge policy, replacing the pipeline shape).
- **The top-level changelog lives in `README.md` §5.** Every version bump adds a row: version · date ·
  author (role) · summary.
- **Each section carries a trailer** with its sources and its own "Last updated <date> (vX.Y)" line.
  When you edit a section, bump its trailer date and, if the whole-KB semantics changed, the README
  changelog too.
- **Dates come from context / `HANDOFF.md`, never from a wall clock guess.** (This KB was authored
  2026-08-14, the current build date; `HANDOFF.md` was last updated 2026-08-13.)

---

## 7. The drift-check checklist (run at each cadence point)

- [ ] §04 always-gated list == `guard_infra.py` BLOCK patterns + `CLAUDE.md` §5 + `role-charters.md` §0.1.4.
- [ ] §05 guarded-write lockstep == `guard_fields.py` GUARDED == `GuardedWriteRulesTest.GUARDED_SETTERS`
      == the CI grep pattern. (If these three ever diverge, that is itself a defect — fix the code and
      the KB.)
- [ ] §05/§11 CI job list == `.github/workflows/ci.yml` jobs and steps.
- [ ] §02 personas == the current `.claude/agents/*` frontmatter (tools, model) and charters.
- [ ] §01 gate model == `program-operating-model.md` §3 + `role-charters.md` §12.1.
- [ ] §12 branching/migration rules == `HANDOFF.md` §4 operating knowledge + `devops-cicd.md` §2.
- [ ] §13 dual-numbering pairings == current `HANDOFF.md` §0/§2 mappings.
- [ ] Worked examples still accurate (the write-skew defect/the ORM-mapping defect keys, the fixing PR, a gap-closure Epic).
- [ ] README build-state banner refreshed to the current `HANDOFF.md` high-water mark.

---

## 8. How to make an update (procedure)

1. Confirm the change is a **method** change (§3 litmus test); if it moves a gate/autonomy line, ensure
   the sponsor has ratified it (§4) and it is journaled (the decision journal).
2. Edit the affected section(s); bump each section's trailer date/version.
3. If the whole-KB semantics changed, bump the README version and add a changelog row.
4. Run the drift-check checklist (§7) for adjacent sections that might be affected.
5. Commit `docs(asdlc): <what changed> [<jira-key>]`, open a PR referencing the Jira key, merge under the
   docs-are-low-risk policy (or gate if it records a gate/autonomy change).
6. Note the KB update in `HANDOFF.md` if it changes how the next session should work.

---

*Trailer.* Sources: `docs/program-operating-model.md` §4, `docs/role-charters.md` §12.5,
`docs/kb-index.md`, `CLAUDE.md` §5. Self-referential: this section governs the KB it belongs to. Last
updated 2026-08-14 (v1.0).
