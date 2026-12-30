<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# The software lifecycle

Reference ID: `software-lifecycle` · Version: 2026-12-03 · Topics: workflow, overview

The six phases of building software (Plan, Design, Implement, Test, Release and Maintain), what happens in each, how work moves between them, and what SoftwareDLC does in each.

## The cycle at a glance

Section ID: `the-cycle` (definitions)

The six phases in order, starting at Plan (outlined), and its loops: what Maintain learns starts the next cycle, and any phase can go back to an earlier one.
1. Plan: What to build and why
2. Design: How it will work
3. Implement: Tasks, branches and code
4. Test: Reviews and checks
5. Release: Land, then deploy
6. Maintain: Support, fixes, operations
Maintain → Plan: Issues start the next cycle
Any phase → any earlier phase: Work goes back to wherever the problem started, as often as it needs to. For example:
Design → Plan: Designing shows that a requirement is missing or wrong
Test → Implement: A check finds a bug in the code
Test → Plan: Trying the change shows that the plan itself was wrong
Release → Test: Each environment, such as staging and then production, is released to and tested in turn

## The six phases

Section ID: `six-phases` (overview)

Building software moves through six phases, always named and ordered the same way: Plan, Design, Implement, Test, Release and Maintain. What Maintain learns starts the next cycle at Plan.
The lifecycle is iterative. Any phase can send work back to an earlier one when the evidence calls for it, such as a review that finds a missing requirement. The phases are guidance for where work stands, not a state machine every change must pass through: SoftwareDLC works however your team chooses to work.
Each phase has a lead role, and may have review steps and gates. A gate is an approval that lets the next step start, given by the role that holds it. A person or an AI agent can hold a role.
In the hosted app, the phases happen around a branch of your project's graph: you plan and design in the graph editor, and a pull request's review and merge are its Test and Release (see How to use SoftwareDLC, /docs/how-to-use).
On your own machine, SoftwareDLC's coordination engine (the `@software-dlc/agents` package) runs the phases for several AI agents at once. Its setup writes the public Solo with agents starter workflow to `sdlc-coordination/workflow.json`, which you can change. The steps, gates and lead roles below are that starter's, derived from the workflow SoftwareDLC's own team runs. Unless a step says when it runs, it is due for changes to code. Customer workshop, Technical design review, Customer design walkthrough and Hands-on walkthrough start once you list the folders each one covers in `sdlc-coordination/branch-rules.json`. The reviews of screens against your design system and their designs come due for React files (`.tsx`) under `app/` or `components/`, when the change's plan changes those designs.
You do not have to model every phase up front. The graph can start sparse and grow as plans and decisions become durable.

## One change, start to finish

Section ID: `one-change` (workflow)

The graph is the plan each change is checked against. Before and after the code, a change goes through these steps, each recorded as the work moves.
Plan it in the graph: the change's stories, their acceptance criteria, and the screens and code it will change are written into a plan in the project's graph, committed, and checked against the other open plans. A project can have the coordination engine refuse code that has no committed plan.
Review the design: before code is written, the planned screens are reviewed against your design system, and the architecture and data against your technical design.
Build within the claim: a task first claims the files it will change, which tells other agents who is working on them. Your team can have a claim keep other agents out of a file. The code then changes only those files, on its own branch.
Check it against the plan: the built screens are compared with their designs, each acceptance criterion is marked met with the test or file that shows it, and the code is compared with the plan, so anything missed, built differently or built without a plan is reported. The SoftwareDLC plugin's `evaluate-change` skill runs these reviews with reviewer agents and records their verified findings.
Try it: a change people can see is used in the running app before it lands.
Land it: the change lands through the promotion queue, a line in which changes land one at a time, and problems found in use come back as issues in Maintain.

## 1. Plan

Section ID: `plan` (workflow)

Decide what to build and why: the requirements, the research behind them, and the stories and acceptance criteria that say when the work is done. Lead: Planner.
Estimates: each task carries a range of time, or the reason nobody can give one. Once five tasks have finished, the coordination engine can suggest a range from how long they took. When a task runs past its range you are asked to reforecast it.
Steps: Impact analysis lists every existing page, test or model element the change would make out of date. Customer workshop, when the change touches customer-facing paths, argues the plan from each customer role's point of view. Plan review checks that every acceptance criterion can be checked and every impact has a task.
Gates: select, the Approver's choice of which plan goes ahead when several compete; plan, the approval to start design or code on a committed plan.

