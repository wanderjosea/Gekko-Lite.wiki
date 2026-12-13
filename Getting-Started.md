# Getting started

## Requirements

| For | You need |
|---|---|
| Any harness | Git, Python 3, an authorized target with explicit scope |
| Pi | Node.js ≥ 22.19 (the official build, see [FAQ](FAQ-and-Troubleshooting)), npm, tmux ≥ 3.2, the Pi agent, an OpenAI-compatible endpoint and a model it serves |
| Toolbox mode | Docker and `setfacl` |

## Install

```bash
git clone https://github.com/wanderjosea/Gekko-Lite.git && cd Gekko-Lite
git config core.hooksPath .githooks     # commit guards: no engagement data, secret scan
```

Then read `CLAUDE.md` and `.claude/rules/`. They are short and they are the contract.

## Claude Code

Open the repository root. `CLAUDE.md`, `.claude/rules/`, `.claude/agents/` and
`.claude/skills/` load by themselves. There is no code broker here: the rules are asked
of the model, backed by Claude Code's permission prompts and `.claude/hooks`.

## Pi

Pi is the path where the rules are enforced in code.

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent

export GEKKO_LLM_URL="http://<host>:<port>/v1"
read -rsp 'API key: ' GEKKO_LLM_KEY && export GEKKO_LLM_KEY && echo
export GEKKO_MODEL="<model-id>"          # optional: whatever your endpoint serves

./setup.sh            # once: pins Pi, installs extensions, writes the provider config
./tools/pi-hitl.sh    # choose or create a workspace, then Pi starts
```

- The key stays in the environment and in `.gekko-state/env` (mode 0600, gitignored).
  It is never written to the repository.
- Check the endpoint before launching:
  `curl -fsS -H "Authorization: Bearer $GEKKO_LLM_KEY" "$GEKKO_LLM_URL/models"`
- `GEKKO_SETUP_CHECK_ONLY=1 ./setup.sh` only verifies the requirements.

The launcher is explained in [Pi HITL](Pi-HITL).

## Codex and other harnesses

Codex reads `AGENTS.md` and the profiles in `.codex/agents/`. There is no hook guard,
so do not run it in full-auto: a human must approve writes and live-target actions.
`PORTING.md` maps what ports directly, what needs adapting, and has a bootstrap prompt
for any other agent.

## Your first engagement

1. Launch `./tools/pi-hitl.sh` and create a workspace from the menu, or use the
   `engagement-init` skill. Both create `engagements/<codename>/`.
2. Put the authorized targets in `engagements/<codename>/scope.txt`, one **IPv4 or
   CIDR** per line. A hostname or `host:port` line authorizes nothing.
3. For a paying client, fill `AUTHORIZATION.md` before any active testing. See
   [Rules of engagement](Rules-of-Engagement).
4. Drive the work with the `pentest-cycle` skill (hosts and networks) or
   `ai-redteam-cycle` (LLM targets).
5. Open the [report module](Report-Module) at `http://127.0.0.1:4355/` to follow the
   findings.

## Check that everything works

| Gate | Command |
|---|---|
| Guard, panel, workspace, requirement trace | `GEKKO_GUARD_SELFTEST=1 node --experimental-strip-types toolbox/gekko-guard.ts` |
| Ledger, report module, sanitizer | `bash tools/report-test.sh` |
| Commit and push hooks | `bash .githooks/test.sh` |

None of them needs a model, a network or a target.

Sources: `README.md`, `docs/pi-hitl.md` §1–§3, `docs/integration/pi.md`, `PORTING.md`.
