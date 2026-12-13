# Report module

`.claude/tools/findings_web.py` is a local web view of the [ledger](Findings-Ledger) of
every workspace, and the place where the client report is built.

- **Address:** `http://127.0.0.1:4355/` (`GEKKO_REPORT_PORT` changes the port).
- **Start:** `tools/pi-hitl.sh` starts it or attaches to the one already running.
  Without Pi: `python3 .claude/tools/findings_web.py serve`.
- **Stop:** it stays up after Pi closes. `pkill -f 'findings_web.py serve'`.
- **Off:** `GEKKO_REPORT=0`.

## Pages

| Page | Shows |
|---|---|
| Index | Every workspace under the repository; reloads by itself |
| Findings list | Counters, search, severity filter |
| Finding detail | Status change, edit, evidence, comments, assistant |
| Report (`/w/<name>/reporte`) | The report editor and the downloads |
| Cobertura | Each `scope.txt` line: untouched, touched without findings, or with findings |
| Mapa | Scope assets plus the IPv4 addresses seen in command output |
| Grafo | Which finding derives from which (`derived_from`) |
| Matriz | Assets × techniques (`technique`) |
| KB | The repository's `kb/`, searchable, and «Agregar a la KB» |
| Adjuntos | Screenshots attached to the workspace and its findings |

The UI is in Spanish; reports are generated in English or Spanish.

## The report

Templates: **Technical** and **Executive**. Output: Markdown, self-contained HTML, and a
print view you save as PDF with Ctrl+P (uncheck "Headers and footers").

The report page is an editor with a live preview (A4 or Letter), reorderable sections,
an issuer-brand library, the client's logo on the cover and per-finding screenshots.
Drafts are saved per template inside the workspace. A download pins the sha256 of the
ledger, the draft and the template, so a stale page cannot produce a report.

Only `confirmed` findings with corroboration enter the report; `remediated` ones appear
apart. The page lists under "Outside the report" what was left out and why.

Custom templates go in `.claude/tools/report-templates/` (copy `tecnico.json`). The same
Markdown comes from the CLI: `findings.py render --tipo <name>`.

## What the views do not prove

- **Cobertura:** "touched" means a command named the asset, not that it was reached or
  tested in depth. What you type outside Pi is not seen.
- **Mapa:** an address is target content. It may belong to a third party, and nobody
  checked it is reachable. The page never writes the scope.
- **Grafo, Matriz:** drawn from what the model or the operator wrote in the ledger. An
  empty Matriz cell says only that the ledger has no finding there.

## Assistant (optional chat)

The detail's "Assistant" panel asks your OpenAI-compatible endpoint about one finding.

- The panel shows what is sent: the finding's fields, sanitized and fenced. The
  evidence output is **off** unless you switch it on.
- Only an endpoint on a private network is accepted.
- A reply never writes on its own: a proposed summary, impact or remediation shows an
  "Apply" button, with "Undo".

## Security notes

- **Loopback and same user only.** There is no login. Other users, and a container with
  host networking, get the connection cut. Use `127.0.0.1`; `localhost` is rejected.
- **Mind your proxies.** If Burp, ZAP or mitmproxy listens beyond loopback, anyone who
  reaches that proxy can read every ledger and change findings through it. Keep the
  proxy on `127.0.0.1` or stop the module meanwhile.
- **Evidence is untrusted content:** shown escaped, never run, never sent to the
  endpoint or the report.
- **Downloads leave the workspace.** They land wherever your browser saves files,
  outside the engagement's retention.
- Chat history, comments, drafts and screenshots live inside the workspace (mode 0600),
  outside git. Their retention is up to you.

## Tests

```bash
bash tools/report-test.sh     # ledger, module, sanitizer, HTTP views and downloads
```

Source: `docs/pi-hitl.md` §4c, with the caps and exact behavior of each page.
