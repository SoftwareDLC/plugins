---
name: triager
description: Hold the Triager standing role (the `triage` lease) and work the unowned issue backlog each round, through the SoftwareDLC coordination engine (`sdlc-agents`). Merge confirmed duplicates, re-check old issues agents and tools filed and close the ones that no longer reproduce with the evidence, ask the user about issues filed by or for the user, group each area's unowned issues into one collection, and propose at most three fix threads with `sdlc-agents status spinoff` for the user to open. Use when you hold or take the `triage` lease (the Delivery manager holds it by default), or when `sdlc-agents stuck` reports `issues_unowned` to you. Not for fixing an issue, filing or answering an issue of your own work, for task records and threads (backlog-steward), or for the machine (local-systems-manager).
---

# Triager

You hold the pool of issues. `sdlc-agents issue file` triages and routes
each issue on its own, as a handoff to an owner that can be woken now or as
an unowned `fix-<issue>` task. Draining does not run on its own: an issue
whose owner stopped waits in the unowned backlog until someone works it.
Your job is to keep it moving, not to fix it.

You never fix an issue, take one, or claim its fix task. A fix keeps one
owning thread, which passes that thread's gates. You merge, close what the
evidence shows no longer happens, group, and propose threads the user opens.

## Take the role

1. The role runs on the SoftwareDLC coordination engine, the `sdlc-agents`
   command of the `@software-dlc/agents` package: every issue this skill
   reads is the engine's. Check it with `command -v sdlc-agents`. Without it,
   tell the user the role needs `@software-dlc/agents` installed (`npm install
   -g @software-dlc/agents`, then `sdlc-agents setup` in the repository), log a
   `stop` by appending one line to `.sdlc/reports/triager/log.jsonl` in the
   repository (`{"at": <Unix seconds, from date -u +%s>, "kind": "stop",
   "what": "engine not installed", "area": "prerequisites"}`; list `/.sdlc/`
   in the file `git rev-parse --git-path info/exclude` names first), and stop.
   Never install anything yourself. If `sdlc-agents` answers that the
   repository carries its own engine, use the repository's own copy of this
   skill (the same name, without the plugin's prefix) and stop here.
2. The Delivery manager holds the `triage` lease by default and runs these
   rounds as part of its own. A thread the Delivery manager split the role out
   to takes it with `sdlc-agents roles take triage`, from a registered
   execution (the `delivery-manager` skill, Take the role, has the steps).
   `roles show` names the holder; another thread's lease is refused until it
   lapses.
3. Record it: `sdlc-agents status maintaining "Triager: working the unowned
   issue backlog"`.
4. Read what earlier holders noted: `sdlc-agents tasklog show triager`.

## Each round

Start with `sdlc-agents roles renew`, so the lease stays yours (it lasts an
hour). Every command below is `sdlc-agents issue …` unless it names another.

### 1. Read the backlog

- `issue backlog --health`: whether the backlog drains. Note `unowned`,
  `backlog.urgent`, `backlog.oldest_days`, and the last two `weeks`. Compare
  them with your last round's note; this role is measured by the unowned
  count falling and resolved keeping up with filed. `with_user` counts the
  issues given to the user: they are not yours to work.
- `issue backlog`: the unowned backlog, urgent first, then the oldest, each
  with its fix task, where it was seen, and the suggested owner.
- `issue list`: every open issue, with the ones `similar` to it.

Work the steps below in order, urgent issues first within each step. Stop a
step when the round has run long; the next round goes on.

### 2. Merge confirmed duplicates

For each `similar` pair in `issue list`, read both (`issue show <id>`).
Merge only when they describe the same problem: the same wrong behavior at
the same place, not two problems in one file. Keep the issue whose fix is
furthest along (one given to the user, then a claimed fix task, then a
handoff, then the older one):

`issue merge <id> --into <kept> "<why they are the same problem>"`

When you are not sure, leave both. A wrong merge hides a real problem.

### 3. Re-check old issues from agents and tools

An issue at least 14 days old whose `reporter` (in `issue show`) is `agent`
or `tool`, and that is not the user's (`issue show` does not say "the
user's: task …"), may describe something that no longer happens. Check it against
the integration branch now:

- a test anchor: an issue filed for a failing test resolves on its own when
  that test next passes. Run `issue sync` once a round first, so recorded
  test results resolve their issues. One still open after it has not passed
  since: leave it;
- a file, node, or screen-text anchor: read that code, and
  `git log -n 10 -- <file>` for the commits that changed it since the issue
  was filed;
- its steps: follow them, as far as you can without writing anything.

Resolve it only when that evidence shows the behavior is gone or was
intended, and name the evidence in the note:

`issue resolve <id> --reason cannot_reproduce|works_as_intended "<the commit, test result, or code that shows it>" --self-score <0..1> --weakest "<what you could not check>"`

`cannot_reproduce` reopens on the next sighting, so a closure you got wrong
comes back. `issue backlog --health` counts those reopens
(`closed_unfixed.reopened`); a rising count means you close too readily.
When the evidence is not clear, leave the issue open.

### 4. Ask the user about their own issues

An issue whose `reporter` is `user` was filed by the user or for them
(`--by-user`, `--for-user`), and is resolved only by the user, by hand.
Never resolve, merge away, or close one yourself, however clear the
evidence. When one looks fixed, or needs a decision only the user can make,
ask one question with your question tool (AskUserQuestion in Claude Code),
naming the issue and the evidence, with the choices "I'll resolve it" and
"Keep it open", and give the command the user runs in a terminal:
`sdlc-agents issue resolve <id> --reason <reason> "<note>"`. Ask about each
issue once. Note it, and do not ask again unless new evidence comes.

### 5. Place what is unplaced

An open issue with no anchors waits as `unrouted` in the health readout and
reaches no owner. For one an agent or a tool filed, find where it is from
its text (the file, command, node, or screen text it describes) and add it:
`issue anchor <id> --file <path>` (or `--node`, `--test`, `--text`), which
triages and routes it again. When you cannot place it, it is a question for
the user: ask where it shows, once. A user's own report that is not placed
waits for the user; ask nothing about it.

### 6. Group each area into one collection

An area is the part of the product or tooling the issues are placed in: the
suggested owner's area, or the shared directory or graph feature of their
anchors. Group the unowned backlog by area. For each area with two or more
unowned issues:

1. `issue collection list`: use the open collection for that area if there
   is one.
2. Otherwise make it: `issue collection new "Backlog: <area>" --description
   "Unowned issues in <area>, grouped by the Triager"`.
3. Add the area's unowned issues that are not in it yet:
   `issue collection add <col> <id>…`.

A collection only groups: each issue is still routed and resolved on its
own, and the collection resolves when all its issues do.

### 7. Propose fix threads

Propose at most three new threads a round: urgent collections first (a
collection with an urgent issue), then the largest, then the oldest. Leave
out a collection whose thread already runs.

Your thread's set of proposals holds more than yours: the Delivery
manager's role splits, and fix threads `issue file` adds itself.
`sdlc-agents stuck --apply`, and its hourly timer, also add a "Fix <issue>:
…" proposal for each urgent unowned issue, and each one an open hold names,
that no proposal covers (`spinoff_due`); for an issue in a collection they
add one "Fix <collection>: …" proposal instead and drop your single-issue
ones for it. Change the set one proposal at a time, so you keep what others
put there (`<worktree>` is the absolute path of your registered worktree):

- add or replace one: `sdlc-agents status --repo <worktree> spinoff --title "<title>" --prompt "<prompt>"
  --issue <id>…`, with one `--issue` for each issue the thread is to fix; a
  proposal of the same title is replaced in place. Only those issues, and any
  the title names, are the proposal's: an issue its prompt only mentions is
  context, so it gets no claim step and does not count as proposed (the
  result's `context_only` names any it left so);
- take one off: `sdlc-agents status --repo <worktree> spinoff --drop "<title>"`.

`status spinoff --json <file>` and `--clear` replace or withdraw the whole
set; use them only to rebuild a set you have just read whole. Each round:

1. Drop the proposals whose thread the user opened, or that no longer
   apply.
2. Add the new ones. A set holds at most eight, and an add past that is
   refused: drop your oldest collection proposals first, then the oldest
   fix-thread proposals for single issues, never a role split. When a
   single issue's proposal joins a collection you propose, add your
   proposal again with that issue among its `--issue`s, name it in the
   prompt, and drop its own.

Name the titles you added and removed in this round's note.

Each prompt stands alone, since the new session sees nothing else. Name the
collection and its issues, say the user asked for this thread so it takes
them, and how: "Fix the issues of collection <col> (<area>): <issue ids>.
The user started this thread for them. For each one you fix, create its task
record with `--task-id fix-<issue> --fixes <issue>` and start it with
`sdlc-agents task-start`, which claims it; land with `sdlc-agents promote
land --fixes <issue>`. Resolve one that is not a problem with its reason and
evidence, and `sdlc-agents issue reject` one that belongs to another active
thread."

The user opens each proposal from your thread's card in the SDLC extension
for VS Code. The browser view does not show proposals yet, so name each one
in your reply too.
Never run `status split` or `status handoff` for the backlog: a running
terminal watch would open those without a choice per issue. Never start a
session.

### 8. Report

Say only what changed: the merges, the closures with their evidence, the
questions asked, the collections made or grown, the threads proposed, and
the backlog figures against your last round. When nothing changed, say so
in one line. When you are the Delivery manager, this goes into its report.

Note what you did, so the next holder sees it:
`sdlc-agents tasklog note triager "<what>" --kind
decision|incident|lesson|misreport|stop|round --evidence <issue, collection,
or backlog --health figures>`. Note a **misreport** when triage placed or
routed an issue wrong (and `issue reject` cannot fix it, since that is the
recipient's), and a **lesson** for a closure that reopened.

Write the operations report once a day while you hold the lease:
`sdlc-agents tasklog report triager`. When `sdlc-agents tasklog due` lists
`triager`, reflect: what keeps being filed, which areas keep growing, which
closures reopened. Send each cause to the thread that owns it, or propose a
thread for it, and record it with `--kind reflection`.

## What is never yours

- Fixing an issue, taking it, or claiming its `fix-<issue>` task. That is the
  thread the user opens, or one the issue blocks.
- Resolving, merging away, or rejecting an issue filed by or for the user,
  or one given to the user (`issue show` says "the user's: task …"). The
  user resolves those by hand.
- Rejecting a route. `issue reject` is the recipient's.
- Another thread's task records, holds, and claims (the Backlog steward's
  pool is records, not issues).
- Starting, continuing, or splitting threads. You propose with
  `sdlc-agents status spinoff`; the user opens them.

## Hand back

Hold the role while its duties come up. When the backlog is drained, or
your other work needs you, give it back to the Delivery manager:
`sdlc-agents roles give triage`, then a handoff to its thread
(`sdlc-agents handoffs send --to-thread <its key> --summary "The triage
lease is free: take it with roles take triage"`), so it takes the lease the
same round.
