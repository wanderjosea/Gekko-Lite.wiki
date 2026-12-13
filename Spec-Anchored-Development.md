# Spec-anchored development

Gekko develops at two speeds, split by the **trust boundary**: everything that decides
what the model may do, or what the operator sees about the security state. It is a
boundary of trust, not of file type; the file list is in section 1 of
`specs/SECURITY-GUARDRAILS-SPEC.md`.

| | Inside the boundary | Outside (KB, prompts, docs, layout) |
|---|---|---|
| Method | Spec first | Explore directly with the agent |
| Source of truth | The living spec | The artifact itself |
| Evidence | Requirement ↔ executed test case | A test wherever new logic appears |
| Approval | A human gate per stage | The one at commit |

## The living spec

`specs/SECURITY-GUARDRAILS-SPEC.md` states what the boundary guarantees **today**.

- Each requirement has a stable id `REQ-<AREA>-<NNN>`, a `MUST` sentence, a `WHEN/THEN`
  scenario and at least one case executed in the selftest.
- The gate fails if a requirement has no case, if a case names an unknown requirement,
  or if a case runs with no requirement.
- Read a requirement as exactly what its `WHEN/THEN` exercises, not as a guarantee about
  the whole class of actions.
- A requirement's "Limit" line names what it is known not to cover. Read it before
  trusting a guarantee; its absence does not mean full coverage.
- The trace gate proves that every requirement has an executed case. It does not prove
  that the case is sufficient.

Areas: output firewall (FW), broker (BRK), scope (SCP), guard health (HLT), limits
(LIM), mode (MODE), admission (ADM), activity (ACT), KB evidence (KB), tmux shells
(TMUX), panel (PNL, TUI), workspace (WS), Pi configuration (CFG), findings ledger
(LED), report module (RPT) and execution mode (TBX).

## Building a feature inside the boundary

```
spec.md  →  [approve]  →  plan.md  →  [approve]  →  tasks.md  →  implement
what/why                  design                    checklist     code, gated
+ acceptance criteria     + files + risks           1 task → ≥1   by the tests
                                                    criterion
```

Start with the `/spec-new` skill, or copy `specs/_template/` to `specs/NNN-slug/`.

**The hard rule:** no boundary code without an acceptance criterion tied to a test, and
code and spec never drift silently. `.githooks/pre-commit` rejects a commit that touches
the boundary without touching the living spec (`GEKKO_SPEC_UNCHANGED=1` for a change
with no behavior change).

## Reverse reconciliation

A gap found while exploring may be fixed code-first **only if it tightens** the
boundary, in this order and in one commit: failing test → fix → requirement.

Anything that **loosens** the boundary (allows what was blocked) always takes the
spec-first path, with operator approval.

## The gates

| Gate | Command |
|---|---|
| Guard, panel, workspace, requirement trace | `GEKKO_GUARD_SELFTEST=1 node --experimental-strip-types toolbox/gekko-guard.ts` |
| Ledger, report module, sanitizer | `bash tools/report-test.sh` |
| Launcher and workspaces | `bash tools/ws-test.sh` |
| Panel in a real nested tmux | `bash tools/tui-test.sh` |
| Commit and push hooks | `bash .githooks/test.sh` |

## In Lite

Only the living spec and `specs/_template/` ship. The per-feature specs (spec, plan,
tasks, evidence) stay in the private workspace; the features themselves are described
in `docs/pi-hitl.md`.

Sources: `specs/README.md`, `specs/SECURITY-GUARDRAILS-SPEC.md`, `CLAUDE.md`.
