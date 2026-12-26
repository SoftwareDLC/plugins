---
name: local-graph-start
description: Build a first SoftwareDLC graph from code the user already has, on their machine, with no SoftwareDLC account and nothing committed to their repositories. Use when the user wants to try SoftwareDLC on an existing repository or a folder of repositories, map or model an existing codebase into an SDLC graph, or start a local graph from code. Not for hosted projects, the bound AI-worktree flow (sdlc-worktree), or public questions about SoftwareDLC (softwaredlc-reference).
---

# Start a local graph from existing code

Build a first SDLC graph from the user's code in a local workspace. Everything
stays on this machine. You never commit, push, install packages into, or edit
tracked files of the user's repositories, and nothing the flow adds is
tracked:

- The graph lives in Git-ignored `sdlc/` and `.sdlc/` folders of one home
  repository, with its history in that repository's `.git/sdlc/` directory.
  Code in every other repository in scope is cited from that one graph; the
  other repositories get no folders at all.
- `sdlc` commands other than `sdlc workspace`, and the plugin's sdlc-worktree
  tools, take a lock folder, `.sdlc.transition/`, at the root of the checkout
  they run in. This flow does not need them, and the folder is empty while no
  command runs, so Git does not list it.

## 1. Find the command

You need one command: `sdlc`, the graph CLI of the `@software-dlc/cli`
package (Node.js 22 or newer).

Check with `command -v sdlc`, then `sdlc --version`: this skill describes
version 0.157.5 or newer of `@software-dlc/cli`. If it is missing or older, follow the
`softwaredlc-setup` skill: the user installs or updates it globally in their
own terminal (`npm install -g @software-dlc/cli@latest`), and you check
`sdlc --version` again once they say it is done. The install is theirs to run
or decline. Never install the package into the user's repositories.

With version 0.216.0 or newer, run `sdlc start --path <folder>` in the folder
the user named. It is read-only and prints one JSON answer whose `checks`
give a head start on step 2: the `location` (one repository, or a folder and
the `repositories` beneath it, with `definitions_in`, the one holding
`sdlc-definitions/`), and whether a local `graph` is already there or a
leftover `sdlc/` folder is in the way. For one repository they also say
whether Git ignores the graph's folders (`ignored`) and the `owner/name`
identities its remotes give (`cite`); for a folder both are null, so check
each repository's origin as step 2 says. Read the answer's top-level `notes`
too. When the answer is for one checkout beneath the folder (the one holding
the graph, or the only repository), its top-level `folder` gives the folder
the user named, and `folder.repositories` every repository in it: they are
all candidates for the scope, so list them in step 2. An `sdlc` without the
`folder` field says only in its first note that the answer is for one
checkout; list the folder's repositories by hand then.
If its `recommended` answer has `repair: true`, Git cannot open a checkout
there: relay its repair steps to the user, run `sdlc start` again once they
say it is done, and go no further until the answer has no `repair`. If it
recommends `make_repository`, there is no repository with a commit to map
yet: relay those steps to the user and run `sdlc start` again. Otherwise use
these findings to propose the scope and home below. The user asked to map their
code, so map it: never switch to the answer's other setups (such as a quick
try) in place of this flow, and skip its plugin-install steps, since the
plugin is already loaded. With an older `sdlc`, check by hand as step 2
says.

## 2. Agree the scope

Before reading code in depth, list what you found and confirm with the user:

- the repositories (one, or each Git repository in the folder) and the paths
  to leave out (vendored code, generated code, fixtures);
- the graph's home: the one repository whose `sdlc/` folder holds the graph.
  Suggest the repository that is closest to the system's entry point, or
  the one with an `sdlc-definitions/` folder if any has one: the graph
  reads declared types only from its home, so tell the user when another
  repository's declared types will not be used. The home only stores the
  graph and changes nothing it models;
- the depth: systems and containers only, or down to operations, tables,
  pages and key functions (the default).

