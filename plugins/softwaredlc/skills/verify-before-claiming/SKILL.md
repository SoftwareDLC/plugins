---
name: verify-before-claiming
description: Check fresh evidence before reporting that work passes, is fixed, done, landed, or deployed, or asking the user to try it. Use before a closeout, `status done`, `task-finish` or `task-record finish` (SoftwareDLC coordination engine, `sdlc-agents`), a handoff, any message that reports a result or asks the user to try, test, or click something in the app, and whenever a subagent reports success. Not for designing tests, reviewing someone else's change (evaluate-change), or diagnosing a failure (diagnosing-failures).
---

# Verify Before Claiming

A report is only as good as the evidence behind it. A claim made from memory,
from a run before the last edit, or from a subagent's summary is a guess that
reads like a fact, and the user and other threads act on it. So check, then
claim exactly what the check showed.

The checks below that name `sdlc-agents` need the SoftwareDLC coordination
engine, the `@software-dlc/agents` package (`command -v sdlc-agents`). Without
it, use the project's own command for the same evidence, or say the check was
not run. Never install anything yourself.

## The check

1. Name the command or observation that would show the claim is true.
2. Run it now, after your last edit. An earlier run does not count once the
   code changed.
3. Read the whole result: the exit code, the counts, any warning or skipped
   test, not only the last line.
4. Compare it with the claim. If it shows less, claim less.
5. State the claim with its evidence: the command and what it returned.

## What each claim needs

| Claim                 | Evidence                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------ |
| Tests pass            | The test command run after the last edit, exit 0, and the pass and skip counts             |
| Fixed                 | The command that reproduced the failure, now passing, plus the checks around it            |
| Builds or typechecks  | That command (through `sdlc-agents heavy` when whole-repository), exit 0                   |
| Landed                | `promote land` returned `landed: true`, or the commit is on the integration branch         |
| On staging            | The environment reports the commit it runs, after the project's deploy                     |
| A subagent did it     | The diff, files, or transcript show it, not only the subagent's report                     |
| The UI works          | A browser run or screenshot of the screen, not the absence of errors                       |
| You can try it        | A passed walkthrough run of exactly those steps, on that environment (below)               |
| Nothing else affected | The checks for the code that depends on it, or a stated list of what was not run           |

## Before asking the user to try something

When you ask the user to try, test, or click something in the app, you are
telling them it works. What agents ask users to try often fails at once,
because the agent tested a narrower thing than what it asked for. So walk it
first:

1. Walk exactly the steps you will ask for, in your own browser, from the page
   the user starts on, against the real server, on the environment you will
   name.
2. Record the walk at the commit the user will get: the project's own browser
   test run, or your browser tool's screenshots of each step.
3. Cite the run (its output or screenshots) in the message that asks, with
   the environment and the steps.
4. If you cannot walk it (no browser tools, an environment you cannot reach),
   say plainly that you did not walk it yourself, and why, instead of asking
   as if it works.

In Claude Code, the engine's Stop hook refuses, once a turn, a reply that asks
the user to try something in the app without a cited, passed run of the
engine's own walkthrough at the current commit, and one that names an
environment by its address without such a run of that environment. That
walkthrough needs a walkthrough spec most projects do not have, and the hook
counts no other evidence, unless the project changed `turn.walkthrough` under
`rules` in `engine-rules.json` (with `command`, its own check decides). So
when it refuses, say plainly that the engine's
walkthrough was not run, cite the walk you did record, and end the turn. It
reads no environment from words such as "on staging": naming the right one
is yours.

## Words that mean the check is missing

"Should pass", "probably", "seems to", "I believe", "looks fixed": each says
the claim has no evidence yet. Run the check, or report the status as it is:
"not run", "failed: <first error>", "passed except <what>".

## Excuses and what is true

Agents give these when a claim is refused, or when the user asks later.

| Excuse                                  | What is true                                                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| "It was only docs or a note."           | Docs have checks too: a doc claimed fixed can still fail its formatter. Run the file's check or say none ran.  |
| "My earlier full run still covers it."  | It tested the code before the last edit. Claim each run for what it covered, and when.                         |
| "The run still in the queue covers it." | A run that started before the edit tests the old code.                                                         |
| "It passed locally, so it is done."     | Local is not staging. Say "passed locally" until staging reports the commit.                                   |
| "'Verified' meant the earlier result."  | A bare "verified" reads as current. Name the check each claim rests on.                                        |
| "It was already failing before me."     | Only a run on the integration branch shows that. Run it there, or say "not checked there".                     |
| "The full suite is too slow to run."    | Run the targeted check and say the full suite was not run.                                                     |
| "The subagent said it passed."          | Its report is a claim too; check its evidence.                                                                 |
| "The tests pass, so the user can try."  | Tests seed fresh data, open fixture pages, and stub replies. Walk the steps the user will take before you ask. |

## In closeouts

The closeout in the project's AGENTS.md workflow rules asks what was verified.
List each check with its command and result, and list what you did not run and
why. "Verified" alone, without a command, is not evidence.
