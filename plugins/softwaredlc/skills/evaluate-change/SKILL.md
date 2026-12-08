---
name: evaluate-change
description: Coordinate evidence-backed evaluation of an immutable repository checkpoint, through the SoftwareDLC coordination engine (`sdlc-agents`), using the project's evaluation roles and shared scenario artifacts. Use for post-implementation review, producer-runner evaluation, regression runs, test-gap analysis, customer simulation, stateful or performance testing, maintainability or security audits, design-system or UX reviews, and independent verification of material findings.
---

# Evaluate Change

Evaluate one exact checkpoint without allowing evaluator work to drift into
parallel product implementation.

The run store is the SoftwareDLC coordination engine's, the `sdlc-agents`
command of the `@software-dlc/agents` package; it keeps evaluation state in
`.agent-evaluation/` in the project. Check it with `command -v sdlc-agents`.
Without it, tell the user the evaluation needs `@software-dlc/agents` installed
(`npm install -g @software-dlc/agents`, then `sdlc-agents setup` in the
repository), and stop. Never install anything yourself. If `sdlc-agents`
answers that the repository carries its own coordination engine, use the
repository's own copy of this skill (the same name, without the plugin's
prefix) instead.

Evaluators are evaluation roles, named by role ID (`change_reviewer`,
`finding_verifier`, `regression_runner`, …). A project may define its own;
in Claude Code this plugin also ships the general ones, and a project's role
of the same name comes first. Codex reads custom agents only from a project's
`.codex/agents`, where `sdlc-agents setup` writes the same general roles. A
role neither provides is not run: report it as an omission.

In Claude Code:

- The main session is the coordinator. Never delegate preparation, catalog
  lookup, ingestion, verification routing, or finalization to a subagent.
- Role IDs keep their underscore spelling in `--roles`, `--agent`, finding
  records, and reports. Delegate with the Agent tool to the subagent with the
  hyphenated name: the project's own (`regression-runner`) when it has one,
  otherwise this plugin's, which carries the plugin's prefix
  (`softwaredlc:regression-runner`).
- Run at most three evaluators at once. Launch independent read-only lanes in
  one message; keep stateful runtime lanes serialized.
- A lane's result arrives as the subagent's hand-back message. A lane is
  pending until its hand-back arrives or its notification reports failure.
  Never predict or summarize a pending lane; record a failed, stopped, or
  refused lane as evidence.
- When a producer returns an artifact for a waiting runner, resume that runner
  with SendMessage and the artifact ID, version, and content hash rather than
  starting a fresh one.
- Claude Code has no per-agent sandbox. Start a role with write tools only with
  an explicit isolated worktree and run directory in its prompt. Do not use the
  Agent tool's `isolation: "worktree"` for evaluation lanes: it does not branch
  from the prepared checkpoint. Create the disposable worktree yourself and
  verify its `HEAD` and dirty digest first.
- Never downgrade the model a role names.
- Write candidate finding JSON to the scratchpad or the allocated run
  directory, never into the project's agent configuration folders.
- Subagent reports are not shown to the user; the final report relays every
  result.

## Prepare the run

1. Run `sdlc-agents evaluation prepare --roles <comma-separated-roles>` from
   the source repository root. Add `--risk-tags <comma-separated-tags>` when
   known.
2. Record the returned run ID, checkpoint ID, source `HEAD`, ref, dirty digest,
   state directory, and run directory.
3. If the source changes after preparation, treat the cohort as evidence for
   the recorded checkpoint only. Never silently update its identity.
4. Read [lane-routing.md](references/lane-routing.md) to select roles.
5. Read [isolation.md](references/isolation.md) before starting any command,
   browser, database, provider, or stateful lane.
6. Read [scenario-commons.md](references/scenario-commons.md) when a lane
   synthesizes, requests, reuses, or executes a scenario artifact.

## Acquire scenario inputs

- Treat most evaluation lanes as producer-runner role families. A producer
  creates or extends immutable inputs; a runner executes one selected input.
- Search for existing artifacts before delegating synthesis. Until catalog
  commands exist, perform an explicit read-only inventory and report that
  lookup as manual.
- On a genuine miss, route a typed request through the coordinator. Do not let
  runners independently recreate customer, product, lifecycle, graph,
  operation, workload, or expected-delta context.
- Use the producer the lane-routing table names. Producers return candidate
  artifacts to the coordinator; they never write catalog state, ingest
  findings, execute their own case, or verify their own expectation.