Check each repository's origin with `git -C <repository> remote get-url
origin`. Code can be cited only from a repository whose origin names
`owner/name`; tell the user now which repositories, if any, will stay
uncited.

Say that nothing will be committed to their repositories, and that the only
files you add are the Git-ignored `sdlc/` and `.sdlc/` folders in the home
repository, with the graph's history in its `.git/sdlc/` directory. The one
exception is a type definition you may draft for them (step 4): a file in
the home repository's `sdlc-definitions/` folder that `git status` lists,
for them to review and keep or delete.

## 3. Start the local graph

In the home repository only:

1. Append two lines to `.git/info/exclude` (create the file if needed):
   `/sdlc/` and `/.sdlc/`. Do not edit `.gitignore`, which is tracked.
2. Run `sdlc workspace init`. In a repository with no graph yet it starts an
   empty one. If it says `sdlc/ is not ignored by Git`, step 1 is missing.
   Run on a repository that already has a local graph, it prints that graph's
   status and changes nothing: continue from it. Read what it holds with
   `sdlc workspace find` and `sdlc workspace show` (step 6), tell the user
   what it covers, and add what the agreed depth lacks, such as the top-level
   system, actors, or a context description, rather than starting over.
   Rebuild it only if the user asks. If it says the worktree is
   `registered as closed`, stop and ask the user.
3. Keep the home repository on the Git branch init ran on. The graph is
   attached to that branch, and every commit refuses while the checkout is on
   another; `git switch` back to continue. To cite code from another branch
   of the home repository, record it with `--commit <ref>` (step 5) instead
   of switching.

Never run `sdlc workspace init` in the other repositories. One graph covers
every repository in scope, and this is a first graph for reading and
planning.

## 4. Model the code

Read the bundled `softwaredlc-reference` skill's
`references/public-graph-schema.md` first: it defines every public node type,
relationship type, and which pairs are valid. Read it, and any other file of
this plugin, with your file-reading tool, not a shell command, so reading
never asks the user for permission. Then survey each repository and write
entity files in the home repository's `sdlc/` folder. To write them with a
script, save the script to a file with your file-writing tool and run that
file, rather than passing it inline or as a heredoc:

- `sdlc/nodes/<uuid>.json`:
  `{"id": "<uuid>", "type": "<node type>", "parentId": "<parent uuid>", "position": {"x": 0, "y": 0}, "data": {"data": {"label": "<name>", "description": "<what it does>"}, "meta": {}}}`
  (omit `parentId` for top-level nodes). A type's own fields go beside
  `label`, under the type's name: a `database` takes
  `"database": {"type": "dynamodb"}`, whose `type` is its engine. A
  `function` that carries its `function` block needs both `name` and
  `signatures`, which may be an empty list:
  `"function": {"name": "chargeCard", "signatures": []}`. The reference
  gives each type's required fields and every optional field's type
  (`component.module_path` is a string, not a list), and the commit refuses
  a field of the wrong type and names it;
- `sdlc/edges/<uuid>.json`:
  `{"id": "<uuid>", "source": "<node uuid>", "target": "<node uuid>", "type": "standard", "data": {"data": {"type": "<relationship type>", "label": "<relationship type>"}}}`.

Use a fresh random UUID (version 4) for every entity. Model from the outside
in, as the import guidance does. Each node goes under the parent named here.
The commit refuses a parent type the schema does not allow, and names it, but
it cannot tell a wrong parent of an allowed type:

1. one top-level `system` for the product, and top-level `actor` nodes for
   the people and outside systems that use it, with
   `"actor": {"actor_kind": "external_system"}` for such a system. An outside
   system the product uses instead (a payment provider, say) is a top-level
   `system` with `"system": {"external": true}`, which the product's `system`
   `integrates_with`;
2. one top-level `context` holding the deployables, with an edge from the
   system to it (`implements`);
3. under the context, one node per runnable or store: `container` (services,
   workers, CLIs), `website` or `app` (user interfaces), `database`,
   `message_broker`, `cache`, `object_store`, an `identity_provider` for each
   service that signs users in and issues their tokens (a Cognito user pool,
   an Auth0 tenant, an SSO directory), with
   `"identity_provider": {"provider": "cognito", "kind": "user_pool"}`, and a
   `library` for each shared package that is not deployed on its own (a
   workspace package, or an internal module other repositories install).
   Cite a library's entry source files, not only its manifest
   (`package.json` and the like), which coverage does not count as code;
4. under each container (or website or app): `http_operation`,
   `rpc_operation` and `async_operation` nodes for its routes and handlers,
   `function` nodes for entry points and key logic, `job` nodes for scheduled
   work, and `component` nodes only to name a major module. A function an
   operation runs either sits under that operation, with no edge between
   them, or beside it, with an `executes` edge: never both;
5. under each `database`, its `table` nodes; a DynamoDB, MongoDB,
   Firestore or Cosmos DB table is a `collection`, never a `table` (a
   `table` carries a SQL definition), with its keys in
   `"collection": {"name": "…", "keys": {"partition_key": {"name": "pk", "type": "string"}, "sort_key": {"name": "sk"}, "indexes": [{"name": "byCustomer", "partition_key": {"name": "customerId"}}], "stream": true}}`;
   under each `website` or `app`, its `page` nodes, one per UI route;
6. the relationships between them.

A database the code connects to but no repository in scope defines still
gets its node. The code shows it when it reads a name from SSM Parameter
Store, Secrets Manager, an environment variable or a config file (an ARN,
endpoint, host or connection string) and passes it to a database client or a
database URL: an RDS Data API call, a `pg` or Prisma client, a
`postgresql://` URL. Give it one node under the context, not one per name: a
cluster's reader endpoint, writer endpoint, ARN and database name are one
`database`. Type it from what shows the engine: its client (`pg`, Prisma's
provider, a `postgresql://` URL), the names it reads (`…_postgres_arn`), or
the SQL dialect. The RDS Data API serves Aurora MySQL and PostgreSQL alike,
so use `other` when nothing else shows the engine. Name it from the names the
code reads (`orders_db_cluster_arn` names an orders database), and say in its
description that it is defined outside the repositories in scope and which
names locate it. Draw `reads_from` or `writes_to` to it, as the queries do,
from the containers or functions that query it; a `library` cannot reach a
`database`, so use the functions under the library or the containers that use
it. Leave it under the product's context and unmarked: an `external` context
or flag says off the shelf, which the team's own store is not. A cache or
object store found the same way takes its own type and the same edges; a
broker takes `message_broker`, which containers `depends_on` and functions
reach by `publishes` to its `topic` or `queue`; a service's URL is an outside
`system` (step 4.1). A name the code
reads but never hands to a client is configuration, not a store.

