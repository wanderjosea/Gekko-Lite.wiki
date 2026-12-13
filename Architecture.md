# Architecture

## Running a tool call

Pi checks every call in code. Claude Code and Codex rely on the rules. The container is
the hard boundary for all three.

```mermaid
flowchart TB
    Op(["Operator"]) --> H["Agent harness<br/>Claude Code · Codex · Pi"]
    H -->|"Pi"| G["gekko-guard<br/>checks every tool call<br/>fences every result"]
    H -->|"Claude Code / Codex<br/>(rules only)"| TB
    G --> TB["Toolbox container<br/>egress allowlist · hard boundary"]
    TB --> T(["Authorized target"])
    H -.->|"model"| LLM["OpenAI-compatible endpoint"]
```

## From findings to the client report

```mermaid
flowchart LR
    A["Agent + shells"] -->|"findings"| W["Workspace<br/>findings.jsonl"]
    W --> R["Report module<br/>127.0.0.1 only"]
    R --> D["Technical / Executive<br/>Markdown · HTML · PDF"]
    R -.->|"optional chat"| LLM["OpenAI-compatible endpoint"]
```

## The pieces

| Piece | Where | Role |
|---|---|---|
| Contract | `CLAUDE.md`, `AGENTS.md` | Operating principles and session behavior. The two files carry the same contract for different harnesses |
| Rules | `.claude/rules/` | `scope.md` (rules of engagement), `engagement-authorization.md` (client layer), `style.md` (how to reason) |
| Subagents and skills | `.claude/agents/`, `.claude/skills/` | [Roles and procedures](Agents-and-Skills) |
| Findings ledger | `.claude/tools/findings.py` | [Append-only record](Findings-Ledger) of every finding and its evidence |
| Report module | `.claude/tools/findings_web.py` | [Local web view](Report-Module) and report generator |
| Sanitizer | `.claude/tools/sanitize_target_content.py` | Strips known injection patterns from target content before a model reads it |
| gekko-guard | `toolbox/gekko-guard.ts` | [Pi extension](Gekko-Guard): broker before each call, firewall after each result |
| Panel and shells | `toolbox/gekko-panel.ts`, `gekko-sidebar.mjs`, `shell-session.ts` | The TUI rail, the status bar and the persistent tmux shells |
| Toolbox | `toolbox/Dockerfile`, `Makefile` | [Kali container](Toolbox-and-VPN), target-agnostic |
| Launcher | `tools/pi-hitl.sh` | The single [Pi HITL](Pi-HITL) entry point |
| Workspace | `engagements/NAME/` | Scope, ledger, sessions and evidence of one engagement. Gitignored |
| Living spec | `specs/SECURITY-GUARDRAILS-SPEC.md` | What is [proven](Spec-Anchored-Development) about the trust boundary today |
| Git hooks | `.githooks/` | No `engagements/` in git, secret scan, no AI attribution, spec must move with the boundary |
| Knowledge base | `kb/` | [Sample entries](Knowledge-Base) in the format agents consume |

## What is enforced where

The same workspace runs under different harnesses. What *forces* the rules differs.

| | Pi | Claude Code | Codex |
|---|---|---|---|
| Contract and rules | `AGENTS.md` | `CLAUDE.md` + `.claude/rules/` | `AGENTS.md` + `.codex/agents/` |
| Scope, DoS, destructive actions | Blocked **in code** before execution (best-effort, pattern-based) | Asked of the model; `.claude/settings.json` permissions | Asked of the model. No hook guard |
| File protection, formatting | none | `.claude/hooks` | none |
| Target output | Sanitized and fenced by the output firewall | Model is told to treat it as data; the sanitizer is available | Same as Claude Code |
| Loop and call caps | Per-session limits | Not enforced | Not enforced |
| Operator panel | TUI rail and status bar | None | None |
| Hard boundary | Container + your egress allowlist | Container + your egress allowlist | Container + your egress allowlist |

## Session profiles

| Profile | Who runs commands | Containment |
|---|---|---|
| HITL on host | The agent, with the operator present | Human judgment. The guard is a filter, not a barrier |
| Shells in the toolbox | The agent, inside the workspace's container | The container. In Lite its egress is open until you add an allowlist |

## The two things to remember

- **The guard is not containment.** It runs inside Pi's process and matches patterns.
  It blocks the tested forms and has known bypasses.
- **The boundary is the container plus an egress allowlist you set up.** In Gekko-Lite
  the toolbox container runs on Docker's default bridge with open egress; nothing in the
  repository configures the allowlist for you.

Sources: `README.md`, `CLAUDE.md`, `specs/SECURITY-GUARDRAILS-SPEC.md` ("What this boundary is NOT").
