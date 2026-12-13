# FAQ and troubleshooting

## Setup

**`ERR_NO_TYPESCRIPT` when launching, even though my Node version is recent.**
The Node packaged by Debian and Kali is built without TypeScript support, and the rail
imports `gekko-panel.ts` directly. Install the official Node (`nvm install 22`, or
nodejs.org) and put it first in `PATH`. `setup.sh` detects this and offers to install it
with nvm. Afterwards open a new terminal and run `tmux kill-server`, or the old Node is
still the one in use.

**Pi fails with "url invalid".**
Pi does not interpolate environment variables in `baseUrl`, only in `apiKey` and
headers. `baseUrl` in the provider config must be a literal URL. Run `./setup.sh` again
with `GEKKO_LLM_URL` exported.

**The launcher says the key is missing.**
`GEKKO_LLM_KEY` must be non-empty. `setup.sh` stores it in `.gekko-state/env`; if your
shell already exports it, that value wins.

**Which versions do I need?**
tmux ≥ 3.2 and Node ≥ 22.19. `GEKKO_SETUP_CHECK_ONLY=1 ./setup.sh` verifies without
changing anything.

## Scope and the guard

**I put a hostname in `scope.txt` and everything is blocked.**
The guard reads only IPv4 addresses and CIDR ranges. A hostname or `host:port` line
authorizes nothing. The launcher's menu can resolve a hostname once and write the
address if you confirm.

**I added a host to `scope.txt` and the guard still refuses it.**
An added host needs your confirmation in the TUI, and is refused in a headless run.
Removals apply by themselves.

**The guard blocked a harmless command.**
It matches patterns, so it also has false positives. Rephrase the command; do not
disable the guard. If it is a real defect, it belongs in the living spec with a test.

**Does the guard contain the model?**
No. See [gekko-guard](Gekko-Guard). The boundary is the container plus an egress
allowlist that you configure, and in Lite the container's egress is open by default.

## Panel and shells

**The rail does not appear.**
It hides under 140 columns and returns when the window grows. It also needs tmux, and
`GEKKO_SIDEBAR=0` turns it off. `/gekko-sidebar` toggles it.

**`Shift+arrow` does not switch windows.**
Your terminal must send it distinguishably (tested in kitty). Use `F3` / `F2`.

**`Ctrl+D` does not close the mirrored shell.**
On purpose (`IGNOREEOF=10`). Leave the mirror by switching windows.

**The rail shows `guard ?`.**
The published state is older than 10 s: the guard process is probably dead. Check Pi.

## Report module

**The page does not load on `localhost:4355`.**
Use `http://127.0.0.1:4355/`. `localhost` is rejected.

**The banner says the port is taken.**
One port serves one repository root. Another worktree's module, or another program, has
it. Stop the other (`pkill -f 'findings_web.py serve'`) or set `GEKKO_REPORT_PORT`.

**I updated the repository and the module shows the old behavior.**
Gear icon → "Check for updates". It picks up the code already on disk and downloads
nothing.

**How do I get a PDF?**
"Export PDF" opens the print view; save with Ctrl+P → Save as PDF, with "Headers and
footers" unchecked.

## Toolbox

**The container is still running after I closed Pi.**
By design. `/gekko-toolbox off` from Pi, or `docker rm -f gekko-tb-<name>`.

**The VPN keeps dropping.**
The same `.ovpn` is probably connected twice (host and container). One tunnel per
session. See [Toolbox and VPN](Toolbox-and-VPN).

**`ping` is not found in the toolbox.**
It is not in the image. Use `nmap -Pn <ip>`.

## Project

**What is missing compared with the full edition?**
The complete knowledge base (offensive techniques and payloads), the autonomous
benchmark runner and the per-feature specs. Lite ships the framework, the guardrails
and the reporting.

**Can I use it against any target?**
Only against systems you are explicitly authorized to test. See
[Rules of engagement](Rules-of-Engagement).

Sources: `docs/pi-hitl.md`, `docs/integration/pi.md`, `README.md`.
