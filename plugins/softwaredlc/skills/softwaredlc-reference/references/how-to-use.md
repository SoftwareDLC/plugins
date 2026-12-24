<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# How to use SoftwareDLC

Reference ID: `how-to-use` · Version: 2026-12-03 · Topics: workflow, overview

Three ways to start and reach a first reviewed change: in the hosted app, with a click-by-click first change from invitation to merge, on your own machine with the sdlc command line, and with your AI agent; how to coordinate several agents in one repository; and what to do when a step is refused.

## Choose a path

Section ID: `choose-a-path` (overview)

There are three ways to use SoftwareDLC, and they share one graph model: in the hosted app, on your own machine with the sdlc command line, and through your AI agent.
The hosted app is for teams: shared projects, branches, pull requests and reviews in the browser. It needs a SoftwareDLC account.
The sdlc command line keeps a graph of your code on your machine: its files in folders Git ignores and its history under your repository’s .git folder. It needs no account, and its local graph commands send nothing over the network; only its hosted commands, such as sign-in and sync with a hosted project, do.
Your AI agent can work in either. On your machine it edits the local graph, and you review its changes with sdlc workspace diff. In the hosted app its changes arrive as a proposal that people review and accept.
When several agents work in one repository at once, SoftwareDLC’s coordination engine coordinates them on your machine; see Coordinate several agents on your machine below.

## In the hosted app

Section ID: `hosted-app` (workflow)

1. Sign up at /signup, or sign in at /signin. If someone invited you, open the invitation from /invites.
2. Create or join an organization. Hosted projects need the organization’s Platform subscription; see /pricing.
3. Your Dashboard (/dashboard) lists your organizations. Open one and create a project there, or open a project you were given access to.
4. Model your system in the graph editor: the products, features and stories it serves, its architecture, APIs, data and screens, connected by typed relationships.
5. Work on a branch: create one for a change, make your edits, and commit them. The built-in AI assistant can answer questions and draft edits on the branch for you to review; it spends AI credits, which the organization buys separately from Platform.
6. Compare the branch with its base, open a pull request, get it approved, and merge it. The pull request keeps the reasoning behind the change. The next sections, Your first change, walk through each click.

## Your first change: 1. Join the organization

Section ID: `first-change` (workflow)

Steps 1 to 6 take one small change through the hosted app: join an organization, create a branch, change the graph, open a pull request, have it approved, and merge it into main. Steps 2 to 6 need write access to the project, and merging with Merge Commit in step 6 needs manage access. An owner or admin of the organization grants both; a seat alone grants neither. Someone else with write access reviews and approves your pull request in step 5. If a step is refused, see the last section of this page.
Before anyone invites you, create your SoftwareDLC account at /signup and confirm its email address. An invitation sent to an address that has no account yet cannot be accepted, even after you sign up.
1. Open the invitation email and follow its link, “Sign in to review the invitation before accepting it”. After you sign in it opens your Invites page (/invites).
2. Find the organization’s row and choose Accept. The “Accept invitation?” dialog shows the organization and project permissions you are offered; choose Accept again.
3. Open your Dashboard (/dashboard) and then the organization. Its Projects page lists the projects you can open.

## Your first change: 2. Create a branch

Section ID: `first-change-branch` (workflow)

1. Open the project. The graph editor opens on main.
2. In the editor’s toolbar, open the Target Branch selector and type a short name for your change, such as add-checkout-story. Choose the row Create Target Branch "add-checkout-story".
3. The editor opens your new branch. A branch starts from the branch you have open, so create it while main is open.

## Your first change: 3. Make one small change

Section ID: `first-change-edit` (workflow)

1. Select a node in the graph. Its panel shows the node’s name and its Description; add a sentence to the description. Or add a node from the Insert menu, such as Insert, then User Story.
2. Save your edits with File, then Save (⌘S).
3. Commit them: choose the Commit changes button in the toolbar, or File, then Commit. In “Create Commit”, write a Message that says what changed and why, and choose Create. Review shows the change before you commit it.

## Your first change: 4. Open a pull request

Section ID: `first-change-pull-request` (workflow)

1. In the toolbar, set Target Branch to main and Source Branch to your branch.
2. Choose the Create pull request button in the toolbar, or Git, then Create Pull Request.
3. The “Create Pull Request” dialog reads From your branch into main. Give it a Title and choose Create Pull Request.

## Your first change: 5. Review and approve

Section ID: `first-change-review` (workflow)

1. The reviewer opens the project’s Pull Requests tab and then the pull request. It opens in the editor, compared with main, with the pull request panel beside the graph.
2. If the panel offers Prepare, the reviewer chooses it: it saves the automatic decisions for this comparison. Any conflicting node or relationship must be resolved before approval.
3. The reviewer chooses Approve. The panel counts approvals against those required, such as Approvals: 1/1; the project’s branch rules set how many approvals a merge needs.
An approval holds for this exact comparison. A new commit to either branch makes it stale, and the pull request must be approved again.

## Your first change: 6. Merge into main

Section ID: `first-change-merge` (workflow)

1. In the pull request panel choose Merge, or Git, then Merge Pull Request.
2. In “Merge Pull Request”, choose Fast-Forward to keep a linear history, or Merge Commit to record an explicit merge commit. Fast-Forward is offered only when the pull request can fast-forward main. Choosing either merges at once.
3. The panel shows Merged. Open main to see your change.

## On your own machine with the sdlc command line

Section ID: `local-cli` (workflow)

