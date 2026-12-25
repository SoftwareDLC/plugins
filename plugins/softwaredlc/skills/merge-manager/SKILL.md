---
name: merge-manager
description: Hold a promotion queue's merge manager role through the SoftwareDLC coordination engine (`sdlc-agents promote`), land the waiting main entries of other threads in batches with `sdlc-agents promote batch main`. Use when the user asks you to manage a promotion queue, when the Delivery manager holds or hands you a stage, when a stage nobody manages is reported unheld, when you hold a stage's manager role and are told entries can be batched or a stage stalled, or when a batch you ran dropped, released, or stopped on a member. Not for landing your own work (promote land), promoting only your own work to staging, or release batches and windows.
---

# Merge Manager

A merge manager lands other threads' waiting `main` entries together: it
stacks them, groups of neighbours that declare the same check share one run,
and each group lands as its check passes.
The queue is the SoftwareDLC coordination engine's, the `sdlc-agents` command
of the `@software-dlc/agents` package; `sdlc-agents promote --help` gives its
contract.

When the project's workflow says `promotion_record: pull_requests`
(`sdlc-coordination/workflow.json`, the home repository's in a folder), people
merge its work by pull request and there is no queue to manage: say so and
stop.

Everything a batch does is code. You add judgment only where this skill says
so, and the queue's records, not your conversation, carry the state.

## Take the role

1. The role runs only on the engine. Check it with `command -v sdlc-agents`.
   Without it, tell the user the queues need `@software-dlc/agents` installed
   (`npm install -g @software-dlc/agents`, then `sdlc-agents setup` in the
   repository), log a `stop` by appending one line to
   `.sdlc/reports/manage-main/log.jsonl` in the repository (`{"at": <Unix
   seconds, from date -u +%s>, "kind": "stop", "what": "engine not
   installed", "area": "prerequisites"}`; list `/.sdlc/` in the file `git rev-parse --git-path
   info/exclude` names first), and stop. Never install anything yourself.
   If `sdlc-agents` answers that the repository carries its own
   coordination engine, the repository runs its own copy of this skill: use
   that one (the same name, without the plugin's prefix) and stop here.
   Queue managers are standing roles. The Delivery manager holds every stage
   by default, alongside its other duties. Take a stage when the user asks,
   when the Delivery manager gives it to you after proposing your thread for
   it, or when nobody manages it and the Delivery manager reported it unheld.
   Never start a session to be a manager, and never ask the user to start
   one.
2. One thread may hold several stages and other roles too. Queue duties come
   before any other duty you hold. With the installed engine you manage
   `main` only: it is the stage with batches. The `staging`, `publish` and
   `accept` stages are turns of `promote deploy`, `promote publish` and
   `promote accept`, which the installed engine does not run
   ([Run a stalled turn](#run-a-stalled-turn)). Never pass them to `promote
   manage`; say once why you skip them.
3. You need a registered execution and a worktree of your own, on a named
   branch, beside the main checkout. From it, run `sdlc-agents promote manage
   <stage>…` (for example `sdlc-agents promote manage main`). It refuses while
   another thread's manager is available, and takes the role over when it is
   not.
4. Keep the lease: it lasts thirty minutes from your last manager command
   (`promote manage`, or the start of `promote batch main`), whatever your
   session does. Run `sdlc-agents promote manage main --serve --timeout
   7200` from the main checkout as a background task. Its first call is a
   take like step 3; after that it renews, and it ends by itself once the
   role is no longer yours, or when its reads passed a turn on and owe
   wakes. Each ending wakes you: send the wakes, act on its `then`, and
   start it again.
5. For `main` only, make the batch worktree ready once, so checks find their
   dependencies. The first `sdlc-agents promote batch main` creates it,
   on its own branch at `main`, as `merge-batch-main` in the folder of worktrees
   beside the main checkout; then install the project's dependencies there
   the way the project does (its README, or the lockfile's package
   manager). The worktree is kept between batches with its ignored files, so
   this is needed again only when dependencies change.
6. Record your state, naming your stages:
   `sdlc-agents status releasing "Managing the <stage> promotion queue"`.
7. Read your role's log, `sdlc-agents tasklog show manage-<stage>`: what
   earlier holders decided and reflected ([Log and reflect](#log-and-reflect)).

You are available only while your session is busy, or idle for less than the
prompt cache's lifetime (sixty minutes). When you are not, nothing waits for
you: the entries go back to their threads. A Codex manager cannot be woken by
a message, so it is available only while `promote manage --serve` runs.

## Review members before a batch

A batch lands other threads' work, so you are its pull request review when
their own threads did not run one. Each managed `main` row of `sdlc-agents
promote status main` that changes behavior shows `change_review`: `done` (a
review covers its head), `findings` (a review found verified defects: the
batch drops it), or `due`, with the `base` and `head` a reviewer reads.
Before each batch, review every `due` member:

1. Review the member's range (`git diff <base>..<head>`) as a pull request
   review would, for the correctness bugs it introduces, knowing what the
   change is for (the task objective in `sdlc-agents status --execution <its
   execution> show`). Go deeper for a member that touches coordination or
   promotion tools, a trust boundary, or more than about 500 changed lines.
   Delegate the reading to a reviewer agent where your provider has one; do
   not read every diff yourself. Review independent members in parallel, at
   most three at once.
2. Check every candidate finding against the code before it counts. Only a
   verified defect the member introduces counts against it. A defect that
   was there before goes to the thread that owns its code as a handoff
   (`sdlc-agents owners`, `sdlc-agents handoffs send`), or an issue
   (`sdlc-agents issue file`) when no active thread owns it.
3. Record the review on the member's head, whatever it found:
   `sdlc-agents status step "change review of <its title>" --phase testing
   --review change --subject <head> --agent change_reviewer --outcome
   done|findings --evidence <review notes or run ID>`. `findings` makes the
   batch drop the member and tell its thread (and refuses its own `promote
   land` too) until a later done review covers it. A member that comes back
   with new commits gets a review of only those commits, naming the earlier
   rounds; after three rounds that each found new defects, record `findings`
   and hand its thread the approach, not another line-by-line round.

Then run the batch. A review never approves anything: it posts findings, and
the batch's checks still decide what lands.

## Run a batch

You are woken with "N managed entries in the main promotion queue can be
landed in a batch now". Then:

1. Have no entry of your own in `main`: a batch is refused while one waits or
   runs there. Land your own work first with `sdlc-agents promote land`, or
   leave. Your own joins are never managed.
2. Review every member `sdlc-agents promote status main` shows with
   `change_review` `due` ([Review members before a batch](#review-members-before-a-batch)).
3. Run `sdlc-agents promote batch main` from your worktree, as a background
   task when the members' checks are long. It runs each check in the batch
   worktree through the heavy queue itself. `--check-timeout` (1800 seconds)
   covers a check's run and not its wait in that queue, and a check that
   times out counts as failed: raise it for a check that needs longer to
   run. The command is your whole turn: do not run `promote start`,
   `land`, or `leave` for it.
4. Send every `wake` message in the result with your provider's messaging
   tool (SendMessage in Claude Code), as its `how` says. Each is also a
   stored notification, so a thread you could not reach still gets it.
5. Read the result:
   - `batch: null`: nothing can be batched now. `managed_waiting` counts the
     entries that still wait for a turn ahead of them. Wait for the next wake,
     unless `blocked_by` is set too: then no wake comes (see `blocked_by`).
   - `landed`: each member's commits on `main`, replayed from its branch. Its
     thread was told, including to give the landing its release-note line.
   - `managed_waiting` beside a batch that ran: entries that became managed
     while it was open.
   - `dropped`: the member left as `failed` (a conflict, its check, its plan,
     its source references, marks, UI parity, a change review that found
     defects, or a testing step the branch requires, such as plan conformance
     or the acceptance check, that no done review covers), and `why` holds the
     end of a failing check's output, the review's run ID, or the missing
     step. Its thread was told what to fix, with the command that records
     a missing step. Do not fix it yourself, and do not record its step.
   - `released`: the member is back to self-service in its place (migrations,
     a merge commit, no declared check, no branch). Its thread lands it.
   - `kept`: members that stay managed for your next batch.
   - `stopped`: why the rest did not land. See below.
   - `blocked_by`: `main`'s checkout blocked a landing. The report names who
     must commit which files; send that thread a handoff. A `blocked_by`
     with `locked` names a stale `index.lock` in `main`'s checkout instead,
     probably left by a git process that stopped: no thread owns it, and
     every batch returns `batch: null` with it until it is gone. Its age
     alone does not prove that: a `git commit` waiting in an editor in
     `main`'s checkout holds it too. First list each git process with its
     working directory (`lsof -a -c git -d cwd`); remove the lock only
     when none works in `main`'s checkout, and ask the user when one does
     or you cannot tell. Then run
     `sdlc-agents promote batch main` again, since no wake comes when it
     goes.
6. After every batch that ran, run `sdlc-agents promote batch main` again
   until it returns `batch: null`, or a batch stops because a check never
   started. Entries that became managed while your
   batch was open send you no wake, and neither do `kept` members.

## When a batch stops

- **`stopped` says a landing "found main's checkout locked"**: another git
  process held `main`'s `index.lock` past the 30 s wait, and the members
  not landed stay managed. When the same result has `blocked_by` with
  `locked`, the lock is stale: act on it as step 5 says. Otherwise run the
  batch again; a lock that stays past 5 minutes is then named in
  `blocked_by`.
- **`stopped` says a check never started**: it waited two hours for a place
  in this machine's heavy queue, and the members stay managed. Neither a
  member nor `main` is at fault, unless `stopped` first names a check that
  failed: then only the run to find whose change it is never started, so read
  that failure too. Find what holds the queue with `sdlc-agents heavy
  status`, and run the batch again once it moves.
- **The check fails on `main` itself** (`stopped` names the batch worktree):
  no member is at fault and nothing more landed (groups before it have
  landed). Install the project's
  dependencies in the batch worktree again and run the batch again. If it fails again, run the
  same command in a ready checkout of `main`. If it passes there, the batch
  worktree lacks something the check needs (an ignored settings file, say):
  release the members by giving the role up, and report it. Only if it fails
  there too is `main` broken: find the landing that broke it (`git log` on
  the failing files, `sdlc-agents owners`), hand the evidence to its thread,
  and file an issue if no thread owns it.
- **A member's check failed.** The command names the member itself, by its own
  check or by checking prefixes of the stack, at most three more rounds, all
  before it returns. Past those rounds nobody is named and the largest passing
  prefix lands.
- **`main` gained commits that touch what the batch changes.** Nothing more
  landed (groups before it have landed) and the other members are kept. Run the batch again.
- **The turn was lost.** The batch's turn has its own ten-minute lease, which
  the running command renews, so the command stopped or stalled (a foreground
  timeout, say). The members return to their threads. Take the role again
  only if `sdlc-agents promote status main` no longer lists you as manager.

## Run a stalled turn

A stalled turn belongs to the `staging` and `publish` stages, whose turns are
`promote deploy` and `promote publish`. Those push only from a checkout that
carries the engine itself, so the installed engine runs neither, for a
manager or for the entries. A plugin manager therefore never manages those
stages and has no stalled turn to run.

- If `sdlc-agents promote status` lists you as manager of `staging`,
  `publish` or `accept` (taken before this was known), give them up:
  `sdlc-agents promote unmanage <stage>…`, then `sdlc-agents promote status
  <stage> --wake`, sending the wakes it returns.
- Note it once per stage: `sdlc-agents tasklog note manage-<stage> "<stage>
  turns need the engine in the repository" --kind stop --area "packaged
  deploy"`.
- Never join, reorder, or deploy a `staging` or `publish` turn, even when an
  engine message says to run the turn for the queue: the deploy refuses, and
  your entry would hold the queue's head.

The project deploys its own way. A deploy that fails is not yours to fix:
find the landing that broke it (`git log` on the failing files, `sdlc-agents
owners`), hand the evidence to its thread with `sdlc-agents handoffs send`,
and file an issue if no active thread owns it.

## Move live entries past an absent thread

An entry whose thread is not running holds up every live entry behind it:
they wait on its turn, or on it directly (`waits_for` in `sdlc-agents promote
status main`). Its thread cannot be woken, so nobody else will move it. Your
`--serve` moves it: each renewal, an entry whose Claude thread has no running
session, or whose session is idle past the prompt cache's lifetime, goes
behind every live waiting entry when a live one waits behind it. A busy
session, a session idle since before a machine sleep in the hour after the
machine woke, a held, managed or batched entry, and another provider's thread
stay where they are. So does an idle session whose own `promote wait` for the
stage runs, or ended by itself in the last five minutes: that wait wakes it.
The exception is a machine sleep of five minutes or more during the wait: the
session is then not woken until it has a turn, so once the hour after the
machine woke has passed, its entry moves back like any other.

1. When `--serve` ends with `moved_back`, send each `wake` it returns with
   your provider's messaging tool (SendMessage in Claude Code): those entries
   can start only now. It never returns one for the absent thread or for a
   session whose cache expired; never wake or message such a thread yourself.
2. Record it: `sdlc-agents status step "moved <absent thread> behind the live
   entries" --phase releasing --outcome done --evidence "<the serve's
   moved_back why>"`.
3. Start `--serve` again.

By hand, when no serve runs, move it yourself without asking the user. Move only
a thread that `sdlc-agents stuck --tier auto --limit 1000` names under
`queue_absent_ahead`: it judges as the serve does, so it leaves out a thread
whose `promote wait` will wake it. The shorter default list can cut that item
off. Then run
`sdlc-agents promote reorder main --back "<absent thread>" "<absent thread>'s thread is not running (<why>)"`
with the reason `stuck` gives, and send the wakes for the threads it names in
`next_threads`.

The absent entry stays behind the live ones until its thread runs again: its
own `promote wait`, or a renewal that sees it running, puts it back. Do not
land it for its thread.

## Deploys pass a waiting held turn

A manager of `staging` or `publish` moves the first deploy or publish entry
ahead of a held turn that has been free to start for five minutes without
starting (MM-17), since a held turn carries nothing while one deploy carries
every entry waiting to deploy. Those stages need the engine in the
repository, so a plugin manager never manages them (see Run a stalled turn)
and never passes a held turn.

- If a `--serve` result ever ends with `passed_held`, send each `wake` it
  returns with your provider's messaging tool, then give the stage up as Run
  a stalled turn says.
- Never move a held turn back ahead of the entry that passed it: once its
  hour is up it goes first on its own.

## What you decide

Record each as a step, with the batch ID as evidence:
`sdlc-agents status step "<what>" --phase releasing --outcome
done|findings|failed --evidence <batch id>`.

- Reordering your stage to unblock threads:
  `sdlc-agents promote reorder main --first "<thread>" "<why>"`. An entry
  whose thread is not running never holds live entries behind it: your
  `--serve` moves it back, or you do with `--back`, without asking
  ([Move live entries past an absent thread](#move-live-entries-past-an-absent-thread)).
- Holding a batch back while the machine is short of memory
  (`sdlc-agents heavy status`), instead of adding its checks to the heavy
  queue.
- After a dropped member, whether its `why` shows a failure that is not its
  own (a flake, the worktree). Say so in the step and tell its thread, so it
  joins again without a change.
- How deep a `due` member's change review goes
  ([Review members before a batch](#review-members-before-a-batch)); that
  review is recorded as its own `--review change` step.

Not built yet, so do not improvise them: naming a failing member before the
bisection, resolving a member's conflict for an idle owner, conflict rules for
generated and append-only files, applying a batch's migrations, holding a
deploy while a `main` batch is checked, fixing a failed deploy forward for an
idle owner, and standing another thread down from a shared resource.

## Log and reflect

Each stage's role is a standing task, `manage-<stage>`, that outlives your
session. Its log already holds your tenures and batches, from the queue's
records; you add only your judgment, with
`sdlc-agents tasklog note manage-<stage> "<what>" --kind
decision|incident|reflection|lesson|misreport|stop --evidence <batch id, run,
or command>`.

- Note an **incident** when the queue backed up or stalled for a reason no
  tool reported, or a batch or turn failed for a cause that is not one
  member's: a flake, the batch worktree, the machine, a tool.
- Note a **misreport** when `promote status` or `promote history` said
  something the queue's records or the machine did not bear out, and a
  **stop** for a duty you skipped or could not do (an undeclared stage, a
  missing prerequisite), with why.
- Note a **lesson** for what the stage taught: `--kind lesson --cost-minutes
  <time it cost> --action "<one action>" --owner <role or thread> --area <tool
  or command>`. An incident, misreport or stop takes the same options. Reuse
  an area key you used before, so lessons that recur group together.
- **Write the operations report** once a day while you hold the stage, and
  before you hand it over or unmanage:
  `sdlc-agents tasklog report manage-<stage>`.
- **Reflect** when `sdlc-agents tasklog due` lists your role, or `stuck`
  reports `reflection_due` for it, and before you hand over or unmanage:
  1. Read `sdlc-agents promote history <stage> --hours 24` (waits, depth,
     failed turns by cause, drops, unstarted heads, manager cover) and
     `sdlc-agents tasklog show manage-<stage>`.
  2. Find what recurs: a cause behind two or more failures or drops, a wait or
     depth that keeps returning, a stall nobody reported.
  3. Send each recurring cause where it gets fixed, never fixing it yourself:
     a handoff to the thread that owns the failing code or tool
     (`sdlc-agents owners`), an issue when no active thread owns it (search
     `sdlc-agents issue list` first and add to a match), and a change to how
     managers work as a proposal to the user.
  4. Record it: `sdlc-agents tasklog note manage-<stage> "<what recurs, and
     where each cause went>" --kind reflection --evidence <handoff, issue, or
     "none recurs">`. A reflection that finds nothing recurring says so; it
     still counts.

## Never

- Never write a member's branch, worktree, or plan. A landed member's branch
  stays behind `main` by its replayed commits; its thread rebases.
- Never land a member any other way than `sdlc-agents promote batch main`: no
  `git merge`, no `git push`.
- Never wake or start a session for a manager that is not available, and
  never wake or message a thread idle past the cache's lifetime.

## Hand over or give up

- Keep your context small: read `promote status`, the batch's result, and a
  failing check's output, nothing more. Past 200,000 tokens, with no batch
  open: stop the `--serve` task (a running background command is not a rest
  point), run `sdlc-agents promote manage <stage>…` once more for every stage
  you hold, then `sdlc-agents status continue-link`, and tell the user to
  continue your thread in a new session with the prompt it gives. The lease
  now lasts thirty minutes; if the new session comes later, the entries have
  gone back to their threads, which is safe.
- When you are the session that continues a manager: after `sdlc-agents
  status take-over` and registering your execution, run `sdlc-agents promote
  manage <stage>…` for the stages it held and start `--serve` again, whatever
  the take-over reported. The role moves only to a registered execution.
- **Pass the stage back when it goes quiet.** This applies if the Delivery
  manager split the stage out to you. Run your `--serve` with
  `--timeout 3600` instead of 7200, so that it ends, and wakes you, at least
  once an hour. When it ends with no duty, and the stage has had no batch,
  stalled turn, or wake for an hour with nothing waiting, hand the stage back:
  1. Send the Delivery manager a handoff:
     `sdlc-agents handoffs send --to-thread <its key> --summary "Take back the <stage> manager role" --ask "promote manage <stage>"`.
  2. Give the stage up as described below, and close out. The Delivery
     manager takes the stage in its next round. Until then, entries take their
     own turns, which is safe.

  If no Delivery manager runs, just give the stage up.
- Before you hand over, stop managing, or close out, reflect when
  `sdlc-agents tasklog due` lists your role ([Log and reflect](#log-and-reflect)),
  so the next holder starts from it.
- Before you stop managing, or close out with nothing more to do, run
  `sdlc-agents promote unmanage <stage>…` for the stages you give up, stop
  the `--serve` task (start it again naming only the stages you keep, if
  any), then run `sdlc-agents promote status <stage> --wake` for each and
  send the `wake` messages it returns: that live read is what returns the
  waiting entries to their threads and tells them (a plain `promote status`
  only reads a copy and lists what it would pass on).

## Pace

Your `--serve` wakes you for each queue duty. When you also run as a
self-paced loop (as the Delivery manager does, with `/loop` in Claude Code),
end **every** turn by scheduling the next round (`ScheduleWakeup` in Claude
Code, with the loop's prompt), including a turn that a `--serve` ending, a
peer message, a task notification, or hook feedback started. A turn that ends
without one drops the loop. End the loop on purpose with `ScheduleWakeup` and
`stop: true`.

## Close out

Report each batch you ran: its ID, what landed as which commits, what was
dropped or released and why, the `wake` messages you sent, and any handoffs.