## 2. Design

Section ID: `design` (workflow)

Decide how it will work: architecture, data, interfaces and screens, modeled in the graph beside the stories they serve. Lead: Designer.
Steps: UI design review, when the change touches screens, checks them against your design system. Technical design review, when the change touches architecture or data, checks them. Customer design walkthrough, when the change touches customer-facing paths, has each customer role walk the designs.
Gate: design, the approval to start code on a committed design.

## 3. Implement

Section ID: `implement` (workflow)

Turn the plan and design into code. Lead: Implementer.
Tasks: the work is split into tasks, each with an owner, an estimate and the files it will change. Claiming those files first tells other agents who is working on them. By default two tasks may change the same file, as long as the changes merge; your team can make a claim keep others out.
A change is usually made on its own Git branch, in its own worktree (a separate checkout of the repository beside the main one), so agents working at once do not disturb each other. When it changes the model, a graph proposal records what it changes (see Lifecycle and change workflow, /docs/lifecycle-and-change-workflow).
Holds: work that waits says what it waits on, such as another piece of work, a person's answer or an outside condition, so nothing waits silently. `sdlc-agents status show --all` lists every open hold.
Gate: overlap, the approval to go ahead when another open plan touches the same parts of the model but merges cleanly.

## 4. Test

Section ID: `test` (workflow)

Check that the change does what the plan said, and nothing it should not. Review belongs to Test. Lead: Tester.
Steps: Implementation parity, when the change touches screens, compares the built screens with their designs. Change review reads the change as a pull request review would. Plan conformance compares what was built with the plan. Acceptance check verifies each acceptance criterion. Impact recheck confirms every out-of-date reference was handled. Hands-on walkthrough, when the change touches screens, uses the change in the running app.
Checks run against the change's own branch. Whole-repository checks and builds wait in the heavy queue, which starts each when the memory it needs is free and never starts two of the heaviest together, so they do not exhaust the machine.
If your deploy host builds a preview of each pushed branch, that preview is where people try a change before it is released.

## 5. Release

Section ID: `release` (workflow)

Get the change to the people who use it (often called deploy). Lead: Releaser.
Landing: agents land each finished change on your integration branch, such as main, through the promotion queue, one at a time, each rebased onto what landed before it. The check its agent names runs before it lands, or an earlier pass is kept while it still holds.
Pushing and deploying stay with you: the coordination engine never pushes and never deploys. Of the gates below, it carries out land and integrate itself; the later ones are for steps taken outside it. Your deploy host or CI builds staging and production from the branches you push. Add staging and production to your workflow once you have them.
Gates: land, a change joining the integration branch; integrate, its graph edits joining the shared local graph; publish, the shared graph offered to your hosted project as a proposal; accept, the Approver applying that proposal to your project's branch; commit, the Approver committing the branch and merging its pull request; staging, deploying staging; production, the Approver's release to production.

## 6. Maintain

Section ID: `maintain` (workflow)

Keep the released software working: support, fixes and operations. Lead: Operator.
Issues: support requests and problems found in use become issues (`sdlc-agents issue file` records one). An issue that needs a change starts a new cycle at Plan, or goes back to whichever phase the evidence points to.
Steps, for every change: Retirement checks what the change made obsolete, such as feature flags, old code paths and compatibility code, and removes it or records it as follow-on work. Retrospective records what to keep and what to change next time.

## Going back, and investigating

Section ID: `going-back` (principles)

Moving to an earlier phase is normal, and it is recorded: a test that finds a design gap sends the work back to Design rather than around it.
Investigating is discovery outside the order: reading code, reproducing a problem or exploring an idea before deciding what to plan.
Done ends a piece of work. A follow-on becomes new work that starts again at Plan.

## See where work stands

Section ID: `where-work-stands` (workflow)

Each agent's thread of work records its phase as it moves: planning, designing, implementing, testing, releasing or maintaining, or investigating.
`sdlc-agents status show --all` lists the recent threads, their phases and every open hold. The SDLC extension for VS Code shows the workflow's phases, the role leading each and its gates in its Process tab.
The starter's roles are Planner, Designer, Implementer, Tester, Reviewer, Releaser, Operator and Approver. Setup gives your agents every role but Approver, which you hold: you select between competing plans and approve accepting a proposal, the commit and production. Who SoftwareDLC works for (/docs/who-softwaredlc-works-for) describes each role and who can fill it, and Who does what (/docs/who-does-what) pairs the roles with these phases and steps.
