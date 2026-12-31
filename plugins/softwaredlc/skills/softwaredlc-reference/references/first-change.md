<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# Your first change

Reference ID: `first-change` · Version: 2026-12-03 · Topics: workflow

Take one small change through the hosted app, click by click: create your account and join an organization, create a branch, edit the graph, open a pull request, have it approved, and merge it into main.

## Six steps to a merged change

Section ID: `six-steps` (workflow)

One small change, from a new account to main. Choose a step to go to its clicks.
1. Create your account and join: Confirm your email, then accept your invitation
2. Create a branch: Start it from main
3. Make one small change: Edit, save and commit
4. Open a pull request: From your branch into main
5. Review and approve: Someone else checks it
6. Merge into main: Your change is in

## Before you start

Section ID: `before-you-start` (workflow)

Create your SoftwareDLC account at /signup and confirm its email address before anyone invites you. An invitation sent to an address that has no account yet cannot be accepted, even after you sign up.
Ask an owner or admin of the organization for write access to the project. Ask for manage access instead if you will merge with Merge Commit in step 6. A seat alone grants neither.
Someone else with write access reviews and approves your pull request in step 5.
If a step is refused, the last section of How to use SoftwareDLC (/docs/how-to-use#if-refused) says why and what to do.

## 1. Create your account and join

Section ID: `join` (workflow)

1. Create your account at /signup and confirm its email address, before anyone invites you. If you already have an account, start at the next step.
2. Open the invitation email and follow its link, “Sign in to review the invitation before accepting it”. After you sign in it opens your Invites page (/invites).
3. Find the organization’s row and choose Accept. The “Accept invitation?” dialog shows the organization and project permissions you are offered; choose Accept again.
4. Open your Dashboard (/dashboard) and then the organization. Its Projects page lists the projects you can open.

## 2. Create a branch

Section ID: `branch` (workflow)

1. Open the project. The graph editor opens on main.
2. In the editor’s toolbar, open the Target Branch selector and type a short name for your change, such as `add-checkout-story`. Choose the row Create Target Branch "add-checkout-story".
3. The editor opens your new branch. A branch starts from the branch you have open, so create it while main is open.

## 3. Make one small change

Section ID: `edit` (workflow)

1. Select a node in the graph. Its panel shows the node’s name and its Description; add a sentence to the description. Or add a node from the Insert menu, such as Insert, then User Story.
2. Save your edits with File, then Save (⌘S).
3. Commit them with the Commit changes button in the toolbar, or with File, then Commit. In “Create Commit”, write a Message that says what changed and why, and choose Create. Review shows the change before you commit it.

## 4. Open a pull request

Section ID: `pull-request` (workflow)

1. In the toolbar, set Target Branch to main and Source Branch to your branch.
2. Choose the Create pull request button in the toolbar, or Git, then Create Pull Request.
3. The “Create Pull Request” dialog reads From your branch into main. Give it a Title and choose Create Pull Request.

## 5. Review and approve

Section ID: `review` (workflow)

1. The reviewer opens the project’s Pull Requests tab and then the pull request. It opens in the editor, compared with main, with the pull request panel beside the graph.
2. If the panel offers Prepare, the reviewer chooses it: it saves the automatic decisions for this comparison. Every conflict, and every other item that both branches changed differently, needs a decision before approval. Open the Data tab beside Graph, select each item marked Conflict or Needs a decision, and choose Source or Target, or combine the two with Merge or Keep both changes where that is offered.
3. The reviewer chooses Approve. The panel counts approvals against those required, such as Approvals: 1/1; the project’s branch rules set how many approvals a merge needs.
An approval holds for this exact comparison. A new commit to either branch makes it stale, and the pull request must be approved again.

## 6. Merge into main

Section ID: `merge` (workflow)

1. In the pull request panel choose Merge, or Git, then Merge Pull Request.
2. In “Merge Pull Request”, choose Fast-Forward to keep a linear history, or Merge Commit to record an explicit merge commit. Fast-Forward is offered only when the pull request can fast-forward main. When only Merge Commit is offered, you need manage access: ask an owner or admin of the organization for it. Choosing either merges at once.
3. The panel shows Merged. Open main to see your change.
