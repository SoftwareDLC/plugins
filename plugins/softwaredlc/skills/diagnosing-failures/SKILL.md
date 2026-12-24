---
name: diagnosing-failures
description: Find the proven root cause of a failure before changing code, and escalate instead of guessing after repeated failed fixes. Use when a test, typecheck, lint, build, landing check, staging deploy or smoke check, or app behavior fails and the cause is not yet proven, including a fix-forward during your staging turn. Not for reviewing a finished change (evaluate-change), planning new work, or a failure another thread's landing caused, which goes to that thread.
---

# Diagnosing Failures

A fix that is not aimed at a proven cause usually moves the failure, hides it,
or adds a second one, and each guess costs a check run on a shared machine.
So prove the cause first, then fix it once.

The steps that name `sdlc-agents` use the SoftwareDLC coordination engine, the
`@software-dlc/agents` package (`command -v sdlc-agents`). Without it, find
owners with `git log` and route through the user instead. Never install
anything yourself.

## 1. Make a pass/fail loop

Find the narrowest command that shows the failure: one spec file, one test
name, one package's typecheck. Prefer it over a whole-repository run, which
takes minutes per try and may have to wait in the machine's heavy queue
(`sdlc-agents heavy`). Run it and keep the exact command, exit code, and the
first error, not only the last line. If you cannot make it fail on demand, say
so: an intermittent failure needs repeated runs and timing evidence before any
fix.

## 2. Read what changed

- `git log` and `git diff` since the last known pass, for the failing files and
  what they import.
- A similar case that still passes: what differs?
- If the change that broke it is another thread's landing
  (`sdlc-agents owners file <path>` or `sdlc-agents owners commit <sha>`, and
  `git log` on the failing files), hand that thread the evidence with
  `sdlc-agents handoffs send` and leave the fix to it.

## 3. Test one hypothesis at a time

Write down two to four causes that would explain all of the evidence, most
likely first. For each, name an observation that would prove it wrong, and
check that before editing anything: a log line, a value, a narrower test, a
`git stash` run against the old code. Change one thing per try. A change made
"to see if it helps" is a guess; if it seems to help, you still do not know
why.

Temporary logging is fine: tag each line `[DEBUG-<short id>]` and remove them
all before committing (`git diff | grep DEBUG-` is empty).

## 4. Fix the cause, with a test that failed first

Write or keep a test that reproduces the failure, run it, and see it fail for
the reason you proved, not with an unrelated error. Then fix the cause, run
the loop again, and run the checks around it (the package's tests, the
acceptance command). Put the confirmed cause in the commit message.

## 5. Stop after three failed fixes

When three fixes in a row have not made the loop pass, stop changing code. The
evidence says your model of the problem is wrong, or the problem is in a design
decision rather than a line. Then:

1. Write down what you tried, what each attempt showed, and what you now
   believe.
2. Route it:
   - a design or product question for the user: ask with your question tool
     and open `sdlc-agents status needs-user --because question "<question>"`;
   - code another thread owns: hand it over with `sdlc-agents handoffs send`;
   - a wait for more data: `sdlc-agents status results "<question>" --days 7
     --then "<next step>"`;
   - nobody owns it and you will not fix it: `sdlc-agents issue file` with the
     evidence.
3. Revert speculative edits, so the branch holds only proven changes.

During a staging turn, the turn's fix-forward duty still applies: escalate
inside the turn rather than leaving the queue with staging broken.

## Excuses and what is true

Agents commonly give these before a wrong diagnosis.

| Excuse                                          | What is true                                                                                              |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| "Not my change: it's in a file I didn't touch." | Other threads' landings break tests too. Run it on the integration branch, then hand it to its owner with that run. |
| "It passed on rerun, so it's a flake."          | A pass after a fail shows it is intermittent, not harmless. Often it is a real timeout or race.           |
| "One more retry or reload will settle it."      | Each patch tends to move the failure to the next step. Stop after three (section 5).                      |
| "Seeing X at the same time proves X."           | Correlation is a hypothesis. Check what would prove it wrong before acting or telling another thread.     |
| "It's probably X."                              | "Probably" is an untested hypothesis. Test it before changing anything for it.                            |
| "It's an environment problem in my worktree."   | Run it on the integration branch or in a fresh worktree; if it passes there, the difference is the cause. |

## Report

State the failure, the proven cause and the evidence that proved it, the fix,
and the commands that now pass. If the cause is not proven, say that plainly
and name what was ruled out.
