# Pi HITL

`tools/pi-hitl.sh` is the single launcher. It starts Pi with `gekko-guard`, the shell
extension, the panel and the [report module](Report-Module).

**HITL means the operator is present and can intervene.** Pi does not ask for approval
before each tool call, and in OS mode commands run on your host with your privileges.
This profile is not a security boundary.

## Launch

```bash
./tools/pi-hitl.sh
./tools/pi-hitl.sh "Engagement: <codename>. Read its scope.txt and start recon."
```

Outside tmux the launcher relaunches itself inside a new tmux session.

## Workspaces

Pi does not start without a workspace: `engagements/<name>/` with a `scope.txt`.

- **With a terminal:** a menu lets you pick, create, or edit the scope of a workspace.
  Enter picks the last one used. Creating never overwrites existing files.
- **Without a terminal:** export `GEKKO_WORKSPACE=<name>`, or `GEKKO_WORKSPACE=none`
  for generic work with no engagement.
- From the workspace the launcher derives the scope (`scope.txt`), the ledger
  (`findings.jsonl`) and the Pi sessions (`.pi-sessions/`).
- A workspace whose directory is a symbolic link does not start.

## Where shells are born: OS or toolbox

Chosen when the workspace is created and stored in `engagements/<name>/exec`.

| Mode | Shells run | Notes |
|---|---|---|
| `os` (default) | On the host, as your user | Supervised, low-risk work |
| `toolbox` | Inside the container `gekko-tb-<name>` | Only the workspace (writable) and `.claude/tools/` (read-only) are mounted |

Pi itself, its `bash` and its read tools stay on the host in both modes, to reach the
repository and the KB. In toolbox mode the guard makes the model use a shell for
commands against scope hosts.

With Pi open, change the mode from `/gekko-policy` (Alt+P), "ejecución" block. Only `s`
confirms. `/gekko-toolbox off` stops the container. To delete it:
`docker rm -f gekko-tb-<name>`. Details in [Toolbox and VPN](Toolbox-and-VPN).

## Modes: DEFAULT and AGGRESSIVE

- **DEFAULT** is the state of every new session, resume and reload. It **confirms**
  before account creation or removal, password changes and binary uploads to the target.
- **AGGRESSIVE** skips that confirmation only when a current authorization exists for
  that target and action. Without one it confirms.
- No mode enables deletion, DoS, out-of-scope actions or unapproved brute-force.
- Only an operator action changes the mode. The model, tool output and files cannot.

| Command | Does |
|---|---|
| `/gekko-mode` | Switch DEFAULT / AGGRESSIVE |
| `/gekko-policy` (Alt+P) | Pre-authorizations, execution place, shell-mirror switch |
| `/gekko-auth <account\|password\|binary-upload\|bruteforce> <IPv4\|*> <minutes>` | Grant a one-off authorization |
| `/gekko-auth` · `/gekko-auth clear` | List · delete the current ones |
| `/gekko-panel` (Alt+G) | The panel |
| `/gekko-sidebar` | Hide or show the rail |
| `/gekko-toolbox off` | Stop this workspace's container |
| `/model` | Change the orchestrator model |

Authorizations are per session and are cleared when a session starts or changes.

## The panel

**Rail.** A tmux split on the right with cards in fixed order: GUARD, SCOPE, TÉCNICAS,
SHELLS, HALLAZGOS (only with a ledger), KB, SESIÓN, CAMBIOS. Click a header or use
`j`/`k` + Enter to fold. It hides under 140 columns; `GEKKO_SIDEBAR=0` turns it off.

**Status bar.** One row replacing Pi's footer: branch, mode, model, context usage and
turn. Without the rail it also carries guard, scope and shells, so the guard's state is
always visible.

**Trust limit.** The rail mirrors a state file that any of your processes can write,
the model included. It is a read-only view; the authority surface is the bar inside Pi.
A state older than 10 s shows `guard ?`.

## Shell mirror

Each shell the agent opens with `session_new` appears as a tmux window next to Pi,
without taking focus, and you can type into it.

- Switch windows with `Shift+→` / `Shift+←` (fallback `F3` / `F2`).
- In toolbox mode the window puts you inside the container.
- **Do not type secrets there:** the model reads the shell and it lands in the transcript.
- Mirror windows close when Pi exits; the shells stay alive in tmux.

## Settings you will touch

| Variable | Meaning |
|---|---|
| `GEKKO_LLM_URL`, `GEKKO_LLM_KEY` | The endpoint and its key (required) |
| `GEKKO_MODEL` | Model id served by the endpoint |
| `GEKKO_WORKSPACE` | Workspace name, or `none` |
| `GEKKO_OVPN` | Path to an `.ovpn` to mount in the toolbox container at creation |
| `GEKKO_REPORT=0`, `GEKKO_REPORT_PORT` | Report module off, or on another port |
| `GEKKO_SIDEBAR=0` | No rail |
| `GEKKO_PANEL=1` | Force mode admission in headless runs |
| `GEKKO_POLICY_MINS` | How long a ticked pre-authorization lasts (default 60) |

Non-secret settings can live in `.gekko-state/pi-hitl.env`; start from
`tools/pi-hitl.env.example`.

Source: `docs/pi-hitl.md`, which has the full detail of every item above.
