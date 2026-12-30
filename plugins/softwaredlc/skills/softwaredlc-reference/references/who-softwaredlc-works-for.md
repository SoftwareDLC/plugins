<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# Who SoftwareDLC works for

Reference ID: `who-softwaredlc-works-for` · Version: 2026-12-03 · Topics: overview, authority, workflow

The people on a software team and the AI agents beside them: who takes part, how an organization is modeled as teams, job functions, positions and holders, how people or agents fill the workflow roles, and what stays with people.

## The team at a glance

Section ID: `the-team` (overview)

People and AI agents work on the same project. People decide, and agents can carry out most of the work.
One team, people and agents: Everyone works from the same graph
Founder or buyer: Starts and owns the organization
Owners and admins: Invite people and grant access
Members: Plan, design, build, test and review
Approvers: Make the decisions that stay with people
AI agents: Carry work through the phases
Support staff: Log what your users report

## Who takes part

Section ID: `who-takes-part` (overview)

SoftwareDLC is built for software teams of people and the AI agents that work beside them, from one founder with a few agents to an organization of many teams.
People decide, and agents can carry out most of the work. Agents can plan, design, build, test, review and release; people direct the work and approve what reaches production.
Each participant has a place in the organization. In the hosted app people hold its positions; on your own machine agents can hold positions too. The workflow decides which decisions need a person.
This page names the participants, how an organization is modeled, how the workflow roles are filled, and what stays with people.

## The people on a team

Section ID: `people` (definitions)

The founder or buyer starts the organization and becomes its owner. Hosted projects need the organization’s Platform subscription (/pricing), and an owner or admin settles its billing.
Owners and admins run the organization: they invite people, grant each person organization and project permissions (none, read, comment, write, manage or admin), give teams access to projects, and keep the Org chart. A seat alone grants no access.
Members plan, design, build, test and review. With write access to a project they change its graph on a branch, open pull requests, and review and approve each other’s pull requests.
Approvers make the decisions that stay with people: which plan goes ahead when several compete, whether an agent’s proposal is accepted, and whether a change is committed and reaches production.
Support staff log the reports of the people who use your software as support issues of a project, and can list, read and log them from their AI agent through the hosted connector. Support issues are part of SoftwareDLC Maintain, which is not yet turned on for every organization.
The customers of the software you build do not sign in to SoftwareDLC. The products, features and stories in your graph describe what they need, and your support staff bring in what they report.

## The agents beside them

Section ID: `agents` (definitions)

In the hosted app, the built-in AI assistant answers questions about a project and drafts edits on a branch for a person to review.
Your own AI agent can connect to SoftwareDLC’s hosted MCP connector, which reads the projects you can read and logs support issues where you are support staff.
On a repository bound to a project, the SoftwareDLC plugin’s `sdlc-worktree` skill lets your agent propose graph changes in an isolated SDLC worktree. Applying, committing and merging the proposal stay with people.
On your own machine, the coordination engine (`@software-dlc/agents`) coordinates many agents in one repository. Each agent thread owns one piece of work and carries it through the phases; it calls in specialist agents, such as reviewers and testers, for single steps, and lands its work on your integration branch through a queue, one at a time.

## How an organization is modeled

Section ID: `organization` (definitions)

Teams: the groups your organization is made of, nested under it. In the hosted app a team also carries project access, set on the team’s Projects page.
Job functions: the kinds of work people and agents do, such as code review or release planning, arranged under broader headings as a tree. They are finer than job titles, and one position usually carries several.
Positions: the jobs in your organization, such as Head of Engineering. A position sits in a team, carries one or more job functions, and names the position it reports to, in its own team or another. It can also have dotted lines to other positions it answers to, which give no authority.
Holders: who holds each position. A position that others report to has at most one holder; other positions may have many.
In the hosted app, the Org chart (`/org/<your organization>/chart`) holds teams, job functions, positions and holders. Today every member of the organization can read it. An owner or admin edits all of it, and the holder of a position edits the positions and holders below it. A change made there needs a two-factor sign-in; a tool using a person’s own API key with the `org-structure:write` scope can make the changes that person may make, except adding, renaming, moving or removing teams, and adding that scope to a key needs a two-factor sign-in too. Hosted positions are held by people.
On your own machine, the sdlc command line keeps the same structure, with no account. `sdlc org seed` builds a first org from your workflow file: a team, an org lead position that you hold, and a job function, a workflow slot and a position for each workflow role, held by the workflow’s people and agents.
`sdlc org add` and `sdlc org hold` change the local org, and a position may be held by a person or an agent. A job function marked to require a person cannot be held by an agent. An agent’s accountable person is the nearest person above it in its reporting line.
`sdlc org show` prints the local org as JSON, with each agent’s accountable person. `sdlc org show position <key>` prints one position with its description, job functions, holders and reporting lines, and `sdlc org show function <key>` prints one job function with its description and the positions that carry it. `sdlc viewer` shows the org as an Org chart page.
Positions, job functions and holders describe who does what. They grant no access: access still comes from organization, project and team permissions.

## Workflow roles, filled by people or agents

Section ID: `roles` (definitions)

A project’s workflow names the roles its work needs. The Solo with agents starter, which `sdlc-agents setup` writes to `sdlc-coordination/workflow.json`, has eight roles. They work through the software lifecycle (/docs/software-lifecycle), and Who does what (/docs/who-does-what) pairs them with its steps.
Planner: plans, scope, and the plan Document.
Designer: UI and system design, design review.
Implementer: code that realizes an approved plan and design.
Tester: tests, evaluation runs, staging verification.
Reviewer: independent review: architecture, security, UX, findings.
Releaser: landing, integration, publication, staging.
Operator: fix-forward and maintenance after release.
Approver: user gates: approving proposals, commits, and production.
In the starter, agents hold every role except Approver, which you hold. Change the holders in that file: the coordination engine refuses an agent’s step when no role names it.
On your own machine, `sdlc org seed` turns the roles into slots. A job function fills a slot (`sdlc org add function <key> --fills <slot>`). `sdlc org resolve` reports each slot as covered, vacant (its positions have no holder) or uncovered (no position carries a job function that fills it), and `sdlc org escalate` names who decides for a slot when its holders are absent.
The coordination engine still takes each role’s holders from `workflow.json`. `sdlc org seed` copies them once; after that, changing one does not change the other.
In the hosted app, an org owner or admin adds the workflow’s slots, such as Implementer or Approver, in the Org chart’s Slots section. A project’s slot is then filled by the positions of its owning team that carry a job function filling that slot, or of the nearest parent team that has one. Project Settings shows who fills each slot, and an override names other positions and records why.

## What stays with people

Section ID: `stays-with-people` (boundaries)

Selecting a plan: when several plans compete, a person decides which goes ahead.
Accepting proposals: the built-in AI assistant and the `sdlc-worktree` skill hand their graph changes over as a proposal, and a person accepts or applies it.
Committing and merging: in the hosted app people commit, approve and merge, and a project’s branch rules set how many approvals a merge needs. Where the organization’s owner allows API branch writes, a tool using a person’s own API key may also save to a branch, apply a proposal, commit, approve and merge, and each counts as that person’s.
Production: a person approves what reaches production.
In the starter workflow these are the Approver’s gates, and you hold the Approver role. On your own machine, an agent cannot hold a position carrying a job function that requires a person, and a position that decides a person’s gate keeps a person holder.

## Not built yet

Section ID: `not-yet` (boundaries)

Agents holding positions in the hosted Org chart. Today agents hold positions only on your own machine.
Access that follows from positions, and custom roles.
A SoftwareDLC page where customers report and follow their own issues.
