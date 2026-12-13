# Toolbox and VPN

## The image

One Docker image: `kali-linux-headless` plus explicit tools (metasploit, netexec,
impacket, bloodhound.py, evil-winrm, responder, seclists, chisel, ligolo-ng, ffuf,
feroxbuster, gobuster, wpscan, sqlmap, hydra, nmap, john, hashcat, kerbrute and more).

It is **target-agnostic**: the target and any `.ovpn` are passed at run time, never
baked into the image or committed.

```bash
cd toolbox
make build                              # gekko-toolbox:latest and :YYYYMMDD
make shell                              # interactive shell, repo mounted at /work
make run CMD='nmap -sV 192.0.2.10'      # a single tool
make versions                           # version manifest, for audit
make save                               # export to carry to another machine
```

`kali-rolling` moves, so the image stores `/opt/tool-versions.txt` with the build date
and the exact version of each package.

## Two contexts

| Context | Where | For |
|---|---|---|
| Local analysis | A sandbox with no target access | Parsing, cracking, reversing, triage of artifacts already pulled back |
| Live target | The operator's machine | Everything that touches the target network |

## Per-workspace container (Pi toolbox mode)

A workspace in toolbox mode gets its own container, `gekko-tb-<name>`, created or
reused by `tools/pi-hitl.sh`. The agent's shells are tmux windows inside it.

- Mounts: the workspace (writable) and `.claude/tools/` (read-only). Nothing else.
- Attach by hand: `docker exec -it gekko-tb-<name> tmux attach`
- It stays up when Pi exits. Stop it with `/gekko-toolbox off`; delete it with
  `docker rm -f gekko-tb-<name>`.
- **Egress is open by default.** The container is not an egress allowlist; setting one
  up is the operator's job. Do not claim scope containment without it.

## VPN modes

Pick one per session, by where OpenVPN runs.

### Full VPN (operator-driven)

OpenVPN runs on the operator's PC and the whole host is on the VPN. The toolbox shares
the host network:

```bash
docker run --rm -it --net=host -v "$PWD":/work -w /work gekko-toolbox:latest bash
```

![Full VPN mode](https://github.com/wanderjosea/Gekko-Lite/blob/main/toolbox/vpn-full.png?raw=true)

The target is reachable from the host, so access is gated by the rules, not by routing.

### Restricted VPN (agent-driven)

OpenVPN runs **inside** the container, in its own network namespace. Only the container
reaches the target; the operator's host has no route to it.

![Restricted VPN mode](https://github.com/wanderjosea/Gekko-Lite/blob/main/toolbox/vpn-restricted.png?raw=true)

- Needs Docker, `/dev/net/tun` and `NET_ADMIN`.
- With Pi, launch with `GEKKO_OVPN=/path/to/file.ovpn`; it is mounted only when the
  container is created.
- `ping` is not in the image. Prove reachability with `nmap -Pn <ip>`.
- Not a confidentiality boundary against the host owner, who is root and can read the
  decrypted traffic.

### Do not mix them

A dedicated `.ovpn` has a fixed IP. Two simultaneous connections with the same file
fight and kick each other. One tunnel per session.

Sources: `toolbox/README.md`, `toolbox/vpn-modes.md`, `docs/pi-hitl.md` §5, `CLAUDE.md`.