1. Install Node.js 22 or newer, then the sdlc command line in your own terminal: npm install -g @software-dlc/cli@latest. No SoftwareDLC account is needed.
2. In your repository, add the two lines /sdlc/ and /.sdlc/ to .git/info/exclude so Git ignores the graph folders, then run sdlc workspace init. It starts an empty local graph, and nothing tracked in your repository changes.
3. Have your AI agent model the system from your code. In Claude Code, add the SoftwareDLC plugin (/plugin marketplace add SoftwareDLC/plugins, then /plugin install softwaredlc@softwaredlc) and ask it to start a local graph from your code: its local-graph-start skill reads the code and writes the graph with sdlc commands, and it leaves every install to you.
4. Read the graph: sdlc workspace find <words> searches it, and sdlc workspace show <id> prints one entity with its relationships and the source files it cites.
5. Review a change before you keep it: sdlc workspace diff lists the edits since the last commit, sdlc workspace validate checks them, and sdlc workspace commit --message "<what changed>" records them in the local graph’s history.
sdlc --help lists the local commands first, and sdlc workspace --help lists the workspace subcommands.

## Coordinate several agents on your machine

Section ID: `several-agents` (workflow)

When several coding agents work in one repository at once, SoftwareDLC’s coordination engine, the @software-dlc/agents package (in Beta, like SoftwareDLC), coordinates them. It records what each agent’s thread is doing and waiting on, tells a thread when another is changing the same files, lands their work on your integration branch one at a time through a queue, and runs heavy checks one at a time. It runs on your machine and needs no SoftwareDLC account.
1. Install Node.js 22 or newer and Python 3.9 or newer as python3, then both packages in your own terminal: npm install -g @software-dlc/cli @software-dlc/agents.
2. At the top of your repository, run sdlc-agents setup yourself. It shows what it would do and writes nothing until you confirm. It writes the settings in sdlc-coordination/project.json and a starter workflow in sdlc-coordination/workflow.json (agents plan, build, test and land; you select between competing plans and approve accepting a proposal, the commit and production; change it as you like), adds the agents’ workflow rules to AGENTS.md, registers the agent tools’ hooks, and starts the local graph (add --no-local-graph if your team plans somewhere else). Your agents then follow those rules themselves, such as claiming the files a task changes before changing them.
3. Commit the files setup lists, or bring them in by pull request, as it prints: new worktrees read the committed copy.
4. Give each agent’s thread its own branch, in its own worktree beside the main checkout, such as git worktree add -b fix-login ../.sdlc-worktrees/fix-login. Inside Claude Code or Codex the engine knows which thread runs a command; anywhere else, name the thread first, such as export SDLC_AGENT_THREAD=me:login.
5. See who is doing what: sdlc-agents status show --all lists the recent threads and every open hold, and sdlc-agents conflicts checks whether your work overlaps anyone’s.
6. Each thread lands its finished work through the queue: sdlc-agents promote join main --check "<your tests>", then sdlc-agents promote land --note "<what changed>" when its turn comes. main names the queue, whatever your integration branch is called. Pushing the integration branch to your remote stays yours.
sdlc-agents --help lists every command, and the @software-dlc/agents package’s README on npm walks through setup, the agents’ daily loop and sdlc-agents uninstall.

## With your AI agent

Section ID: `ai-agents` (workflow)

1. Connect your agent to SoftwareDLC’s hosted MCP connector. In Claude Code the SoftwareDLC plugin includes it, and you sign in with /mcp before it answers any tool call.
2. Ask about SoftwareDLC: the connector’s search_sdlc_reference and fetch_sdlc_reference tools read these docs and need no project. The plugin’s softwaredlc-reference skill carries the same text and needs no sign-in at all.
3. Ask about your projects: once you sign in, list_targets lists the organizations, projects and branches you can read, and search_branch searches the branch you pick.
4. Propose a change for review: on a repository bound to a SoftwareDLC project, the plugin’s sdlc-worktree skill lets your agent edit, validate and compare the graph in an isolated AI worktree. Applying, committing and merging the change stay with people.
The Developers reference at /developers lists the exact API and MCP contracts, scopes and limits. It needs you to sign in.
The public graph schema vocabulary (reference public-graph-schema) lists every public node type and relationship type, with the pairs each relationship allows.

## If a step is refused

Section ID: `if-refused` (boundaries)

No account: the hosted steps need a SoftwareDLC account; sign up at /signup. The sdlc command line on your own machine needs none.
No access to a project, or only read access: project permissions decide who may read, comment, write, manage or administer a project, and a seat alone grants none. Ask an owner or admin of the organization for the access you need. Approving and closing a pull request need write access. Merging with Fast-Forward needs write access too, or manage if the branch’s rules ask for it; Merge Commit always needs manage access.
An invitation that says “This invitation was sent before your account existed, so it cannot be accepted yet”: the organization cannot send that address a new invitation or reissue this one yet. Ask an owner or admin of the organization to email support@softwaredlc.com, naming the organization and your account’s email address.
“The merge took too long and was stopped, so nothing was merged.”: the merge reached its time limit, which a very large change can do, and nothing changed on main. Try again, and if it keeps happening, email support@softwaredlc.com.
“Nothing was merged: the pull request comparison is not ready yet”: the comparison is still loading. Wait for it to finish, then merge again.
The organization’s billing lock: when its subscription needs attention, the app’s navigation offers only the billing pages until an owner or admin of the organization settles it.
sdlc workspace init says sdlc/ is not ignored by Git: add the two lines from step 2 to .git/info/exclude and run it again.
A local commit is refused while your repository is on a different Git branch from the one the graph started on: switch back to that branch.
For help, email support@softwaredlc.com. Never post personal data, secrets or account details in a public issue.
