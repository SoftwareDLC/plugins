<!-- Generated from the SoftwareDLC public reference corpus. Do not edit. -->
# What SoftwareDLC is

Reference ID: `what-is-softwaredlc` · Version: 2026-12-03 · Topics: overview, value, mental_model

SoftwareDLC is a connected Software Development Lifecycle (SDLC) system. This page covers the value it provides across product and engineering work, how to reason in it, and its release status (Beta).

## One graph, many views

Section ID: `one-graph` (overview)

Your software's intent, design, code and change history are connected in one system graph. Each view of it answers one kind of question.
One system graph: Intent, design, code references and change history, connected
Product view: What it does, and who it serves
Story path: How someone reaches a goal
C4 view: How the system is built
API view: What each interface promises
Data flow: Where data is read and written
Change comparison: What a branch would change

## System purpose

Section ID: `system-purpose` (overview)

SoftwareDLC keeps product intent, system design, implementation structure, and change history connected.
Durable relationships live in one system graph and are projected into focused views for different roles.
Teams use it the way they work: people can do the work themselves, or direct AI agents that do most of it.

## Ready for an agentic lifecycle

Section ID: `agentic-lifecycle` (overview)

We expect AI agents to do more and more of the software lifecycle, and SoftwareDLC is built for that. It supports an Agentic Software Development Lifecycle (A-SDLC): agents carry out most of the work in every phase, and people direct the work and approve what reaches production.
Agents read the same graph people do. In the hosted app their changes arrive as a proposal on a branch that people review and accept; on your machine you review an agent's graph edits with `sdlc workspace diff`.
SoftwareDLC's coordination engine, the `@software-dlc/agents` package (`sdlc-agents`), runs on your own machine and automates the core of an agentic development lifecycle (ADLC): it tracks what each agent is doing, tells an agent when another is changing the same files, and lands their work one change at a time through a checked queue.

## How to reason in SoftwareDLC

Section ID: `reasoning-principles` (principles)

Model durable claims rather than every incidental detail.
Prefer meaningful relationships; keep labels, classification, and ownership as metadata when they are not semantic edges.
Keep semantic identity separate from presentation, layout, filters, and projections.
Honor the project’s document authority; connect source, tests, and runtime evidence to graph claims without silently superseding accepted requirements.
Use bounded projections to answer focused product, story, architecture, interface, data-flow, or change questions.
Keep AI and human proposals isolated until validation, comparison, and explicit user acceptance.

## Product value

Section ID: `product-value` (principles)

Continuity preserves why a capability exists, who it serves, how it is implemented, what changed, and what evidence supports acceptance.
AI agents use the same explicit model as people rather than inventing a separate private representation.
The graph may begin sparse and become richer as durable claims emerge through every phase: plan, design, implement, test, release, and maintain (see The software lifecycle, /docs/software-lifecycle).

## Release status: Beta

Section ID: `release-status` (boundaries)

SoftwareDLC is in Beta: it is pre-release software, not a generally available product.
Skills, tools, the graph schema, and this reference can still change between versions.
SoftwareDLC should not yet be described as generally available or production-ready, its Terms and Privacy Policy as legally approved final policy, or the product as carrying compliance, certification, or enterprise assurances.
