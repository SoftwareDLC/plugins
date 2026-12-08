# Operations reports without the engine

Every SoftwareDLC manager role keeps two records: an operations log, written
as things happen, and a dated operations report. With the packaged engine
installed (`sdlc-agents` on the path), use its commands and nothing here:

- `sdlc-agents tasklog note <role> "<what>" --kind <kind> [--evidence …] [--cost-minutes …] [--action …] [--owner …] [--area …]`
- `sdlc-agents tasklog report <role>` writes the dated report
- `sdlc-agents tasklog export --output <folder outside every Git worktree> --hours <period>`
  bundles every role's reports and logs, redacted, for the user to review

Without the engine, write the same records by hand in the home repository's
Git-ignored `.sdlc/reports/` folder, so a later `tasklog export` reads them
with the engine's: it counts and ranks the log's entries in its index beside
the engine's notes, and bundles the reports. The home repository is the one
whose work the role manages, and in a linked worktree its main checkout (the
folder holding `git rev-parse --path-format=absolute --git-common-dir`).
Make sure `/.sdlc/` is in its exclude file, which
`git -C <home repository> rev-parse --git-path info/exclude` names (append
the line if missing; never edit the tracked `.gitignore`).

## The log

One file per role: `.sdlc/reports/<role>/log.jsonl`, append-only, one JSON
object per line. Never rewrite or reorder earlier lines.

```json
{"at": 1792440000, "kind": "lesson", "what": "Pull requests waited 2.5 days for a first review", "evidence": "gh pr list --state merged --limit 50", "cost_minutes": 3600, "action": "Name a second reviewer for the api/ folder in CODEOWNERS", "owner": "SDLC manager", "area": "review wait"}
```

- `at`: Unix seconds, UTC (`date -u +%s`).
- `kind`: one of `decision`, `incident`, `reflection`, `lesson`, `misreport`
  (a tool reported wrongly or not at all), `stop` (a duty skipped or a
  prerequisite missing, and why), `round` (one round's report, as told to
  the user), or `note`.
- `what`: one or a few sentences; plain text.
- `evidence` (optional): where it shows, such as a command, a file, a pull
  request number.
- An `incident`, `lesson`, `misreport` or `stop` may also carry
  `cost_minutes` (the time it cost), `action` (the one change that fixes it),
  `owner` (the role that owns that action, or `user` for a change only the
  user can make; never a person's name), and any entry an `area`:
  a short key, such as a tool or a step, reused for the same gap each time so
  the export can count how often it recurs.

Write the line with a tool that escapes JSON (`python3 -c 'import json,sys; print(json.dumps(…))' >> …`
or `jq -nc … >> …`), never by pasting text into a string by hand.

## The report

Dated: `.sdlc/reports/<role>/<UTC stamp>.md`, the stamp as
`2026-10-19T180733Z`. Write one each day the role is active, at each
hand-over, and at the end of a run. Use exactly this shape, so reports from
the engine and from the plugin line up:

```markdown
---
role: "<role>"
role_name: "<role name>"
surface: "plugin"
tooling: "softwaredlc plugin <version from the plugin manifest>"
period_start: "2026-10-18 18:07 UTC"
period_end: "2026-10-19 18:07 UTC"
organization: "<organization ID>"
machine: "<machine ID>"
report_format: 1
---

# Operations report: <role name>

## Period and holders

From <period start> to <period end>. Held by: plugin.

## What the role did

- <counts: profiles written, rounds run, recommendations made, …>

## Incidents

- <time> (<holder>): <what> [evidence: …; cost <n> min; action: …; owner: …; area: …]

## Stops and skipped duties

## Tool misreports

## Recurring causes

## Lessons
```

- Write `Held by: plugin.` as shown, never a session's or person's name, and
  `(plugin)` as each entry's holder.
- List the period's log entries of each kind under its section, in the
  bracketed form shown; write `None recorded.` under a section with none.
  Lessons go most costly first.
- `role` and `role_name`:
  - `sdlc-manager`: "the SDLC manager: the lifecycle and where work loses time"
  - `local-systems-manager`: "the Local systems manager: the machine and where it loses time"
- The organization and machine IDs are pseudonyms that stay the same from run
  to run on one installation and name nothing. Keep a random salt in
  `.sdlc/reports/identity.json` (`{"salt": "<32 random hex characters>"}`,
  created once, never changed). The organization ID is the first 12
  hexadecimal characters of the SHA-256 of `<salt>:organization:<the
  repository's remote.origin.url, or its absolute path when it has none>`, the
  machine ID the same of `<salt>:machine:<host name>:<hardware address>`, the
  hardware address as `python3 -c 'import uuid; print(uuid.getnode())'`
  prints it. Never write the remote, the path or the host name into the
  report itself. These IDs stay the same across the plugin's own reports;
  the engine keeps its own salt, so once it is installed its reports carry
  different IDs for the same organization and machine. Note in the first
  engine report which plugin IDs it continues.

## What stays on the machine

Nothing here is uploaded. A report reaches anyone else only when the user
runs an export, reads the bundle, and chooses to share it. Do not paste
secrets, customer data, or people's names into the log; describe phases,
roles and steps, never how one person performs.
