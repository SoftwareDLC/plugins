# Evaluation Lane Routing

Use the smallest useful role family. Most runners require producer-owned input,
but a compatible existing artifact satisfies that dependency without spawning
its producer again.

| Trigger                                                                              | Producer                                                    | Runner or consumer                |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------- | --------------------------------- |
| UI, navigation, permissions, or customer workflow                                    | `customer_world_curator`                                    | `customer_simulator`              |
| Meaningful implementation checkpoint or confirmed coverage gap                       | `regression_case_producer`                                  | `regression_runner`               |
| Graph mutation, retry, offline, reconciliation, concurrency, or multi-tab            | `stateful_sequence_producer`                                | `stateful_adversary`              |
| Query, loading, layout, rendering, caching, or large-data behavior                   | `performance_workload_producer`                             | `performance_runner`              |
| Auth, authorization, billing, dependency, external input, or trust boundary          | `threat_scenario_producer`                                  | `security_reviewer`               |
| Large diff, repeated ownership friction, or structural audit                         | `change_pressure_producer`                                  | `maintainability_auditor`         |
| Full architecture review, boundary/layering change, or verified architecture concern | `architecture_scope_producer`                               | `architecture_reviewer`           |
| New product brief, detailed product review, or verified product concern              | `product_crafter`                                           | `product_reviewer`                |
| Cluster of verified reusable lessons                                                 | `product_learning_producer`                                 | `productization_scout`            |
| UI styling, theme tokens, shared components, or design-system drift                  | `design_system_scope_producer`                              | `design_system_auditor`           |
| New or changed user journey, flow consistency, or accessibility in use               | `ux_journey_producer`                                       | `ux_reviewer`                     |
| Missing behavioral evidence                                                          | Shared planner `test_gap_planner`; then regression producer | Relevant runner                   |
| Impact analysis (plan) or impact recheck (commit) phase step                         | Shared role `impact_analyst`                                | —                                 |
| Schema, grants, RLS, migration, or backfill; technical design review phase step      | Shared role `data_reviewer`                                 | —                                 |
| Plan review or acceptance check phase step                                           | Plan or acceptance charter from the coordinator             | `product_reviewer`                |
| Customer workshop or customer design walkthrough phase step                          | `customer_world_curator` (organization and its roles)       | `customer_advocate`, one per role |
| Plan conformance phase step, once implementation is done                             | Shared role `plan_conformance_reviewer`                     | —                                 |
| Change review phase step; any commit range before it lands, its default first lane   | Shared role `change_reviewer`, by depth (below)             | `finding_verifier`                |
| Public copy: any part of the workflow's `public-site` record, or release notes       | Shared role `public_claims_reviewer`, surfaces in prompt    | `finding_verifier`                |
| Legal text, licences, notices, or code that handles personal data or payment         | Shared role `legal_flagger`, surfaces in prompt             | `finding_verifier`                |
| Material, disputed, security, or blocking candidate finding                          | Originating producer/runner evidence                        | `finding_verifier`                |

These roles come from the project or, in Claude Code, from this plugin, and a
project's role of the same name comes first. A role neither provides is not run; report it
as an omission. In Claude Code each role is a subagent with the hyphenated
name: the project's own (`change-reviewer`), or this plugin's, which carries
the plugin's prefix (`softwaredlc:change-reviewer`).
Producer registration in a run does not authorize finding ingestion. Producers
return candidate artifacts to the coordinator, which remains responsible for
validation, fingerprinting, persistence, and runner resumption.

Until durable catalog commands exist, record lookup and candidate-artifact
synthesis as manual. A runner must still receive an explicit run-local artifact
ID, version, and content hash; never pass mutable prose as an implicit artifact.

The project's phase steps are due on every change that writes source, whatever
its risk tags: run them as their step requires and record each with
`sdlc-agents status step --review <kind>`.

`change_reviewer` is the smallest useful cohort for a commit range: the
local equivalent of a pull request review, which every other family adds to.
Scale it by the change's risk:

- **Quick**: one `change_reviewer` with no lens, for a small change with no
  risk tag (docs, copy, an additive change behind a flag).
- **Standard**: two in parallel, lenses `logic` and `failure paths`, for an
  ordinary behavior change.
- **Deep**: three in parallel, lenses `logic`, `failure paths`, and `state
and concurrency` (or `contracts` when the change alters a signature, schema,
  exit code, or file format a reader depends on), for a risky change: a
  migration, a trust boundary, a coordination or promotion tool, a large diff,
  or a change a manager reviews for another thread. Add the
  `stateful_sequence_producer` → `stateful_adversary` family when the change
  writes shared state and an isolated environment is ready.

Verify every candidate the reviewers report with `finding_verifier` before it
counts: one verifier without a lens for low and medium findings, and three
lenses (`reproduction`, `source`, `baseline`) for high and critical ones,
whose votes decide the status as the
[verification table](finding-schema.md#verification) says. A finding whose
status comes out `preexisting` is a `preexisting_defect`: it goes to its owner
and never counts against the change under review.

A later round of review on the same change names the earlier rounds' run IDs
and reviewed heads, so the reviewer reviews only the new commits and repeats
no finding. After three rounds that each found new defects, stop reviewing
line by line and raise the approach with the thread instead.

Do not run every role on every change. Run maintainability, architecture,
product, and product learning by scope or cadence. Run the design-system
family for UI-styling checkpoints and the UX family for changed journeys or by
cadence; `ux_reviewer` needs the same isolated environment as
`customer_simulator`, except in a Journey review ([isolation](isolation.md)). Run `public_claims_reviewer` when a change touches any
part of the workflow's `public-site` record (pages, READMEs, listings, public
docs, plugin skills, installed rules) and `legal_flagger` when it touches legal text, licences, or how personal
data or payment is handled, and both before a public release; neither writes or
approves text, and a human lawyer decides legal questions. Use a stronger
model for a lane only when hidden coupling, trust boundaries, or difficult
verification justify it.
