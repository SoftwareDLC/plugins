# SoftwareDLC for Claude Code

**Beta.** SoftwareDLC is in Beta: skills, tools and the graph schema can still
change between versions.

SoftwareDLC keeps a graph of your software: the products, features and user
stories it serves, the components and code that build them, and the evidence
that links the two. People and AI agents work from the same graph, so it fits
however your team works, including an agentic SDLC (A-SDLC), where agents do
most of the work and people direct and approve it. This plugin brings that
graph into Claude Code:

- **Start a graph from your code.** The `local-graph-start` skill has Claude
  build a first graph from repositories you already have, on your machine,
  with no SoftwareDLC account. The graph lives in Git-ignored folders of one
  repository, with its history under that repository's `.git` folder, and
  nothing is committed to your repositories.
- **Draft customer guidance from your graph.** The `customer-graph-drafting`
  skill has Claude write customer graph entries for one journey of your
  local graph: what each feature, page, task and term means to your
  customers, in their words, leaving out how the product is built. Its check,
  `sdlc workspace customer validate`, refuses the internal names, file paths
  and copied text it can match; it cannot catch an internal detail put in
  other words, so you read each entry in the review packet Claude writes.
  Whether customers may see a word the check refuses is your decision.
  Approving and publishing entries for your customers' agents are not
  available yet.