Not every relationship is allowed between every pair; the reference's
relationship sections and canonical examples say which, and the commit in
step 6 refuses a pair the schema does not allow and names it. The ones a
first graph mostly needs:

- `actor` `interacts` with a `page`, `website` or `app`;
- a `page` `uses` the `http_operation` (or other operation) it calls;
- an operation `executes` a `function` that does not sit under it;
- a `function` `reads_from` or `writes_to` a `table`, `uses` or `executes`
  another function, and `publishes` to a broker's `topic` or `queue`;
- an `http_operation`, `rpc_operation` or `async_operation` `reads_from` or
  `writes_to` the `table`, `collection` or `bucket` it touches;
- a `queue` or `topic` `executes` the `function` it invokes directly (an SQS
  event source mapping, an SNS subscription), and a `collection` or `table`
  `executes` the `function` or `async_operation` its stream or trigger starts
  (a DynamoDB stream, with `keys.stream` set to `true`); an
  `async_operation` names what carries its messages in
  `"async_operation": {"name": "…", "transport": "sqs"}` (`sqs`, `sns`,
  `eventbridge`, `kinesis`, `kafka`, `dynamodb_stream`, `iot`, `websocket`,
  `webhook` or `other`);
- a `container`, `workload`, `website`, `app`, `component` or `function`
  `uses` the `identity_provider` it signs users in with, and the `context`
  that relies on it `depends_on` it; the `identity_provider` (a Cognito
  user pool authorizer) or a custom authorizer `function` (a Lambda
  authorizer, a GraphQL authorize wrapper) `authorizes` each
  `http_operation`, `rpc_operation` or `async_operation` whose callers it
  checks, or the `api_gateway` when it guards every route; the
  `identity_provider` `executes` the `function` its sign-up or sign-in hooks
  run (Cognito pre-sign-up or post-confirmation Lambda triggers),
  `depends_on` another `identity_provider` it federates sign-in to (a
  Cognito user pool that trusts a corporate SAML or OIDC directory), and
  `implements` the `code` it holds (its pool or tenant configuration);
