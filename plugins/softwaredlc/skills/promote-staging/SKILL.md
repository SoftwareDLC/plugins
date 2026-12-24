---
name: promote-staging
description: Take your turn in the staging promotion queue of the SoftwareDLC coordination engine (`sdlc-agents promote`) for your own landed work, take held staging turns, and, where the repository carries the engine itself, deploy to the project's hosted staging environment, confirm staging runs it, and fix staging when your turn breaks it. Use when work you landed on the integration branch wants staging, when your staging turn comes, or when a staging migration, deploy, or smoke check fails during your turn. Not for production releases, local database work, or other threads' turns.
---

# Promote to Staging

There is no staging steward. Each thread promotes its own landed work, one
thread at a time, through the staging promotion queue. The queue is the
SoftwareDLC coordination engine's, the `sdlc-agents` command of the
`@software-dlc/agents` package; `sdlc-agents promote --help` gives its
contract.

Check the engine with `command -v sdlc-agents`. Without it, tell the user
staging promotion needs `@software-dlc/agents` installed (`npm install -g
@software-dlc/agents`, then `sdlc-agents setup` in the repository), log a
`stop` by appending one line to `.sdlc/reports/promote-staging/log.jsonl` in
the repository (`{"at": <Unix seconds, from date -u +%s>, "kind": "stop",
"what": "engine not installed", "area": "prerequisites"}`; list `/.sdlc/` in
the file `git rev-parse --git-path info/exclude` names first), and stop.
Never install anything yourself. If `sdlc-agents` answers that the
repository carries its own coordination engine, use the repository's own
copy of this skill (the same name, without the plugin's prefix) and stop.

Staging is whatever the project's `sdlc-coordination/project.json` declares:
its `environments` entry `staging`, with the ref that says what it runs, and
any `deploy` settings (the branch it fast-forwards, the build, the smoke
check, and any suite). `sdlc-agents project show` prints them. When the
project declares no staging environment, say that staging is not set up for
this project, log it as a `stop` the same way (`"what": "no staging
environment declared"`), and stop. Held turns need no `deploy` settings.

When the project's workflow says `promotion_record: pull_requests`
(`sdlc-coordination/workflow.json`, the home repository's in a folder), work
moves by pull requests that people merge and there is no staging queue to
join: say so, follow `promotion_due` from `sdlc-agents conflicts` instead, and
stop.

Every form of `sdlc-agents promote deploy`, `--rebuild` included, runs only
from a checkout that carries the engine itself, so the installed engine
always refuses it, and refuses `promote join staging` unless the join is
held (`--hold`), before any queue step. With the installed engine, staging
follows the integration branch once the user pushes it, through their deploy
host's Git integration or their CI: after landing, tell the user what landed
and that it waits for that push (`sdlc-agents status needs-user --because
authority "Push <integration branch> to deploy <commit> to staging"`), and
use this skill only for held turns (staging work that is not a deploy).
Never replace the pre-push guard, change Git's hooks, or loosen a push deny
rule to get around a refusal, and never propose it.

## Take your turn

1. Land your work on the integration branch first (`sdlc-agents promote
   land`). Record `sdlc-agents status … --target staging`.
2. Join the queue from your checkout root:
   `sdlc-agents promote join staging`. Keep working on other things. A
   Claude thread is woken when its turn comes. Otherwise wait with
   `sdlc-agents promote wait staging`, as a background task or in the turn.
   For staging work that is not a deploy and needs the stage to itself (a
   load test, an exclusive test run), join with
   `sdlc-agents promote join staging --hold --note "<what>" --for <minutes>`
   instead: no other turn carries that entry and no manager runs a turn over
   it, and `--for` is how long it should take, which `promote status` shows.
   Where the project's `verification-policy.json` declares `held_tests`, also
   name what the turn runs with `--for-test <key>`, or `--for-test none` for a
   turn that runs no test. A test with a perf-branch path (`perf: true`) is
   refused, with the perf-branch commands that run it without holding
   staging; hold staging for it only when that path cannot serve now, with
   `--staging-fallback "<why>"`, which `promote status staging` counts.
   It lets one deploy go first, which carries every deploy waiting, then
   takes its place. When your turn comes, start it with `sdlc-agents promote
   start staging`, renew it with `sdlc-agents promote renew staging` every
   few minutes while the work runs (a turn lapses after ten minutes
   unrenewed), do not deploy in it, and leave with `sdlc-agents promote
   leave staging --outcome done "<what ran>"`. A held head left unstarted for
   thirty minutes loses its place; start it as soon as it is first, since a
   waiting deploy may be moved ahead of it after five minutes. While the
   deploy before it still runs the staging suite, `promote start` refuses it
   and keeps its place; run it again every few minutes until the suite ends.

   For a critical fix that testers or users are blocked on, join with
   `sdlc-agents promote join staging --expedite "<why it cannot wait>"`. The
   entry goes before every waiting entry, after earlier expedited ones, and
   your deploy cancels the previous deploy's staging suite run instead of
   waiting for it. `promote status staging` shows the reason for review, so
   expedite only what truly cannot wait.
3. When your turn comes, run `sdlc-agents promote deploy` from the project's
   main checkout, with no options before `deploy`. It deploys the
   integration branch's head, so other landed work that staging lacks goes
   with yours. In order, it checks that the commit is on the integration
   branch and that the push fast-forwards staging's branch, checks migration
   order against what staging applied (when the project declares
   migrations), runs the project's staging build in a throwaway worktree,
   checks again and pushes, never forced, waits until staging serves the
   commit, and runs the project's smoke check against it. If the integration
   branch moved during the build and only `project.json` changed, it deploys
   again once by itself, keeping your turn; its result shows `rerun_of`. If
   it refuses before the turn starts (a `promote deploy refuses:` message;
   the installed engine never gets here, see above), give up your place with `sdlc-agents promote leave staging
   --outcome left "deploy refused: <its message>"` so the next thread goes,
   log a `stop`, and tell the user the deploy is theirs to run the project's
   own way, naming the commit.
4. On success it leaves the queue and returns `wake` for the next thread.
   Send each message with your provider's messaging tool (SendMessage in
   Claude Code). Where the project declares a staging suite, the command
   waits for it outside the turn and reports it under `suite` with its
   `outcome`. If it failed, find whether your landing caused it and fix it
   forward, or hand it to the owning thread. Any other outcome comes with
   `then` saying what to do; rerun or record a suite run only through
   `sdlc-agents ci rerun <run id>` and `sdlc-agents ci pull <run id>`.

Before your first deploy of a risky change, evaluate it yourself (the
`evaluate-change` skill, smallest useful cohort). That is a checkpoint, not a
reason to stop.

## When your turn fails

- **Before the push** (not on the integration branch, not a fast-forward,
  migration order, the build, or the check before the push, except its one
  rerun on a branch that moved): the turn is given up and staging is
  unchanged. Fix it on the integration branch through the main queue, then
  join the staging queue again. A staging branch the integration branch
  cannot fast-forward is a question for the user. Never force it.
- **After the push** (rollout or smoke): your turn stays open as a fix
  forward (`fixing_since` in `sdlc-agents promote status staging`), because
  staging now runs your commit. Renew it while you work. Find the first
  failing surface: the hosting provider's deploy, the first migration
  staging has not applied, or runtime behavior. Fix it forward on the
  integration branch and run `sdlc-agents promote deploy` again; while the
  turn fixes forward, a redeploy that fails before its push keeps the turn
  too. Give the fix up only if you cannot fix it, with `sdlc-agents promote
  leave staging --outcome failed --reason "<why>" "…"`; then hand the
  evidence to the owner, or ask the user.
- **Overdue** (`overdue: true`): the build or rollout ran past its usual
  time, estimated from recent successful runs. An overdue build was stopped
  and the turn given up: find why it was slow before joining again. An
  overdue rollout keeps your turn: check the hosting provider's deployment
  for the commit now. If it failed, fix it forward; if it is still building
  normally, run `sdlc-agents promote deploy` again to resume waiting.
- **Waiting on a release step** (`waiting_on_step`): staging stopped at a
  migration that declares a person's step (`release_steps` lists them). It
  is a person's step, so assign it to the user with `sdlc-agents status
  assign --because authority` and open a `needs-user` hold on that task.
  Keep your turn renewed; when they report it done, run `sdlc-agents promote
  deploy` again to resume waiting.

What you may fix during your turn:

- **Replay failure.** A historical migration fails only on a fresh or
  staging database. Fix it in place as the project's AGENTS.md workflow
  rules allow, and prove the end state is unchanged for databases that
  already applied it.
- **Plumbing.** Build scripts and configuration for staging, a missing
  platform extension or setting the app already assumes, or migration
  ordering between threads' committed work.
- **Product defect** in another thread's work, even one only staging shows:
  send its owner a handoff with `sdlc-agents handoffs send`, including the
  SHA, the staging evidence, and the failing scenario. Do not edit another
  thread's pending files.
- **Environment state.** Missing hosting or database settings, secrets, or
  integrations. Ask the user for the exact setting; that is a request for the
  user, which may block your thread. A hosted environment variable goes
  through `sdlc-agents status env-change` (below), never a plain message.

## Hosted environment variables

A variable set on the host changes nothing served until the environment is
built again, and a rebuild started by hand from the host's dashboard may
rebuild another branch's deployment. So:

1. Record the need, never the value: `sdlc-agents status env-change <NAME>
   --environment staging|production "<why>"`. It gives the user a task
   (because authority), reused if one is open. Open `sdlc-agents status
   needs-user --because authority --task <it>` if you wait on it. The user
   sets it and marks the task done.
2. Staging: once the task is done, `sdlc-agents promote status staging`
   lists the change under `env_changes.rebuild_due`. With the installed
   engine the rebuild is the project's own: tell the user staging needs
   rebuilding for `<NAME>`, the project's own way, and do not join for it.
   Where the repository carries the engine, join with `sdlc-agents promote
   join staging --hold --for-test none --note "rebuild for <NAME>"`, start the
   turn, and run
   `sdlc-agents promote deploy --rebuild` from the main checkout. It pushes
   nothing: it rebuilds staging's own head through the project's staging
   deploy hook, confirms the new deployment, smoke-checks it, records it and
   ends the turn. If it refuses, end the held turn with `sdlc-agents promote
   leave staging --outcome left "rebuild refused: <its message>"` and tell
   the user. A deploy that pushes also counts as the rebuild. A timeout or
   smoke failure keeps the turn, as after a push.
3. Production: agents never rebuild it. The production merge question names
   each open production change, and the merge deploys with it.

Never run `git push` yourself, push migrations or reset, relink, or repair
migration history on staging's database by hand. Never touch production or
the local database for a staging fix. A partly applied staging history is
repaired by deploying a fixed commit, which resumes from the first
unapplied version.

## Close out

Report the deployed SHA, the migration state, the rollout and smoke results,
the `wake` messages you sent, and any handoffs, then your normal next-slice
closeout. Work that wants production then waits on the user, who merges it
into production. Once staging runs all your landed work, set `sdlc-agents
status … --target production` and open one merge hold for it:
`sdlc-agents status needs-user --because authority "Merge <sha> into
production"`. If you land more work before the user merges, set the target
back to `staging` and resolve that hold (`sdlc-agents status resolve
<hold-id>`) in the same step; reopen it, naming the new commit, after this
skill puts the new work on staging.