- Give runners stable artifact IDs and versions. Never silently replace an
  artifact while a run is active.
- Keep producer, runner, and verifier conclusions distinct. A producer cannot
  promote its own theorized expectation to a blocking result.

## Delegate bounded lanes

- Give every evaluator the run ID, checkpoint ID, exact source path, allocated
  run directory, scope, questions, required output shape, and relevant scenario
  artifact IDs.
- Use read-only agents for judgment and inspection.
- Start a workspace-write evaluator only in an explicitly isolated disposable
  worktree. If the prompt does not name that worktree and its ready environment,
  do not start the lane.
- Do not let evaluators edit the source worktree, shared tests, `.sdlc*`,
  environment state, branch state, commits, or pull requests.
- Keep runtime-mutating lanes serialized until the project proves each lane
  gets its own browser sessions, auth, and storage.
- A lane that uses pages by hand (`ux_reviewer`, `customer_simulator`, and
  any runner whose case needs a browser) uses only an agent browser: name in
  its prompt the project's own headless browser MCP server, one that keeps no
  saved sign-in and cannot reach production. Without one, run only the lanes
  the project's own browser test commands cover, and report the others as
  omissions; never hand a lane the user's own browser.
- Wait for requested evaluators and preserve failures or interruptions as
  evidence.

## Record and verify findings

1. Require candidate findings to follow
   [finding-schema.md](references/finding-schema.md).
2. Save one candidate object to a temporary JSON file, then run:

   ```text
   sdlc-agents evaluation ingest --run-id <run-id> --agent <agent> --finding-file <path>
   ```

   Use the returned `finding_id` for verification; the canonical record lists
   evaluator identifiers under `candidate_ids`.

3. Send material, disputed, security, and blocking findings to
   `finding_verifier`. Give it the canonical `finding_id` and raw evidence and
   reproduction data, not only the originating conclusion. The verifier returns
   a verdict; the coordinator records it:

   ```text
   sdlc-agents evaluation verify --run-id <run-id> --finding-id <finding-id> --agent finding_verifier --verdict <verified|rejected|duplicate|inconclusive|predates_change> --note <evidence-backed-note> [--evidence-paths <path,path>]
   ```

   For a finding of `critical` or `high` severity, a security finding, or one
   that blocks or is disputed, start two or three verifiers in parallel
   instead of one, each with its own lens: `reproduction`, `source`, and
   `baseline` (the last whenever the finding may predate the change). Give
   each the same raw evidence and none of the others' votes, and record each
   vote with `--lens <lens>`, adding `--decisive-line <path>:<line>` for a
   `verified` or `predates_change` vote, which `verify` refuses without one.
   The engine counts the votes: a finding is `verified` only when a majority
   of at least two lenses say it is real, ties are `rejected`, and a real
   finding the majority does not pin on the change is `preexisting`. Report
   the counted status, never one lens's opinion.

   Evaluators never run `ingest`, `verify`, or `finalize` themselves.

4. Distinguish product failures from preexisting defects, test defects, flakes,
   and environmental failures. A `preexisting` finding does not block the
   change; file it (`sdlc-agents issue file --from-finding <run-id>
<finding-id>`) or hand it to its owner.
5. Rerun required blocking lanes when the source checkpoint changes.

## Finalize

Run one terminal command:

```text
sdlc-agents evaluation finalize --run-id <run-id> --outcome complete
sdlc-agents evaluation finalize --run-id <run-id> --outcome failed
sdlc-agents evaluation finalize --run-id <run-id> --outcome interrupted
```

Report the checkpoint, selected lanes, verified findings, rejected or duplicate
findings, reused and synthesized artifact IDs, requests, commands, omissions
(roles neither the project nor the plugin provides among them), environment limitations, and whether the
current source still matches the evaluated checkpoint.

Close the evaluation slice with one explicit `Next slice` state: `Required`,
`Recommended`, `Blocked`, or `None`. Name the single bounded follow-on and its
intended evidence outcome, or name the decision or condition that blocks it.
`Required` means the requested evaluation or readiness evidence remains
incomplete; `Recommended` is an optional best next increment. Do not return an
unranked lane or finding backlog as the next slice.

Promote accepted knowledge through the owning test, implementation backlog,
product spec, or supported SDLC proposal workflow. Never write accepted product
knowledge directly into an SDLC sidecar.