- an outside `system` that sends to or consumes from a `topic` or `queue`
  `publishes` to it (or `writes_to` it, for a queue it enqueues on directly)
  or `reads_from` it;
- a `container`, `page` or `function` `depends_on` a `library` it imports,
  or a `container` on a store (`database`, `cache`, `message_broker`); a
  `system` `integrates_with` an outside `system`.

Before modeling, run `sdlc workspace definitions` in the home repository:
it lists the node and relation types the project has declared in its
`sdlc-definitions/` folder, with each type's id, version and the types it
connects, and `sdlc workspace --help` shows how an entity file pins one. A
declared type is the project's own word for a concept or a relationship,
so where one names exactly what the code shows (a declared `replicates_to`
relation from a database to its read replica, say), use it rather than
a looser built-in path; use a built-in type for everything else. A
built-in relationship cannot end at a declared node type, so an edge to or
from one is a declared relation too. When neither fits, draft one
definition file in the home repository's `sdlc-definitions/` and show it to
the user to review before any entity uses it: it is a file of their
repository, reviewed with their code. Copy the shape of a listed one
(`sdlc workspace definitions <id>` prints it whole). With none listed, add
`sdlc-definitions/namespace.json` holding `{"namespace": "<dotted lowercase
name>"}` and a file such as:

```json
{"schema_version": 1, "kind": "relationship", "id": "<namespace>/replicates_to",
 "version": "sha256:0000000000000000000000000000000000000000000000000000000000000000",
 "label": "replicates to",
 "summary": "A database copies its data to a read replica.",
 "dialect": "https://json-schema.org/draft/2020-12/schema",
 "values_schema": {"type": "object", "properties": {}},
 "topology": {"sources": [{"builtin": "database"}], "targets": [{"builtin": "database"}]}}
```

A node definition has `"kind": "node"` and `"topology": {"parents":
[{"builtin": "<type>"}], "allow_root": false}` instead. Run `sdlc workspace
validate`: it gives the version hash to set in place of the zeros; set it and validate again,
since misuse warnings appear only once the file is accepted. Until the user
approves the draft, leave the nodes and relationships that need it out of
the graph and list them in your report (step 7). Never drop a relationship
because no type fits, and never write it into a description instead. If
`sdlc workspace definitions` is an unknown command (a CLI before 0.208.0),
the project's declared types cannot be read: model with built-in types, and
tell the user which relationships a newer CLI would let you model as
declared. The misuse warnings and find's note on a declared type nothing
uses yet need 0.209.0 or newer.
`sdlc workspace validate` warns about a definition named like a built-in
type or another definition (`domain_definition_near_duplicate`) and about a
relation allowed between most types at both ends
(`domain_definition_unbounded`): use the existing type when it is the same
concept, or else rename the definition, and list only the types a relation
joins. Fix only a definition you drafted: one already in the repository is
the user's, so report its issues and warnings and never edit the file. A
warned definition is still accepted: use it where it is the right concept.
A refused one (an issue) cannot be used: model with a built-in type or
leave the entities that need it out, and list them.

When a built-in node type lacks a fact the code shows (a `queue`'s
visibility timeout, say), prefer a built-in field when one fits;
otherwise declare a fields definition rather than writing the fact into the
label or description. `sdlc workspace definitions` lists existing ones with
`k: "fields"` and their node types under `nt`. A draft goes in
`sdlc-definitions/fields/<slug>.json` (at the top of `sdlc-definitions/` it
is refused with `domain_definition_misplaced`, and any other folder is not
read) and is reviewed by the user like any other: until they approve it,
keep the node and leave out its `content_fields` entry, and list the values
in your report. It has `"kind": "fields"`, the same common fields, and
`"node_types": ["queue"]` (only the types that need it) in place of
`topology`; `"required": true` makes validate warn about each node of those
types without the fields (`domain_fields_absent`). A node carries the fields
in its data, beside its built-in fields:

```json
"content_fields": {"<namespace>/messaging": {"definition_hash": "<its version>", "values": {"visibility_timeout_seconds": 30}}}
```

