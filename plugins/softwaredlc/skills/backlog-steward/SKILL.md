---
name: backlog-steward
description: Hold the Backlog steward standing role (the `backlog` lease) and keep task records and thread state honest each round, through the SoftwareDLC coordination engine (`sdlc-agents`). Park threads that stopped without a hold, so nothing reads as work in progress when it is not, and send every started task past its estimate or reforecast to its owner to reforecast, finish, or cancel. Use when you hold or take the `backlog` lease (the Delivery manager holds it by default), or when `sdlc-agents stuck` reports `thread_unparked`, `thread_settled`, `task_overrun`, `assignment_orphaned` or `assignment_old` to you. Withdraw a task from the user's list only with read-only evidence it is done or replaced, or the user's answer. Not for editing another thread's records, plans, or holds, for continuing or closing a thread for the user, or for issues and the machine (local-systems-manager).
---

# Backlog Steward

You hold the pool of task records and thread state: the plans and task
records every thread keeps, and the state each thread records about itself.
Work piles up there when a thread stops without saying so. It still reads
as in progress in `sdlc-agents status ready` and the overlap check
(`sdlc-agents conflicts`), and its started tasks run past their estimates
with nobody looking at them. Your job is to make the records say what is
true, not to do the work.

The records decide each case, and `sdlc-agents stuck` reads them:

- `thread_unparked` (tier `auto`, parked only when named): a thread whose
  latest record is unfinished, that was not retired (taken over or archived),
  and has no live session, no open hold, no claim, and nothing recorded for a
  day.
- `thread_settled` (tier `auto`, closed only when named): a thread like
  that, whose only holds are parks, quiet for 7 days, and whose worktrees are
  gone or clean apart from caches, with their work on `origin/main`. It
  finished in all but its record.
- `task_overrun` (tier `nudge`, or `user` when its thread is quiet): a started
  task record past its latest range's high (its latest reforecast, or its
  original estimate when it has none; a suggested range counts as given),
  whose thread has no hold on it. It is not reported when the thread was
  already prompted to reforecast at that due time, or is paused (not seen busy
  for an hour), since a paused clock stops. A Claude thread that stopped is
  paused, so its stall shows as `thread_unparked`, not here; the `user` tier
  serves threads with no hook (Codex), which never pause.
- `assignment_orphaned` (tier `nudge`): a task on the user's list whose
  giving thread finished (no next slice) or retired with nobody.
- `assignment_old` (tier `user`): a task open on the user's list for 14
  days.

The user's list also cleans itself: `stuck --apply` and the hourly timer
record a merge task done once Git shows its commits on `origin/main`, or the
promotion record shows its pull requests merged (`assignment_shipped`), and withdraw a continue task nothing needs any more
(`continue_superseded`). Those are not yours to do.

## Take the role

