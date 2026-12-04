---
name: softwaredlc-setup
description: Help the user set SoftwareDLC up on their machine, starting with the SoftwareDLC command line, sdlc, which the plugin's local skills and its local sdlc-worktree server need, then running sdlc start to recommend a setup for the folder they are in. Use when the user asks to set up, get started with, or try SoftwareDLC here, when sdlc is missing or too old, when the sdlc-worktree server offers no tools in a Git repository and its instructions ask the user to install sdlc, approve a repository, or rebuild or revoke an approved install, or when the user asks how to install, update, or approve SoftwareDLC on their machine. Not for hosted sign-in alone (the softwaredlc-hosted connector) or public questions about SoftwareDLC (softwaredlc-reference).
---

# Set SoftwareDLC up

The local skills (`local-graph-start`, `sdlc-worktree`) and the plugin's local
`sdlc-worktree` server need one thing on the user's machine: the `sdlc`
command line of the `@software-dlc/cli` package, on Node.js 22 or newer.
Once it is there, `sdlc start` looks at the folder the user wants
SoftwareDLC in and recommends a setup (step 5).

You may run the read-only checks below yourself. Every step that installs,
approves, or revokes is the user's: tell them the exact command, let them run
it in their own terminal, and wait for them to say it is done. Never run those
steps for them, and never install the package into one of their repositories.

## 1. Check what is there

Run these and read the results:

- `node --version`: Node.js 22 or newer is needed. If it is older or missing,
  tell the user to install a current Node.js from nodejs.org or their usual
  package manager, then come back.
- `command -v sdlc`, then `sdlc --version`: whether the command line is
  installed, and which version.

## 2. Install or update it

If `sdlc` is missing, or older than the skill the user wants to use says it
needs, give the user this command to run in their own terminal. To set
SoftwareDLC up in a folder (step 5), the floor is 0.216.0, the first version
with `sdlc start`:

```bash
npm install -g @software-dlc/cli@latest
```

It installs into npm's global folder, outside every repository. On some
systems that folder is shared by every user and the install needs
administrator rights; that choice is the user's.
When they say it finished, run `sdlc --version` again to confirm.

## 3. A repository's own install

Some repositories install `@software-dlc/cli` themselves. The plugin's local
server runs a repository's own install only after the user approves that
repository once, and otherwise runs the global install from step 2. If the
user wants the repository's own install, give them this command to run in
their own terminal, inside that repository:

```bash
sdlc allow-mcp
```

It asks them to type the folder's name. Before they do, tell them what the
approval allows: at every session start, the plugin runs whatever that
repository's own install then holds and loads the repository's `.env.local`,
until they revoke it. `sdlc allow-mcp --list` shows their approvals and
`sdlc allow-mcp --revoke` removes this repository's.

An approved repository whose own install has no usable `sdlc-worktree-mcp`
program leaves the server with no tools; one whose program fails to load
shows a failed server. Either way the user rebuilds that install, or revokes
the approval so the global install runs.

## 4. Restart

The local server starts with the session. After an install, an update, an
approval, or a revoke, tell the user to restart the session; the new session
picks up the change.

## 5. Recommend a setup with `sdlc start`

When the user wants SoftwareDLC set up in a folder (getting started, trying
it, mapping their code), run `sdlc start --path <folder>` once `sdlc
--version` shows 0.216.0 or newer. It is read-only: it writes nothing, needs
no account and no network, and prints one JSON answer. With an older `sdlc`,
ask the user to update it first (step 2); if they decline, go on with
`local-graph-start`, which then checks the folder by hand.

Read `recommended` (its `setup`, `why`, and `steps`) and tell the user what
it recommends and why, with the `others` they could pick instead (each with
its `when`). Go on with the setup they choose: the recommended one, whose
steps the answer lists, unless they pick another. Each step says who runs it:

- `run_by: user`: give the user the step's `command` (run in its `cwd`) or
  its words, and wait for them to say it is done. Installs, sign-in, and
  anything that changes their repositories this way are theirs.
- `run_by: assistant`: a step you may take, within the skill named below.
- Skip the plugin-install steps (`/plugin marketplace add` and `/plugin
  install`): you are running inside the plugin, so it is already installed.
  Skip as well the step that has the user `say` a request to map the code:
  once they agree to the setup, you continue in `local-graph-start` yourself.

When `recommended` has `repair: true`, Git cannot open a checkout there.
Relay its repair steps to the user, then run `sdlc start` again once they say
it is done, and do nothing else until the new answer has no `repair`.

Then continue by the chosen setup:

- `map_repository`, `folder`, or `existing_graph`: continue in the
  `local-graph-start` skill with the folder the user named, which reads this
  answer's checks and agrees the scope with them. When the answer is for
  one checkout beneath that folder, its `folder.repositories` lists every
  repository in the folder, which are still theirs to include; an older
  `sdlc` gives no `folder`, and `local-graph-start` then lists the folder
  by hand.
- `quick_try`: an empty graph that the user adds nodes to by hand, not a
  map of their code. When it is the recommendation, follow its steps in
  order: ask the user before the step that adds the Git excludes, then run
  `sdlc workspace init`, write the nodes and edges they describe, and record
  them as the steps say. When they picked it from `others`, take the same
  steps from the "Quick try" section of the `@software-dlc/cli` README. If they want their code mapped instead, continue in
  `local-graph-start`.
- `make_repository`: the folder has no repository with a commit yet. Relay
  its steps (confirm the folder, `git init`, a first commit) to the user,
  then run `sdlc start` again.
- `read_hosted`: the user signs in to the hosted connector with `/mcp`.

Pass on `notes` (code that cannot be cited, declared types, ignore rules, a
leftover `sdlc/` folder) and `customizations`, whose defaults stand unless
the user picks otherwise.