Run `sdlc workspace validate` before commit. It refuses a node type the
definition does not list (`domain_fields_not_allowed`) and values its schema
rejects (`domain_values_invalid`), and warns about a field named like a
built-in one (`domain_field_shadows_builtin`): use the built-in field
instead. Declared fields need sdlc 0.211.0 or newer to read the graph, and
hosted graphs cannot hold them yet, so a graph with them stays local. If
`sdlc workspace definitions` lists no `k: "fields"` row for a fields file you
wrote (a CLI before 0.211.0), leave the facts out of the graph and list them
in your report. A definition file copied unchanged from another project is
the same version only where `namespace.json` names the same namespace.

Placing a node under another already says the parent holds it, so draw no
edge between a node and its own ancestor or descendant: a container does not
`implements` the components under it. The commit lists such an edge under
`validation.warnings` as `EDGE_HIERARCHY_ANCESTOR_DESCENDANT_ANTIPATTERN`, as
a hosted save does; remove the edge, or move one node out from under the
other.

Leave out what the first graph cannot carry well:

- `ui_frame` and `ui_component_definition`: each needs a complete screen
  layout (`root_instance_tree`), which is design work, not something to infer
  from code;
- `product`, `feature`, `story` and their `start`, `process` and `end`
  flows: they record intent, which the user states, not the code. Offer to
  draft them with the user afterwards.

Describe what each node does in the system, not how its file is laid out.
Leave out what you cannot support from the code; never invent features.

## 5. Cite the code

For each node that code implements, list its files in a sources file outside
every repository (your scratch or temp folder), one file per repository:

```json
{
  "nodes": {
    "<node uuid>": [{ "path": "src/billing/charge.ts", "symbol": "chargeCard" }]
  }
}
```

`path` is relative to that repository. `symbol` is a name the file declares,
such as `initChat` for `window.initChat = function () {…}`. A default export
is cited in its own file by the name that file gives it (`chargeCard` for
`export default function chargeCard`), or by `default` when it has none.
Never cite it by the name another file imports it under
(`import Charge from './charge'` does not make `Charge` a symbol of
`charge.ts`): the check looks for a declaration in the cited file and
refuses that name.
In a Terraform (`.tf`, `.hcl`) or other non-code file, the symbol is checked
only as words the file contains, so a mention passes as well as a
declaration. Cite a block by its address, `aws_s3_bucket.logs` for
`resource "aws_s3_bucket" "logs"`, `module.network` or `var.region`, and
add the block's `lines` so the reference points at the block itself.
`lines` (`[start, end]`, 1-based) and `relation` (default `defines`; use
`references` or `calls` for a file that only uses the name) are optional.
A store known only from the names the code looks up (step 4) has no file
that defines it: cite the lines that read those names, with
`"relation": "references"`.
A node holds at most 100 references: for a node whose code spans more files
(a schema folder of migrations, say), cite the folder holding them once,
`{ "path": "schema/postgres" }`, instead of each file.
Then record each repository's references into the home graph and sign them:

```text
sdlc workspace evidence record --repository <repository> --graph <home repository> --sources <sources file> --sign
```

`--graph` names the home repository, whose graph the references go into;
`--repository` names the repository whose code they cite.

It checks every path, range and symbol at the repository's `HEAD`, writes the
references that hold, and lists each one that does not under `not_recorded`
(every reference of a node that would pass 100 among them, with the folder to
cite); it then exits 4 instead of 0. Fix each listed entry and run it again;
the references already written are replaced, not doubled. `--sign` pins each
reference it wrote to its node as it is now, so the graph can tell later when
a node's description moves on from the code it cites. Sign only references to
code you read for that node.

The references live in each entity file's `data.meta.evidence`. When you edit
a node or edge file after recording, change only the fields you mean to and
keep that block; writing the file again from scratch drops them. A commit that
drops references warns and names the entities; run `record` again for them.

When a checkout is behind the code to cite (its `HEAD` is an old branch, say,
while `upstream/main` has the current code), add `--commit <ref>`, for
example `--commit upstream/main`, to check and record against that commit
instead of `HEAD`. Model from that commit too (`git -C <repository> show
<ref>:<path>`), and never check it out: the user's working files stay as they
are.