1. The role runs on the SoftwareDLC coordination engine, the `sdlc-agents`
   command of the `@software-dlc/agents` package: every record this skill
   reads is the engine's. Check it with `command -v sdlc-agents`. Without it,
   tell the user the role needs `@software-dlc/agents` installed (`npm install
   -g @software-dlc/agents`, then `sdlc-agents setup` in the repository), log a
   `stop` by appending one line to `.sdlc/reports/backlog-steward/log.jsonl`
   in the repository (`{"at": <Unix seconds, from date -u +%s>, "kind":
   "stop", "what": "engine not installed", "area": "prerequisites"}`; list `/.sdlc/` in the file
   `git rev-parse --git-path info/exclude` names first), and stop. Never
   install anything yourself. If `sdlc-agents` answers that the repository
   carries its own coordination engine, the repository runs its own copy of
   this skill: use that one (the same name, without the plugin's prefix) and
   stop here.
2. The Delivery manager holds the `backlog` lease by default and runs these
   rounds as part of its own. A thread the Delivery manager split the role out
   to takes it with `sdlc-agents roles take backlog`, from a registered
   execution (registration needs a named branch and a worktree of its own;
   the `delivery-manager` skill, Take the role, has the steps).
   `sdlc-agents roles show` names the holder; a lease another thread holds is
   refused until it lapses.
3. Record it: `sdlc-agents status maintaining "Backlog steward: parking
   stopped threads, sending overrun tasks to their owners"`.
4. Read what earlier holders noted: `sdlc-agents tasklog show
   backlog-steward`.

## Each round

Start with `sdlc-agents roles renew`, so the lease stays yours (it lasts an
hour).

### 1. Park threads that stopped

1. `sdlc-agents stuck --tier auto` lists the `thread_unparked` items: each
   names the thread (`thread`, `thread_key`), the record that shows for it
   (`execution`), and how many days it has been silent. A thread that still
   holds a claim is not listed until `sdlc-agents stuck --apply` has released
   the claim, since the engine releases no claim whose owner has a hold.
2. Look at each one before parking it. Use your provider's list of running
   sessions (ListAgents in Claude Code) and `sdlc-agents sessions list` for a
   session the tool missed, and `sdlc-agents status --execution <execution>
   show` for its last summary. If it is live after all, leave it and say so
   in your report.
3. `sdlc-agents stuck --apply --kind thread_unparked` parks them. Only a run
   that names the kind parks; a plain `stuck --apply` and the hourly timer
   leave them. It opens a `paused` hold on that record, naming you and saying
   the thread's next status closes the hold, and does not heartbeat the
   record, so it does not look live. It checks live sessions again first, and
   parks nothing when no thread has been heard from for two hours, as after
   the machine slept. The hourly timer never parks.
4. A parked thread shows as paused. When it resumes, its next status (any
   phase, or done) closes the park; once it finishes, unless its done record
   names a next slice, `stuck --apply` and the hourly timer close any park it
   left (`finished_thread_hold`). After a day still parked `stuck` reports it
   as `paused_long` for the user to resume or close; that is the user's call,
   not yours. Report the threads you parked in your round, by title.

### 2. Close threads whose work shipped

1. `sdlc-agents stuck --tier auto` lists the `thread_settled` items too, in
   place of parking them: each names the thread, its record (`execution`),
   its silent days, and its next step (`next`) when it has one.
2. Look at each as before parking: a session the tool missed, or a summary
   that says work is still open, leaves it, and you say so in your report.
3. `sdlc-agents stuck --apply --kind thread_settled` records `done` for each,
   on that record, with source `backlog-steward` and its next step and its
   release kept, which closes its parks. Only a run that names the kind
   closes, never the hourly timer, and none while another session is live
   or after the machine slept. A kept next step leaves its worktrees to the
   user; without one the settled round removes them. Report the threads you
   closed, by title.

### 3. Send overrun tasks to their owners

1. `sdlc-agents stuck --changes` gives the new `task_overrun` items since your
   last round. Act on new ones only. When you are the Delivery manager, take
   them from the `--changes` run of your own round: a second run in the same
   round sees nothing new.
2. A `nudge` item's thread is at work. Tell it once, by notification, to the
   item's `thread_key`: `sdlc-agents notifications --repo <your worktree>
   send --to <thread_key> --message "<task> is <n> hours past its
   <estimate|reforecast>: reforecast it (task-record reforecast), finish it,
   or cancel it (task-record finish --outcome cancelled)"`. The `then` of the
   item says the same.
3. A `user` item's thread is quiet. Put it in your round's report: the user
   continues the thread, or it gets parked once it has been silent a day.

### 4. Clean up the user's task list

1. `sdlc-agents stuck --tier nudge` lists the `assignment_orphaned` items, and
   `sdlc-agents stuck --tier user` the `assignment_old` ones: each names the task
   and what it asks.
2. For an orphaned task, check read-only whether it is done: the commit,
   file, setting, or record it asks for. When it is done, or a newer task
   on the list replaces it, withdraw it with the evidence:
   `sdlc-agents status assign --task <id> --withdraw "<why, with the evidence>"`.
   The thread that gave it is told. Never withdraw on your own judgment
   alone: when no check settles it, keep it for the weekly question.
3. Once a week, ask the user about the rest with your question tool: list
   the orphaned and old tasks you could not settle, with each one's open
   waits on the user, in as many questions as it takes at four tasks each.
   Withdraw each one the user says is no longer needed, quoting the
   answer; an authority wait on the user for it closes on their word
   (`sdlc-agents status user-done --hold <id> "<their answer>"`).
4. Note each weekly question and each withdrawal as a decision with
   `--area "user tasks"`, so the next round knows when you last asked.
   A shrinking `assignment_old` count, and fewer tasks the user closes by
   hand, say the list stays current.

### 5. Report

Say only what changed: the threads you parked or closed, the overrun tasks you sent and
to whom, the user's tasks you withdrew and why, and any record you could not read (`sdlc-agents status ready` lists
plans whose worktree is gone as `worktree_gone`). When nothing changed, say
so in one line. When you are the Delivery manager, this goes into its report.

Note what you did and why, so the next holder sees it:
`sdlc-agents tasklog note backlog-steward "<what>" --kind
decision|incident|lesson|misreport|stop --evidence <stuck output,
notification, or hold>`. Note each overrun you sent to its owner as a
decision with `--area "task overrun"`, so your report counts them (the
threads you parked it counts from `stuck`). Note a **misreport** when `stuck`
or `status ready` said something the records did not bear out, a **stop**
for a duty you skipped or could not do, with why, and a **lesson** for what
the round taught, with `--cost-minutes`, `--action`, `--owner` and `--area`
(an incident, misreport or stop takes them too).

Write the operations report once a day while you hold the lease, and before
you hand it back: `sdlc-agents tasklog report backlog-steward`. When the
Delivery manager holds the lease, it writes this report.

When `sdlc-agents tasklog due` lists `backlog-steward`, reflect: read
`sdlc-agents tasklog show backlog-steward`, find what recurs (the same thread
parked again, the same kind of task running over), send each cause to its
owner or file it as an issue (`sdlc-agents issue file`), and record it with
`--kind reflection`.

## What is never yours

- Another thread's task records, plan, and claims. Only the owner reforecasts,
  finishes, or cancels its task. `task-record finish` releases only the
  caller's own claim. A finished thread's lapsed claims are `stuck --apply`'s
  (`claim_of_finished_thread`).
- Another thread's holds. You open a `paused` hold; the thread closes it (its
  next status, or `status resolve`), `stuck --apply` closes what a finished
  thread left, and you never resolve or reopen one for it.
- A task on the user's list you have no evidence or answer for: it stays
  until a check settles it or the user answers. The user's own tasks that
  are still needed are theirs to do.
- Continuing or taking over a thread, and closing one other than a
  `thread_settled` item. Those are the user's. Never start a session.

## Hand back

Hold the role while its duties come up. After an hour with no duty, or when
your other work needs you, give it back to the Delivery manager:
`sdlc-agents roles give backlog`, then a handoff to its thread
(`sdlc-agents handoffs send --to-thread <its key> --summary "The backlog
lease is free: take it with roles take backlog"`), so it takes the lease the
same round.
