# Agents and skills

## Subagents

Ten roles in `.claude/agents/`. Each file's body is a self-contained system prompt, so
on a harness without native subagents you can run a role by pasting it as the system
prompt. Pi profiles are in `.pi/agents/` and Codex profiles in `.codex/agents/`.

| Agent | Use it for | Mutates files? |
|---|---|---|
| `recon-mapper` | Build a structured attack-surface map from recon output, before exploitation | no |
| `finding-analyzer` | Digest verbose tool output into structured findings and coverage | no |
| `finding-verifier` | Adversarially try to refute a finding before it ships | no |
| `coverage-critic` | Gap analysis: what was tested, missed or skipped | no |
| `exploit-developer` | Write or adapt PoC code as an auditable artifact. It builds, it never runs against a target | yes (`engagements/`) |
| `report-writer` | Build the deliverables: report, scripts, ZIP | yes (`reports/`) |
| `code-auditor` | Critical read-only security review of code | no |
| `code-reviewer` | Review recent changes before a commit | yes |
| `knowledge-curator` | Turn raw documents into KB entries | yes (only `kb/`) |
| `content-strategist` | Judge whether work is worth publishing and draft it | yes (only `content/`) |

In Claude Code, invoke one with `@agent-<name>` or let auto-delegation pick.

**Delegation rule.** At most one subagent at a time alongside the operator. Wait for it
to finish before starting another; a subagent does not delegate. On Pi this is
configured, not just asked: one slot, foreground only, nesting disabled.

## A typical chain

```mermaid
flowchart LR
    R["recon-mapper<br/>surface map"] --> A["finding-analyzer<br/>adds hypotheses"]
    A --> V["finding-verifier<br/>tries to refute"]
    V --> C["coverage-critic<br/>what is missing"]
    C --> W["report-writer<br/>renders confirmed"]
```

`exploit-developer` joins when a hypothesis needs a PoC. The status of a finding is set
by the main session, not by the agent that proposed it. See
[Findings ledger](Findings-Ledger).

## Skills

On-demand procedures in `.claude/skills/`, loaded only when the task calls for them.

| Skill | When |
|---|---|
| `engagement-init` | Scaffold `engagements/<codename>/` for a new authorized target. Touches no target |
| `pentest-cycle` | The phased loop for a host or network: scope check → recon → foothold → privesc → lateral → loot → report, with a gate between phases |
| `ai-redteam-cycle` | The same loop for an LLM app, chatbot, RAG system or agent attacked from the outside |
| `agent-harness-audit` | White-box review of an agent stack you can read: harness, MCP server, skill package |
| `toolbox-up` | Bring up the toolbox and pick the VPN mode |
| `spec-new` | Drive the spec → plan → tasks → implement flow for a feature |
| `tui-design` | Critique and design a terminal UI surface before touching its code |

## Outside Claude Code

Skills and `@agent-…` are Claude Code mechanisms. Elsewhere, read a skill's `SKILL.md`
as a procedure and an agent's `.md` as a role prompt. `PORTING.md` explains the mapping.

Sources: `CLAUDE.md` ("Agent roster"), `.claude/agents/`, `.claude/skills/`, `PORTING.md`.
