<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# How to use SoftwareDLC

Reference ID: `how-to-use` · Version: 2026-12-03 · Topics: workflow, overview

Three ways to start and reach a first reviewed change: in the hosted app, on your own machine with the sdlc command line, and with your AI agent; how to coordinate several agents in one repository; and what to do when a step is refused.

## Three ways in, one graph model

Section ID: `three-ways` (overview)

Start where you work. Choose one to go to its steps.
One graph model: Your system as nodes and relationships in all three
In the hosted app: Shared projects, reviews and merges in the browser
On your own machine: A local graph of your code, with no account
With your AI agent: It proposes changes, and you review them

## Choose a path

Section ID: `choose-a-path` (overview)

There are three ways to use SoftwareDLC, and they share one graph model: in the hosted app, on your own machine with the sdlc command line, and through your AI agent.
The hosted app is for teams: shared projects, branches, pull requests and reviews in the browser. It needs a SoftwareDLC account.
The sdlc command line keeps a graph of your code on your machine: its files in folders Git ignores and its history under your repository’s `.git` folder. It needs no account, and its local graph commands send nothing over the network; only its hosted commands, such as sign-in and sync with a hosted project, do.
Your AI agent can work in either. On your machine it edits the local graph, and you review its changes with `sdlc workspace diff`. In the hosted app its changes arrive as a proposal that people review and accept.
When several agents work in one repository at once, SoftwareDLC’s coordination engine coordinates them on your machine; see Coordinate several agents on your machine below.

## In the hosted app

Section ID: `hosted-app` (workflow)

1. Sign up at /signup, or sign in at /signin. If someone invited you, open the invitation from /invites.
2. Create or join an organization. Hosted projects need the organization’s Platform subscription; see /pricing.
3. Your Dashboard (/dashboard) lists your organizations. Open one and create a project there, or open a project you were given access to.
4. Model your system in the graph editor: the products, features and stories it serves, its architecture, APIs, data and screens, connected by typed relationships.
5. Work on a branch: create one for a change, make your edits, and commit them. The built-in AI assistant can answer questions and draft edits on the branch for you to review; it spends AI credits, which the organization buys separately from Platform.
6. Compare the branch with its base, open a pull request, get it approved, and merge it. The pull request keeps the reasoning behind the change.
Your first change (/docs/first-change) walks through each click, from the invitation to the merge.

## On your own machine with the sdlc command line

Section ID: `local-cli` (workflow)

1. Install Node.js 22 or newer, then install the sdlc command line in your own terminal. No SoftwareDLC account is needed.
   ```
   npm install -g @software-dlc/cli@latest
   ```
2. In your repository, add these two lines to `.git/info/exclude` so Git ignores the graph folders:
   ```
   /sdlc/
   /.sdlc/
   ```
   Then start an empty local graph. Nothing tracked in your repository changes.
   ```
   sdlc workspace init
   ```
3. Have your AI agent model the system from your code. In Claude Code, add the SoftwareDLC plugin with these two commands, one at a time:
   ```
   /plugin marketplace add SoftwareDLC/plugins
   ```
   ```
   /plugin install softwaredlc@softwaredlc
   ```
   Then ask it to start a local graph from your code. Its `local-graph-start` skill reads the code and writes the graph with `sdlc` commands, and it leaves every install to you.
4. Read the graph: `sdlc workspace find <words>` searches it, and `sdlc workspace show <id>` prints one entity with its relationships and the source files it cites.
5. Review a change before you keep it: `sdlc workspace diff` lists the edits since the last commit, `sdlc workspace validate` checks them, and `sdlc workspace commit --message "<what changed>"` records them in the local graph’s history.
`sdlc --help` lists the local commands first, and `sdlc workspace --help` lists the workspace subcommands.

## Coordinate several agents on your machine

Section ID: `several-agents` (workflow)

When several coding agents work in one repository at once, SoftwareDLC’s coordination engine, the `@software-dlc/agents` package (in Beta, like SoftwareDLC), coordinates them. It records what each agent’s thread is doing and waiting on, tells a thread when another is changing the same files, lands their work on your integration branch one at a time through a queue, and runs heavy checks one at a time. It runs on your machine and needs no SoftwareDLC account.
1. Install Node.js 22 or newer and Python 3.9 or newer as `python3`, then both packages in your own terminal:
   ```
   npm install -g @software-dlc/cli @software-dlc/agents
   ```
2. At the top of your repository, run setup yourself:
   ```
   sdlc-agents setup
   ```
   It shows what it would do and writes nothing until you confirm. It writes the settings in `sdlc-coordination/project.json` and a starter workflow in `sdlc-coordination/workflow.json` (agents plan, build, test and land; you select between competing plans and approve accepting a proposal, the commit and production; change it as you like), adds the agents’ workflow rules to `AGENTS.md`, registers the agent tools’ hooks, and starts the local graph (add `--no-local-graph` if your team plans somewhere else). Your agents then follow those rules themselves, such as claiming the files a task changes before changing them.
3. Commit the files setup lists, or bring them in by pull request, as it prints: new worktrees read the committed copy.
4. Give each agent’s thread its own branch, in its own worktree beside the main checkout, such as:
   ```
   git worktree add -b fix-login ../.sdlc-worktrees/fix-login
   ```
   Inside Claude Code or Codex the engine knows which thread runs a command; anywhere else, name the thread first, such as:
   ```
   export SDLC_AGENT_THREAD=me:login
   ```
   The engine then takes that terminal for an agent’s, so clear the name before you push from it yourself:
   ```
   unset SDLC_AGENT_THREAD
   ```
