# gekko-guard

`toolbox/gekko-guard.ts` is a Pi extension (loaded with `pi -e`) that enforces the
model-facing rules as code, on every tool call, whether or not the model obeys the
contract. It is loaded only under Pi; Claude Code and Codex do not run it.

## What it does

**Before a call (broker).** An ordered deny → allow → limits pipeline:

| Stage | Blocks |
|---|---|
| DoS | Flood-style commands, also when destructive actions are allowed |
| Destructive | A tested list of destructive commands, unless `GEKKO_ALLOW_DESTRUCTIVE` is set |
| Scope | An IPv4 or range (CIDR, `a-b`, `*`) that does not fit in one `scope.txt` entry |
| Brute-force | Any form without a named authorization, in every context |
| Admission | Per-mode confirmation of account, password and binary-upload changes (see [Pi HITL](Pi-HITL)) |
| Limits | Loop-guard on repeated calls and per-session call and token caps (`GEKKO_MAX_REPEAT`, `GEKKO_MAX_CALLS`, `GEKKO_MAX_TOKENS`) |

**After a result (output firewall).** Target output is sanitized and fenced as untrusted
data before the model reads it. Every file read is fenced too.

**Guard health.** If the guard fails internally, the call is blocked and the mode goes
back to DEFAULT. A session without a healthy guard is not shown as protected.

## Scope

- `scope.txt` holds one **IPv4 or CIDR** per line. Hostnames, `host:port`, IPv6 and
  malformed lines are ignored: they authorize nothing.
- The file is re-read when it changes. A **removed** host applies by itself. An
  **added** host needs the operator to confirm in the TUI and is refused in headless
  runs. This holds within one process; a restart loads the file as it is.

## What it is not

Read this before trusting it.

- **Not a containment boundary.** It runs inside Pi's process. It is a net for a
  cooperative model and for prompt injection, not a barrier against a model that
  obfuscates.
- **Pattern-based and best-effort.** It blocks the *tested forms*. Classifiers fail in
  both directions: variants that pass, and benign text that gets blocked.
- **File laundering.** `write` and `edit` skip the DoS, destructive and scope stages. A
  script naming an out-of-scope IP can be written and then run with `bash x.sh`.
- **The model has `bash` on the host.** It can use `docker`, write the workspace's
  `exec` file and type into Pi's TUI with `tmux send-keys`. The confirmations stop a
  model that makes a mistake, not one that attacks its own harness.

The hard guarantee is the **container plus an egress allowlist that you set up**. In
Gekko-Lite the toolbox container has open egress by default.

Each requirement in `specs/SECURITY-GUARDRAILS-SPEC.md` says exactly what its test
cases exercise, and its "Limit" line names the variants it is known not to cover. A
requirement without that line is not thereby complete.

## Test it

```bash
GEKKO_GUARD_SELFTEST=1 node --experimental-strip-types toolbox/gekko-guard.ts
```

Pure logic: no model, no network. The gate also fails when a requirement has no test
case or a test case names no requirement. See
[Spec-anchored development](Spec-Anchored-Development).

Sources: `toolbox/gekko-guard.ts`, `specs/SECURITY-GUARDRAILS-SPEC.md`, `docs/pi-hitl.md` §8.
