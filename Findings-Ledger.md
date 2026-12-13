# Findings ledger

`.claude/tools/findings.py` keeps one append-only `findings.jsonl` per workspace. It is
the auditable spine of an engagement: every finding ties to the command and the artifact
that prove it. The report is a **projection** of this file, never typed by hand.

## Lifecycle

```mermaid
flowchart LR
    H["hypothesis"] --> V{"verifier tries<br/>to refute it"}
    V -->|"second signal agrees"| C["confirmed"]
    V -->|"evidence against"| R["refuted"]
    V -->|"operator must observe"| N["needs_validation"]
    C -->|"fixed and retested"| M["remediated"]
    M -->|"retest fails"| C
```

| Status | Reached with | Requires |
|---|---|---|
| `hypothesis` | `add` | Title, severity, target. `add` only creates hypotheses |
| `confirmed` | `set` | `--quote` found verbatim in the `--artifact` file, and `--corroboration` (the independent second signal) |
| `needs_validation` | `set` | `--blocker`: the exact fact the operator must observe |
| `refuted` | `set` | `--refutation`: what was tested and what came out |
| `remediated` | `set`, only from `confirmed` | `--retest`: what was retested after the fix |

**Nothing is `confirmed` on a single signal.** A scanner saying "vulnerable" is a lead.

## Usage

```bash
L=engagements/<codename>/findings.jsonl

python3 .claude/tools/findings.py add --ledger $L \
  --title "SQL injection in /search" --severity high --target 192.0.2.10 \
  --command 'curl -s "http://$TARGET/search?q=%27"' \
  --artifact engagements/<codename>/evidence/search-sqli.txt

python3 .claude/tools/findings.py set --ledger $L --id <id> --status confirmed \
  --quote "You have an error in your SQL syntax" \
  --corroboration "time-based payload delayed the response by 5 s, twice"

python3 .claude/tools/findings.py list   --ledger $L
python3 .claude/tools/findings.py render --ledger $L --lang en
python3 .claude/tools/findings.py selftest
```

## Rules for the fields

- `--artifact` is a **path** to the evidence, never a secret. The file holds the full
  raw request and response.
- `--command` is the literal reproducible command: the full HTTP request or the exact
  script invocation, never a summary. Use placeholders and environment variables, not
  live secrets. A custom script lives under the workspace's `scripts/`.
- `--output` is a short proof excerpt, redacted of secrets and PII.
- The ledger is an evidence index, not a secret store.

Optional fields, validated by format: `--summary`, `--impact`, `--remediation`,
`--cwe`, `--cve`, `--cvss` or `--cvss-vector` (the score is computed from the vector)
with `--cvss-justification`. Never guess a CVSS, CWE or CVE.

Two fields link findings together:

- `--derived-from <id>`: this finding was only possible because of that one. Draws the
  chains in the report module's «Grafo».
- `--technique <name>`: the `kb/techniques/` entry used. Fills the «Matriz».

Operator comments (`findings.py comment add|edit|delete|list`) are internal notes and
never enter the report.

## Who writes what

| Who | Does |
|---|---|
| `finding-analyzer`, `exploit-developer` | `add` a hypothesis |
| `finding-verifier` | Tries to refute it |
| Main session or operator | `set` the status |
| `report-writer` | `render` the confirmed ones, with the remediated ones apart |

The ledger lives under `engagements/`, which is gitignored and never published.

Sources: `.claude/tools/findings.py`, `CLAUDE.md` ("Findings ledger").