References name the repository `owner/name` from the first hosted remote whose
fetched branches hold the recorded commit, trying the remote `main` (else
`master`, else the current branch) tracks, then `origin`, then the other
remotes a branch tracks, then the rest; when none holds it, the first of
those. `origin`, when first, gives way to a remote named `upstream` if its
main line (`origin/HEAD`, else `main`, else `master`) holds nothing past
upstream's fetched branches. So a fork checked out on its
upstream's commits, or whose main line is level with or behind its upstream,
is named from upstream even when its only branch tracks the fork or it has
pushed feature branches; a fork whose main line has commits of its own keeps
its own name; and a commit not yet pushed anywhere names the checkout's
`origin` first. A repository
with no remote of the form `owner/name` cannot be recorded; tell the user its
nodes stay uncited.

## 6. Commit and check coverage

1. In the home repository, run
   `sdlc workspace commit --message "First local graph"`. It validates the
   whole graph first; fix each reported issue at its cause and commit again.
   (`sdlc validate` and `sdlc save` are for hosted projects; do not use them
   here.)
2. Run `sdlc workspace evidence status --behind` in the home repository. A
   node you changed after signing it (fixing a commit issue, say) is listed
   as behind: check its references still describe it, sign it again with
   `sdlc workspace evidence sign --node <node uuid> --repository <repository>`
   once for each repository it cites (each run signs only the references
   citing that repository, and lists the others under `skipped`), and commit
   again.
3. For each repository, list the code files no node cites:
   `sdlc workspace evidence coverage --repository <repository> --graph <home repository> --commit HEAD --files`.
   If you recorded with `--commit <ref>`, give that ref in place of `HEAD`.
   A reference to a folder covers the files under it, so one node citing
   `src/` covers every file there, and the output says how many files are
   covered only through a cited folder. Minified bundles, `.d.ts`
   declarations, and files under `vendor/` or `node_modules/` are not
   counted.
4. If whole areas are missing that the agreed depth covers, do one follow-up
   pass: model them, cite and sign them, and commit again. An area covered
   only through a folder counts as missing when the agreed depth asks for
   its parts. Do not loop further.

The home repository can answer questions about the committed graph without
reading its files:

- `sdlc workspace blast-radius --files-from <file>` lists the nodes a set of
  changed files reaches. Give it one path per line, written
  `<owner>/<name>:<path>` for a file in another repository of the graph
  (`<name>:<path>` when one repository has that name), or `-` to read the list
  from standard input. Use it to show the user what the graph can tell them
  about a change.
- `sdlc workspace find <term>... [--type story,feature] [--limit <n>]` takes
  words or a pasted question, leaving out common words once there are several,
  and ranks a label holding a quoted phrase whole first, then labels holding
  more of the words, then nodes matching more of them, then by where (label,
  id, description, acceptance criteria, other data). Each row gives the id, type, label, a
  short description, the parent and its label, and where it matched.
- `sdlc workspace show <id>...` reads nodes or edges with their acceptance
  criteria, the files they cite, and up to 50 relations each way, leaving
  out layout and cutting a long field to `--budget` characters (2000 by
  default) with its size; `--full` gives each as stored.
- `sdlc workspace definitions [<id>...]` lists the project's declared node
  and relation types and fields definitions; `find --type <definition id>`
  lists the entities of one, or the nodes carrying a fields definition, and
  names a declared type no entity uses yet as declared.

## 7. Report

Tell the user:

- what the graph covers, by system, container and journey, with counts of
  nodes and relationships;
- what it does not cover: the coverage results, giving the files a node
  names directly apart from the files covered only through a cited folder
  (never only their sum, which reads as near-complete when a few nodes cite
  top-level folders), and anything you left out on purpose;
- each store you modeled only from the names the code looks up, with those
  names, so the user can add the repository that defines it;
- where it lives (the home repository's `sdlc/` and `.sdlc/` folders and its
  `.git/sdlc/` directory) and that `git status` in every repository is
  unchanged, apart from any definition you drafted; run it to confirm;
- each drafted definition file, with the nodes and relationships waiting on
  its review: once the user approves it, model them in a follow-up commit;
- how to remove it: delete the home repository's `sdlc/` and `.sdlc/` folders
  and its `.git/sdlc/` directory, and take the two lines out of
  `.git/info/exclude`. Removal is the user's to run; give them the commands.

Then offer next steps: plan a change against the graph, or refine an area.