5. See who is doing what: `sdlc-agents status show --all` lists the recent threads and every open hold, and `sdlc-agents conflicts` checks whether your work overlaps anyone’s.
6. Each thread lands its finished work through the queue: `sdlc-agents promote join main --check "<your tests>"`, then `sdlc-agents promote land --note "<what changed>"` when its turn comes. `main` names the queue, whatever your integration branch is called. Pushing the integration branch to your remote stays yours.
`sdlc-agents --help` lists every command, and the `@software-dlc/agents` package’s README on npm walks through setup, the agents’ daily loop and `sdlc-agents uninstall`.

## With your AI agent

Section ID: `ai-agents` (workflow)

1. Connect your agent to SoftwareDLC’s hosted MCP connector and sign in. Connect your AI agent, below, has its address and the steps for Claude Code, Claude on the web and Codex.
2. Ask about SoftwareDLC: the connector’s `search_sdlc_reference` and `fetch_sdlc_reference` tools read these docs and need no project. The plugin’s `softwaredlc-reference` skill carries the same text and needs no sign-in at all.
3. Ask about your projects: once you sign in, `list_targets` lists the organizations, projects and branches you can read, and `search_branch` searches the branch you pick.
4. Propose a change for review: on a repository bound to a SoftwareDLC project, the plugin’s `sdlc-worktree` skill lets your agent edit, validate and compare the graph in an isolated SDLC worktree. Applying, committing and merging the change stay with people.
The Developers reference at /developers lists the exact API and MCP contracts, scopes and limits. It needs you to sign in.
The public graph schema vocabulary (/docs/public-graph-schema) lists every public node type and relationship type, with the pairs each relationship allows.

## Connect your AI agent

Section ID: `connect-agent` (definitions)

SoftwareDLC’s hosted MCP connector has one address for every agent:
```
https://www.softwaredlc.com/api/mcp?auth=required
```
Its `?auth=required` part makes your agent ask you to sign in with your SoftwareDLC account. Without it, your agent may connect without signing in, and then the connector answers only questions about SoftwareDLC itself.
Claude Code: the SoftwareDLC plugin includes the connector, so you do not add the address. Install the plugin with these two commands, one at a time:
```
/plugin marketplace add SoftwareDLC/plugins
```
```
/plugin install softwaredlc@softwaredlc
```
Then open the list of connectors with this command, choose the SoftwareDLC one and sign in:
```
/mcp
```
Claude on the web: under Customize, open Connectors, add a custom connector with the address above, then connect it and sign in. On a Team or Enterprise plan, an owner first adds it for everyone under Organization settings, in Connectors.
Codex: update Codex to its latest version, since some older ones are refused. Then add the connector in your terminal and sign in:
```
codex mcp add softwaredlc --url "https://www.softwaredlc.com/api/mcp?auth=required"
```
```
codex mcp login softwaredlc
```
Another agent: add the address above as a remote MCP server that signs in with OAuth. SoftwareDLC approves each app that connects, so one it has not approved yet is refused when you sign in; see If a step is refused below.

## If a step is refused

Section ID: `if-refused` (boundaries)

No account: the hosted steps need a SoftwareDLC account; sign up at /signup. The sdlc command line on your own machine needs none.
No access to a project, or only read access: project permissions decide who may read, comment, write, manage or administer a project, and a seat alone grants none. Ask an owner or admin of the organization for the access you need. Approving and closing a pull request need write access. Merging with Fast-Forward needs write access too, or manage if the branch’s rules ask for it; Merge Commit always needs manage access.
An invitation that says “This invitation was sent before your account existed, so it cannot be accepted yet”: the organization cannot send that address a new invitation or reissue this one yet. Ask an owner or admin of the organization to email support@softwaredlc.com, naming the organization and your account’s email address.
“The merge took too long and was stopped, so nothing was merged.”: the merge reached its time limit, which a very large change can do, and nothing changed on main. Try again, and if it keeps happening, email support@softwaredlc.com.
“Nothing was merged: the pull request comparison is not ready yet”: the comparison is still loading. Wait for it to finish, then merge again.
“Nothing was changed. Uncommitted changes on … conflict with new commits from …”: a fast-forward could not keep the branch’s uncommitted changes, yours or a teammate’s, beside the new commits, so it stopped and names what is in the way. Follow the step the message ends with: usually, commit the changes, then merge with a pull request; one that is already open must then be prepared and approved again, and reset first if Prepare asks for it. Uncommitted changes that do not conflict are kept.
The organization’s billing lock: when its subscription needs attention, the app’s navigation offers only the billing pages until an owner or admin of the organization settles it.
“This app is not approved for SoftwareDLC”: the agent you are connecting is not one SoftwareDLC has approved yet. Connect with Claude Code, Claude on the web or an up-to-date Codex instead, or email support@softwaredlc.com to ask for yours.
`sdlc workspace init` says `sdlc/` is not ignored by Git: add these two lines to `.git/info/exclude`, then run it again.
```
/sdlc/
/.sdlc/
```
A local commit is refused while your repository is on a different Git branch from the one the graph started on: switch back to that branch.
For help, email support@softwaredlc.com. Never post personal data, secrets or account details in a public issue.
