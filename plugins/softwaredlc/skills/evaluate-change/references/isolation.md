# Evaluation Isolation

## Read-only lanes

Read-only source inspection may share one immutable checkpoint. Do not run a
command merely because its agent sandbox is read-only; commands can still
mutate external services.

A read-only lane over a dirty checkpoint reads the live source worktree, not a
snapshot, so concurrent edits can move the source away from the recorded
digest. When a lane's conclusion must not depend on concurrent edits, give it
an exact checkpoint worktree as for writable lanes.

A read-only role writes nowhere, including scratch or temporary copies of the
repository. When a claim needs a command that writes, even into a copy, stop
and request an isolated `regression_runner` lane.

## Writable lanes

Require all of the following before running tests, browsers, benchmarks,
generators, or stateful sequences:

- An exact checkpoint worktree separate from the source worktree.
- An allocated run directory outside `.sdlc*`, `sdlc`, environment state, and
  the project's agent configuration folders.
- A ready isolated environment for integration-bearing work, confirmed by the
  project's own environment check.
- Unique ports, output directories, temporary directories, and fixture IDs.
- Cleanup limited to resources created by the run.

Fail closed if any prerequisite is missing. Never fall back to the developer's
shared local database or other user-owned state. The one exception is a Journey
review, where the project allows it: `ux_reviewer` may use that database inside
organizations made for the review, and opens no other. That lane needs no
checkpoint worktree or isolated environment: it walks the server already
running the reviewed commit, and the only files it writes are its screenshots.
Never reset, drop, replace, or recreate the database.

Until the project proves independent application hostnames, browser and auth
sessions, storage, and callbacks per lane, run only one stateful runtime lane
at a time.

## Checkpoint currency

A completed run applies only to its manifest checkpoint. If the source changes,
retain the old evidence and prepare a new run or rerun the required lanes before
claiming readiness.

Before finalizing, run `sdlc-agents evaluation status --run-id <run-id>`. When
`checkpoint_is_current` is false, report the old and new checkpoint IDs and
whether any path changed during the run falls inside an evaluated lane's
scope. Drift outside every lane's scope keeps the findings applicable to that
scope, but the run still certifies only its recorded checkpoint.