- **Work on a bound repository.** The `sdlc-worktree` skill and its local MCP
  server let Claude inspect, edit, validate and compare the SDLC graph of a
  repository you have bound to a SoftwareDLC project, in an isolated AI
  worktree. Branch changes, commits, applying and merging stay in the
  SoftwareDLC app. A hosted project needs a SoftwareDLC account on the paid
  Platform plan ([pricing](https://www.softwaredlc.com/pricing)); a graph you
  started locally is sent to one with `sdlc remote`, as the
  [`@software-dlc/cli` README](https://www.npmjs.com/package/@software-dlc/cli#connect-a-local-graph-to-a-hosted-project)
  explains.
- **Read your SoftwareDLC projects.** The `softwaredlc-hosted` connector lists
  the organizations, projects and branches you can read and searches their
  graphs. Its one write is logging a support issue.
- **Support issues.** With the connector, the `support-issues` skill lists and
  reads Maintain support issues on projects where you are support staff, and
  logs new ones where you may also comment on the project.
- **Ask about SoftwareDLC.** The `softwaredlc-reference` skill answers
  questions about SoftwareDLC, how to use it, its architecture and its graph
  vocabulary, with no login.
- **Set up.** The `softwaredlc-setup` skill checks for Node.js and the `sdlc`
  command line, points you to Node.js if you need it, and gives you the
  commands to install or update the `sdlc` command line and to approve a
  repository's own copy, for you to run in your own terminal. Then it runs
  `sdlc start`, which reads the folder you want SoftwareDLC in and changes
  nothing, and walks you through the setup it recommends.
- **Run many agents on one machine.** The standing role skills let Claude
  keep several agents' work moving. With the SoftwareDLC coordination engine
  (`@software-dlc/agents`, its command `sdlc-agents`), `delivery-manager`
  oversees all agent work and tells you what changed, `merge-manager` lands
  other threads' work through a promotion queue in batches, and
  `backlog-steward` keeps task records and thread state honest; these three
  need the engine. `local-systems-manager` profiles your machine and says how
  many agent sessions fit, and `sdlc-manager` records how your team develops
  software and reports where work waits; both run without the engine and use
  it when it is installed.
- **Check your agents' work.** `verify-before-claiming` has Claude check fresh
  evidence before it says work passes or is done, and `diagnosing-failures`
  has it prove a failure's cause before it changes code. With the engine,
  `evaluate-change` reviews a change with reviewer agents and records their
  verified findings (`sdlc-agents evaluation`). The plugin ships 24 of them
  in Claude Code (`softwaredlc:change-reviewer`, `softwaredlc:finding-verifier`
  and others); a role your project defines under the same name is used
  instead, and a role neither provides is reported as left out. Some
  reviews need a role you define yourself, because the plugin does not ship
  it: `public_claims_reviewer` for a change to your public pages, READMEs,
  listings or docs (the `public-site` record in your workflow),
  `legal_flagger` for legal text, and `data_reviewer` for a database schema,
  among others. `triager` works the backlog of issues nobody owns, and
  `promote-staging` takes your turn in the staging queue; the engine deploys staging only from a repository that carries the
  engine itself, so with the installed engine the deploy stays your
  project's own.

## Install

```text
/plugin marketplace add SoftwareDLC/plugins
/plugin install softwaredlc@softwaredlc
```

The local skills need Node.js 22 or newer and the `sdlc` command line tool:

```bash
npm install -g @software-dlc/cli@latest
```

The plugin's launcher never installs or builds anything, and its skills ask
Claude to leave every install or update of SoftwareDLC's tools, and every
approval, to you. The one install a skill makes is `merge-manager`'s: it
installs your project's own dependencies, the way your project does, in the
worktree where it checks a batch. In a Git
repository on Node.js 22 or newer, until the tool is installed, the local
server stays connected with no tools, and its instructions ask Claude to tell
you the step to take. On an older Node.js, the server fails to start.

If a repository has its own installed copy of the tool, the local MCP server
runs it only after you approve that repository once, in your own terminal:

```bash
sdlc allow-mcp            # in the repository; --list and --revoke show and undo approvals
```

Until then it runs the copy on your `PATH`. Restart the Claude Code session
after approving.

Coordinating several agents in a repository, and the `delivery-manager`,
`merge-manager`, `backlog-steward`, `evaluate-change`, `triager` and
`promote-staging` skills, need the coordination engine
beside the `sdlc` command line. It also needs Python 3.9 or newer as
`python3`. Install it, then set the repository up, in your own terminal:

```bash
npm install -g @software-dlc/agents
sdlc-agents setup         # in the repository
```

`sdlc-agents setup` shows its whole plan and writes nothing until you
confirm. It then writes the engine's settings
(`sdlc-coordination/project.json`), a starter workflow your agents follow
and you can change (`sdlc-coordination/workflow.json`: agents plan, build,
test and land; you select between competing plans and approve accepting a
proposal, the commit and production), a managed SoftwareDLC rules section in
the repository's `AGENTS.md` (with an `@AGENTS.md` line in `CLAUDE.md`),
your agent providers' repository hooks and a Git pre-push guard, permission
rules for your agents (in `.claude/settings.json` and
`.codex/rules/sdlc-agents.rules`), and starts the local graph (add
`--no-local-graph` if your team plans somewhere else). It then prints how to
bring these files in, by a commit or a pull request.

## What the plugin runs, sends and stores

- **Runs on your machine.** The `sdlc-worktree` MCP server starts
  `scripts/start-worktree.mjs` with Node.js. The script finds the current Git
  repository's root (it runs `git`), then runs the `sdlc-worktree-mcp` program
  of `@software-dlc/cli`: the repository's own installed copy once you approved
  the repository, and otherwise the one on your `PATH`. For an approved
  repository it also loads that repository's `.env.local`. Skills ask Claude to
  run commands in your terminal, which you see and approve as usual: `sdlc`
  commands; `git` commands, read-only ones such as `git status`, and in
  `local-graph-start` a `git switch` back to the branch the graph is on; in
  `softwaredlc-setup`, the checks `node --version` and `command -v sdlc`, and,
  there and in `local-graph-start`, the read-only `sdlc start`; and,
  in `local-graph-start`, scripts Claude writes to read your code into the
  graph; and, in `customer-graph-drafting`, `sdlc workspace customer`
  commands and the entry files and review packet Claude writes in a
  scratch folder; and, in the standing role skills, `sdlc-agents` commands, the
  operating system and `git` checks they use to observe your machine and
  repository, read-only GitHub CLI (`gh`) queries and, where you connected
  them, your hosting provider's command line, which use your own sign-in to
  those services, `git worktree add` for the worktree `delivery-manager` and
  `merge-manager` work in, your project's dependency install in
  `merge-manager`'s batch worktree, and removal of a stale Git `index.lock`
  that `merge-manager` finds blocking a batch; and, in `evaluate-change`,
  `triager` and `promote-staging`, `sdlc-agents` commands, with
  `evaluate-change` starting reviewer agents in your session and running
  your project's tests only in a disposable worktree it adds with `git
  worktree add`, and `triager` reading `git log` for an issue's files, and the
  checks `verify-before-claiming` and `diagnosing-failures` ask for: your
  project's own tests and builds, a walk of your app in Claude's browser tool
  before it asks you to try something, and a `git stash` run against the old
  code when diagnosing a failure.
- **Sends to SoftwareDLC.** The `softwaredlc-hosted` connector is on by
  default and connects to `https://www.softwaredlc.com/api/mcp`. Until you sign
  in with `/mcp`, the service answers only with a sign-in request. Once you sign
  in, the connector sends your sign-in token, the plugin's version, and the tool
  calls you make: searches, the organization, project, branch and documents you
  pick, and the text of a support issue you log. SoftwareDLC records your tool
  use as described in its Privacy Policy. The local server sends
  graph changes to the SoftwareDLC service only for a repository you have bound
  to a SoftwareDLC project, with that binding's credential. A local graph made
  with `local-graph-start` sends nothing, and neither do the customer entries
  `customer-graph-drafting` writes into it.
- **Stores on your machine.** Graph files in the repository's Git-ignored
  SoftwareDLC folders (`sdlc/` and `.sdlc/`), the local graph's history in
  `.git/sdlc/`, two lines that `local-graph-start` adds to `.git/info/exclude`
  to keep those folders out of Git, and your repository approvals in
  `~/.config/softwaredlc/mcp-approvals.json` (or under `$XDG_CONFIG_HOME`).
  The standing role skills, `triager` and `promote-staging` add their logs, reports and profiles under the
  repository's Git-ignored `.sdlc/` (`.sdlc/reports/<role>/`,
  `.sdlc/lifecycle-profile.md`), listing `/.sdlc/` in `.git/info/exclude`,
  and `local-systems-manager` writes `~/.sdlc/machine-profile.md`. The
  engine keeps its coordination records under the repository's `.git`
  folder and in the Git-ignored `.agent-tasks/` of each worktree, and
  `evaluate-change`'s runs and findings under the repository's
  `.agent-evaluation/`.

To use only the local tools, turn `softwaredlc-hosted` off in `/mcp`.

## Privacy, terms and support

- Privacy Policy: https://www.softwaredlc.com/privacy-policy
- Terms of Service: https://www.softwaredlc.com/terms
- Support: support@softwaredlc.com
- Issues at https://github.com/SoftwareDLC/plugins/issues are public. Do not
  post personal data, secrets, or account details there. For private matters,
  email support@softwaredlc.com.

## License

The plugin is licensed under the Functional Source License, Version 1.1, with
Apache 2.0 as the future license (FSL-1.1-ALv2); see `LICENSE`.
