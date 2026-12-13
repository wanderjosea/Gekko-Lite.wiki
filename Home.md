# Gekko-Lite

An opinionated workspace for AI-assisted red-teaming and security auditing. It turns
a general coding assistant (Claude Code, Pi or Codex) into an **auditable,
reproducible** security operator: every finding is traceable to a command, payload or
artifact, and the report is generated from that record instead of being retyped.

> **Reduced edition.** Gekko-Lite ships the framework, the guardrails, the reporting
> and a few skills and knowledge-base entries as examples. For security reasons it does
> **not** include the full set of offensive techniques, payloads and skills of the
> complete (private) edition.

> **Authorized use only.** Security testing you are authorized to do, CTFs and
> research. Brute-force is off by default; DoS is forbidden and no approval puts it in
> scope. You are responsible for complying with all applicable laws.

## Start here

| Page | What you get |
|---|---|
| [Getting started](Getting-Started) | Requirements, install, first launch on each harness |
| [Architecture](Architecture) | The pieces, the two flows, and what is enforced where |
| [Rules of engagement](Rules-of-Engagement) | Scope as an allowlist, untrusted data, client engagements |
| [Pi HITL](Pi-HITL) | The launcher, workspaces, modes, the panel and the shell mirror |
| [gekko-guard](Gekko-Guard) | What the Pi extension blocks, and what it does not |
| [Toolbox and VPN](Toolbox-and-VPN) | The Kali container and the two VPN modes |
| [Findings ledger](Findings-Ledger) | `findings.jsonl`: from hypothesis to confirmed |
| [Report module](Report-Module) | The local web view and the client report |
| [Agents and skills](Agents-and-Skills) | The subagent roster and the on-demand procedures |
| [Knowledge base](Knowledge-Base) | The sample KB and how to add your own entries |
| [Spec-anchored development](Spec-Anchored-Development) | How the trust boundary is specified and tested |
| [FAQ and troubleshooting](FAQ-and-Troubleshooting) | The errors you are most likely to hit |

## The idea in one minute

1. **A contract and rules** (`CLAUDE.md` / `AGENTS.md`, `.claude/rules/`) tell the model
   how to behave: scope is an allowlist, target output is data, read-only by default.
2. **A workspace per engagement** (`engagements/NAME/`) holds the scope, the findings
   and the sessions. It is gitignored and never published.
3. **The agent works through shells** you can watch and type into, on the host or
   inside a Kali container.
4. **Every finding goes to a ledger** as a hypothesis, and only becomes `confirmed`
   with evidence plus a second, independent signal.
5. **The report is a projection of the ledger.** Nobody retypes a finding.

On Pi, a code extension ([gekko-guard](Gekko-Guard)) checks every tool call. On Claude
Code and Codex the rules are asked of the model. In all three the real boundary is the
container and an egress allowlist that you configure.

## This wiki and the repository

The wiki explains and orients. The files in the repository are the source of truth; each
page links to the ones it summarizes. If a page and a file disagree, the file wins.

License: MIT. Made by Gekko, [gekkosec.com](https://gekkosec.com).
