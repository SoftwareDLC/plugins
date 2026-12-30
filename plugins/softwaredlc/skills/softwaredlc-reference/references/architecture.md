<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# SoftwareDLC architecture (C4)

Reference ID: `architecture` · Version: 2026-12-03 · Topics: overview, mental_model

SoftwareDLC drawn as C4 diagrams: its system context, its containers in the cloud and on your machine, and the key components of the hosted app, with how to model your own system the same way.

## System context

Section ID: `system-context` (definitions)

Who uses SoftwareDLC, and the outside systems it relies on.
Team member (person): Plans, designs, builds and reviews software with SoftwareDLC, in the browser or on their own machine.
Reviewer (person): Compares a branch with its base, approves its pull request and merges it.
Your AI agent (AI agent): An AI agent you run, such as Claude Code, that reads the graph and proposes changes for people to review.
SoftwareDLC (software system): Keeps one versioned graph of your software: what it is for, how it is built, and the changes and evidence that connect the two.
GitHub (outside system): Hosts the source repositories a project links its graph to.
Stripe (outside system): Takes the payments for Platform subscriptions and AI credits.
Team member → SoftwareDLC: Models, branches and reviews the system
Reviewer → SoftwareDLC: Approves and merges pull requests
Your AI agent → SoftwareDLC: Reads the graph and proposes changes
SoftwareDLC → GitHub: Links graph nodes to source repositories
SoftwareDLC → Stripe: Bills subscriptions and AI credits

## Reading these diagrams

Section ID: `c4-levels` (overview)

C4 describes a software system at four levels of zoom: its context, its containers, the components inside a container, and the code. This page shows SoftwareDLC at the first three.
Each diagram is followed by its elements and relations as text. AI agents reading this page through the reference tools get the same elements and relations.
Every element stands for a node in SoftwareDLC’s own graph. The diagrams group those nodes for reading, so a part drawn here as a component may be a container node in that graph.

## Containers

Section ID: `containers` (definitions)

The parts of SoftwareDLC that run in the cloud, and the parts you install on your own machine.
Team member (person): Plans, designs, builds and reviews software with SoftwareDLC, in the browser or on their own machine.
Your AI agent (AI agent): An AI agent you run, such as Claude Code, that reads the graph and proposes changes for people to review.
Web app (container): The hosted app in the browser: the graph editor, branches, compare, pull requests, organizations and billing.
Public API (v1) (container): The versioned HTTP API that customers and their tools call with an API key.
Developer API and MCP server (container): The HTTP and MCP contracts AI agents use: the hosted connector’s reference and project tools, and proposals written to an isolated SDLC worktree.
Graph database (data store): The Postgres database that holds organizations, projects, branches, graph content, permissions and billing state.
SoftwareDLC plugin (container): Skills and MCP servers for Claude Code that let your agent start, read and change a graph.
sdlc command line (container): The public command line you install from npm (`@software-dlc/cli`): local graph workspaces, and the local MCP server the plugin starts.
Local graph (data store): The graph on your machine: its files in folders of your repository that Git ignores, and its history under the repository’s `.git` folder.
Team member → Web app: Uses in a browser
Your AI agent → SoftwareDLC plugin: Runs its skills and tools
Your AI agent → Developer API and MCP server: Searches the reference and projects over MCP
SoftwareDLC plugin → sdlc command line: Runs sdlc commands
sdlc command line → Local graph: Reads and writes
Web app → Graph database: Reads and writes
Public API (v1) → Graph database: Reads and writes
Developer API and MCP server → Graph database: Reads graphs and writes proposals

## Key components of the hosted app

Section ID: `hosted-app-components` (definitions)

Inside the web app and its APIs: the components that edit, version and protect a project’s graph.
Team member (person): Plans, designs, builds and reviews software with SoftwareDLC, in the browser or on their own machine.
Graph editor (component): Draws and edits the graph in the browser: nodes, relationships, views and layouts.
AI assistant (component): Answers questions about the graph and drafts edits as proposals on a branch.
Versioning and pull requests (component): Branches, commits, compare, pull requests, approval and merge.
Graph packages (component): The graph types, schema and validator that the editor, the APIs and the sdlc command line share.
Sign-in and account security (component): Sign-in, optional two-factor authentication with an authenticator app, and account settings.
Organizations, permissions and billing (component): Members, teams, project permissions, seats, subscriptions and AI credits.
Graph database (data store): The Postgres database that holds organizations, projects, branches, graph content, permissions and billing state.
Stripe (outside system): Takes the payments for Platform subscriptions and AI credits.
Team member → Graph editor: Edits the graph
Graph editor → Versioning and pull requests: Commits and compares branches
AI assistant → Versioning and pull requests: Drafts edits as proposals on a branch
Graph editor → Graph packages: Validates edits with
Versioning and pull requests → Graph database: Stores branches, commits and pull requests
Sign-in and account security → Organizations, permissions and billing: Admits members of an organization
Organizations, permissions and billing → Graph database: Stores organizations and permissions
Organizations, permissions and billing → Stripe: Takes payments through

## Model your own system’s C4 levels

Section ID: `model-your-own` (principles)

Context: add a top-level `system` node for your software and a top-level `context` node for its C4 context, joined by an `implements` relationship from the system to the context. Actors and outside systems are top-level nodes beside them.
Containers: under the context, add a node for each thing that runs or stores data on its own: `website` and `app` nodes for what people open, `api_gateway` for an API, `database`, `object_store`, `message_broker` and `cache` for data, `container` or `workload` for the rest.
Components: under each container, add `component` nodes for its main parts, and `code` nodes for the source files and symbols that build them.
Connect them with relationships that say what happens: `interacts` from an actor to the system, website, app or page they use; `reads_from` and `writes_to` from a container to its data; `uses` and `depends_on` between containers and APIs; and `implements` from a component or page to the `code` node that builds it.
The public graph schema vocabulary (/docs/public-graph-schema) lists every public node type and relationship type, the parents each node type allows, and the pairs each relationship allows.
