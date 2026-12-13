# Knowledge base

`kb/` is a knowledge base written **for agents to consume**: one topic per file, terse,
command-first, with placeholders instead of real hosts or credentials.

> **Lite ships a sample.** Four short generic entries show the format, and five are
> taken as they are from the private edition to show what a working entry looks like.
> The full knowledge base is not published. A name in `backticks` inside those five
> points to an entry Lite does not ship. Bring your own.

## Layout

| Folder | Holds |
|---|---|
| `tools/` | One file per tool or toolset: flags, invocation, gotchas |
| `techniques/` | One file per attack technique |
| `payloads/` | Reusable payloads and snippets, by theme |
| `platforms/` | Sanitized per-product patterns |

`kb/README.md` is the index and `kb/_template.md` is the template.

## Adding an entry

By hand:

1. Copy `_template.md` into the right folder with a kebab-case slug.
2. Fill the frontmatter (`category`, `updated`, `summary`).
3. Add a row to the index in `kb/README.md`.

With the curator: hand a source (a file path, a URL or pasted text) to
`@agent-knowledge-curator`. It normalizes, deduplicates and indexes it.

From the [report module](Report-Module): «KB» → «Agregar a la KB» leaves the text in
the gitignored `docs/kb-inbox/`, never in `kb/`. Hand that path to the curator, then
delete it. The form refuses text that looks like engagement data.

**No real hosts, IPs, credentials or client names in an entry.** The KB is committed;
engagement data is not.

## How it is used

- Agents search the index before reinventing a technique, and cite the entry they used.
- A finding can name its technique with `findings.py --technique <name>`, which fills
  the «Matriz» page (assets × techniques).
- The Pi panel's KB card shows which entries were read or searched in the session. It
  only sees Pi's own read tools: shell commands, subagents and earlier context are not
  instrumented, and it says so.

Sources: `kb/README.md`, `kb/_template.md`, `docs/pi-hitl.md` §4c and §8.
