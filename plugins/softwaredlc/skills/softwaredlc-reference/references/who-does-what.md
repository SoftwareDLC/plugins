<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# Who does what

Reference ID: `who-does-what` · Version: 2026-12-03 · Topics: workflow, authority

Which role leads, reviews or approves in each phase of the software lifecycle, who takes each step of a change, and where a person decides.

## How roles meet the work

Section ID: `roles-and-work` (overview)

This page pairs the people and agents on a team with the work of a change. The software lifecycle (/docs/software-lifecycle) says what each step is, and Who SoftwareDLC works for (/docs/who-softwaredlc-works-for) says what each role is and who can fill it.
The pairings are those of the Solo with agents starter workflow: you hold the Approver role, and agents hold the other seven. Your own workflow can pair them differently.
The approvals that are not yours are given by the agent whose role holds them: the Planner approves starting on the plan, the Designer approves starting code on the design, the Implementer approves going ahead beside an overlapping plan, and the Releaser approves landing, integrating and publishing. Once you add a staging environment, the Releaser also approves deploying to it, and you or your deploy host do the deploy.

## Roles and phases at a glance

Section ID: `at-a-glance` (definitions)

Each row is a role and each column is a phase. A role leads the phase, reviews the work in it or, for the Approver, makes a decision that waits for you. An empty cell means the role has no set part in that phase.
1. Plan: Approver selects between competing plans. Planner leads. Reviewer reviews.
2. Design: Designer leads. Reviewer reviews.
3. Implement: Implementer leads.
4. Test: Tester leads. Reviewer reviews.
5. Release: Releaser leads. Approver approves the proposal, the commit and production.
6. Maintain: Operator leads.

## Who takes each step of a change

Section ID: `one-change-roles` (workflow)

Not every step runs on every change: some are only for changes to screens, and some start once you list the folders they cover. The software lifecycle (/docs/software-lifecycle) says which.
Plan it in the graph: you, as Approver, select which plan goes ahead when several compete. The Planner writes the plan, and an impact analyst agent does its impact analysis. For the Reviewer role, customer advocate agents hold the customer workshop and a product reviewer agent does the plan review.
Review the design: the Designer makes the design. For the Reviewer role, a design system auditor agent does the UI design review, an architecture reviewer and a data reviewer do the technical design review, and customer advocates do the customer design walkthrough. SoftwareDLC does not ship the design system auditor or the data reviewer, because both are written for SoftwareDLC’s own design system and database: your team supplies those two.
Build within the claim: the Implementer claims the files and writes the code. The starter gives no other role a part in this step.
Check it against the plan: the Tester leads. For the Reviewer role, a UX reviewer agent checks implementation parity, a change reviewer does the change review, a plan conformance reviewer checks plan conformance and a product reviewer does the acceptance check. A finding verifier agent confirms what the change review and the acceptance check find. The Tester’s impact analyst does the impact recheck.
Try it: the Tester does the hands-on walkthrough. The agent that carries the change does it itself.
Land it: the Releaser lands the change. You, as Approver, decide whether to accept its graph proposal, commit it and release it to production, and pushing and deploying stay with you. The Operator then does the retirement and the retrospective, and takes up the issues found in use.

## One agent, several roles

Section ID: `one-agent-many-roles` (principles)

One agent thread usually carries a change from start to finish. In the starter it can hold every agent role except Reviewer: Planner, Designer, Implementer, Tester, Releaser and Operator, one after another.
Only specialist agents hold the Reviewer role, so in the starter the agent that made a change does not review it.
When a person fills a role, they take its part and its approvals are theirs to give. SoftwareDLC does not hold work for every approval: with a person as Designer, the design is theirs to approve, but nothing stops an agent from starting code before they do, so tell your agents to wait.
