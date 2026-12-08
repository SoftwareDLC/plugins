# Scenario Commons

Use shared immutable scenario artifacts to keep producer and runner agents from
retheorizing the same customer, product, graph, workload, or operation.

## Artifact lineage

```text
customer world
  -> lifecycle snapshot
  -> operation case
  -> expected delta or workload
  -> execution
  -> observation
  -> finding
```

A customer world identifies one synthetic customer building a specified product
for specified users in an explicit industry. Lifecycle snapshots preserve the
world's accumulated requirements, decisions, graph, code/test assumptions,
bugs, improvements, customers, and team shape over time.

## Catalog-first workflow

1. Describe the needed artifact kind, domain constraints, coverage gap, parent
   artifact IDs, and acceptance criteria.
2. Search for an exact or compatible immutable artifact. During the manual
   phase, include the project's tracked scenario fixtures, if it has any.
3. Reuse the matching artifact when it satisfies the request.
4. On a genuine miss, ask the matching producer role to create or extend the
   nearest artifact:
   - customer world or lifecycle: `customer_world_curator`
   - operation case and expected delta: `regression_case_producer`
   - stateful operation model: `stateful_sequence_producer`
   - performance workload: `performance_workload_producer`
   - threat scenario: `threat_scenario_producer`
   - maintainability change pressure: `change_pressure_producer`
   - product charter for a new brief or existing product: `product_crafter`
   - product-learning candidate: `product_learning_producer`
5. Have the coordinator validate, fingerprint, store, and return the stable
   artifact ID before resuming the runner.

Until deterministic catalog and request commands exist, report this process as
manual and store derived artifacts only in the allocated run directory. A
tracked source fixture is reusable input, not a content-addressed runtime
artifact: the coordinator must still bind its derived artifact to the exact
checkpoint and calculate its content hash. Never write a pretend durable
catalog or modify an SDLC sidecar.

## Tracked customer-world source fixtures

A project may keep customer worlds as tracked source fixtures: a contract with
a lifecycle resolver, a catalog of the fixtures, and the worlds themselves.
Find them with a read-only search before asking a producer for a new one.

Lifecycle snapshots store zero or more stage-local graph additions and inherit
their predecessor snapshot. Resolution combines that lineage and then applies
the referenced graph scenario's prerequisite closure. A snapshot may advance
customer context without changing the graph. This permits later branching
without duplicating the accumulated customer or product graph.

Keep the outer customer using SDLC separate from the target users represented
inside the product graph. A customer simulator receives both identities and one
resolved lifecycle snapshot; it does not manufacture either layer itself.

## Required provenance

Every artifact must identify:

- Stable ID, schema version, content hash, and parent IDs.
- Producer, source checkpoint, evidence sources, and assumptions.
- Product, industry, lifecycle stage, actors, and relevant graph snapshot.
- Confidence and epistemic status: `hypothetical`, `evidence_backed`,
  `observed`, or `verified`.
- Intended consumers and acceptance criteria.

Hypothetical industry or customer expectations are exploration inputs, not
real customer evidence, regulatory guidance, or compliance certification.

## Role separation

- Producers are read-only. They search and return one candidate artifact or a
  compatible reuse result; they do not write catalog state.
- Runners require the selected artifact's stable ID, schema version, and content
  hash. They record observations without changing the artifact.
- Producers are valid run-manifest roles but are not finding contributors.
- Only `finding_verifier` may append a canonical verification verdict.

## Oracle separation

- A producer may define an expected delta only when it cites an authoritative
  behavior source or labels the delta as hypothetical.
- A runner records observations without rewriting the expected artifact.
- A material mismatch requires independent verification before it blocks
  readiness.
- Do not assign the same agent to synthesize, execute, and verify one material
  case.
