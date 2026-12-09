# Prospective Use Cases

This document records research-facing use cases that this repository may support
directly or enable through downstream systems. It is a planning input, not a
commitment to implementation scope.

Authoritative scope remains in [architecture.md](architecture.md) and
[roadmap.md](roadmap.md). Development Agents MAY cite this document when
explaining motivation, identifying future dependencies, or deciding whether a
roadmap item should be split, deferred, or rephrased. Development Agents MUST NOT
treat this document as overriding architecture, roadmap, decision records, or
source code.

## Planning Role

Use this document to preserve the shape of long-horizon ideas while keeping the
near-term roadmap honest. A prospective use case can influence release planning
when it reveals a shared foundation, an ordering dependency, or a risk that would
make an earlier feature harder to integrate later.

The current planning implications are:

- Structural traversal (`axiomatize`) is core infrastructure, not merely a
  convenience around OWL 2 serialization.
- Axiom Rendering (`describe_subgraph`) is the agent-facing prose rendered from
  those structural elements.
- OWL 2 RDF mapping and OWL 2 RL inference SHOULD remain adjacent in roadmap
  planning so inferred triples can be lifted back into structural
  representations.
- Provenance is a cross-cutting concern for graph import, knowledge exchange,
  proof evaluation, and memory-oriented use cases.
- Remote retrieval, graph embeddings, learned inference layers, backward
  chaining, and subagent packaging SHOULD remain post-core enhancements unless
  a concrete experiment pulls them forward.

## Use Case Index

| Use case | Planning posture |
| --- | --- |
| [Graph Inference Layers](#graph-inference-layers-gils) | Post-core research expansion |
| [Agent Knowledge Exploration](#agent-knowledge-exploration) | Core structural representation driver |
| [Graph Embeddings](#graph-embeddings) | Post-core research expansion |
| [RDF Graph Extraction](#rdf-graph-extraction) | Current and continuing middleware driver |
| [Remote Knowledge Retrieval](#remote-knowledge-retrieval) | Post-core retrieval expansion |
| [Knowledge Exchange](#knowledge-exchange) | Core post-structural capability |
| [Deductive Memory](#deductive-memory) | Later memory architecture driver |
| [Backward-Chaining Inference](#backward-chaining-inference) | Post-core reasoning expansion |
| [Proof Authoring and Exchange](#proof-authoring-and-exchange) | Proof and evaluation driver |
| [Packaging Experiments](#packaging-experiments) | Non-monotonic adoption experiments |
| [On-Retraction Callbacks](#on-retraction-callbacks) | Post-core reasoning expansion |

## Graph Inference Layers (GILs)

A Graph Inference Layer (GIL) is a learned graph-processing layer trained for
rule-learning tasks over RDF graphs. Conceptually, it approximates or replaces a
forward-chaining inference engine inside a larger machine-learning system. A GIL
could be pretrained over RDF graph tasks, transplanted into a larger network,
and optionally frozen to create a contract boundary between network segments.

This is not core infrastructure for the pre-`1.0.0` roadmap. It becomes more
tractable after the system can generate closure datasets, provide stable graph
or axiom ordering, and evaluate inferred output against formal reasoners.

### Edge Prediction GILs

Goal: train a network to produce inference closures over RDF graphs.

Procedure:

1. RDF statements are represented as a sequence of embedded triples, for example
   embeddings of N-Triples tokens.
2. The network produces a sequence of embedded triples containing the closure.
3. The embeddings are decoded into RDF statements.
4. The output sequence represents the input graph plus inferred statements.

RDF graphs have set semantics, so training should not rely on one canonical
statement order. Dataset generation MAY use shuffled traversals to augment graph
order. A permutation-invariant loss such as
[Set Cross Entropy](https://arxiv.org/abs/1812.01217) is a promising match for
this rule-learning scenario.

### Training GILs for Known Rules

For a known rule set, a symbolic inference engine can generate supervised
training data. Input statements are copied to an output buffer as they are fed
to the engine. Whenever the engine produces inferred triples in response to a
new input statement, those triples can be shuffled and appended to the output
buffer. The final output buffer should contain the deductive closure over the
input graph.

Dependencies:

- Deterministic closure generation for selected rule profiles
- Stable graph serialization and ordering utilities for evaluation
- Dataset generation tools that can preserve or vary statement order

### Training GILs for Unknown Rules

For an unknown rule set, the input and output graphs may be arbitrarily ordered
subject to structural constraints:

1. All input graph statements appear in the output graph.
2. Input graph statements preserve their relative order inside the output graph.
3. The output graph sequence MAY interleave inferred statements between
   subsequences of input statements.

Dependencies:

- Graph comparison and containment utilities
- Order-aware dataset generation
- Evaluation methods that separate stated triples from inferred candidates

### RDFLib GIL Reasoner

A GIL reasoner would be an alternative to the RETE engine. It would take learned
embedding, decoding, and prediction models. As triples are added to a graph, they
would be supplied to the GIL engine, and predicted triples would be materialized
into the output model.

Planning posture: post-`1.0.0` research expansion. This should not block the
symbolic inference, structural traversal, or middleware roadmap.

## Agent Knowledge Exploration

Agents can read RDF triples and RDF serializations, but this often forces them
to reconstruct structural intent from low-level statements. OWL 2 RDF mappings
are a common example: a single logical construct may require correlating several
triples and identifiers. Axiomatization reduces this cognitive load by lifting
graph content into structured objects that can be serialized, validated, and
rendered as prose.

### Axiom Rendering

Goal: produce an agent-readable description of an ontology or graph.

Procedure:

1. A graph is axiomatized with `axiomatize` into structured concepts.
2. The structured concepts are sorted into a stable order.
3. `describe_subgraph` renders each concept as text using labels, CURIEs, and
   deterministic fallback identifiers.
4. `describe_subgraph` supplies the resulting text to an agent or another
   downstream consumer.

Planning implications:

- Structural traversal (`axiomatize`) SHOULD be planned as a core capability.
  It is the lift from RDF into structural elements.
- Axiom Rendering (`describe_subgraph`) SHOULD be planned as the prose. It
  uses graph labels and vocabulary metadata when available, and stays
  deterministic when labels are missing.
- Stable ordering is part of the representation contract, not just formatting.
- Traversal SHOULD work over graphs containing inferred triples, even when the
  inference profile is incomplete.

## Graph Embeddings

Graph embeddings use a stable textual representation of a graph or subgraph as
input to text-oriented embedding, retrieval, or classification systems. This is
not a near-term core feature, but it depends heavily on Axiom Rendering.

### Graph Representation for Embeddings

Goal: represent ABox data and relevant TBox context as an embedding-ready text
document.

Procedure:

1. A graph or subgraph is selected.
2. Referenced TBox background data is included when needed.
3. The graph is axiomatized into structured elements.
4. The structural elements are sorted into a stable order.
5. The stable text representation is passed to a text processing model.

Dependencies:

- Structural traversal over ABox and TBox content
- Axiom Rendering for the embedding-ready prose
- Explicit graph or subgraph selection policy
- Optional inference over selected graph content

### Graph Retrieval

Goal: retrieve graph content by embedding its structural text representation.

A retrieval system may associate both a graph artifact and its rendered text with
the same vector. Retrieval may return full graph documents, embedded subgraphs,
or ranked documents based on matched embedded subsets. If retrieved context is
used by a GIL or another graph-level consumer, the retrieved RDF statements can
be appended to the existing graph sequence because RDF graph semantics are set
oriented.

Planning posture: post-core enhancement after graph import, provenance, and
stable structural representation are available.

### Graph Classification

Goal: classify graphs or subgraphs through their stable text representation.

The structural text representation can be supplied to a text classification
model. This should be treated as an enabled downstream use case rather than a
core repository milestone unless a concrete experiment requires it.

## RDF Graph Extraction

RDF graph extraction interprets unstructured or semi-structured documents as RDF
graphs. This requires identifying source concepts, choosing target vocabulary
terms, and deciding when local vocabulary creation is warranted.

Planning implications:

- Dataset middleware remains a central Research Agent capability.
- Vocabulary middleware remains important for grounded term selection.
- Structural traversal and Axiom Rendering can support extraction by exposing
  relevant background ontology context.
- Extraction workflows SHOULD remain experimentally controllable through
  middleware composition.

This use case is already represented by the baseline, dataset, and vocabulary
notebook series. It should continue to inform middleware ergonomics, validation,
and evaluation.

## Remote Knowledge Retrieval

Remote knowledge retrieval imports RDF from external providers into
dataset-backed state. It is distinct from vocabulary middleware, which exposes
pre-indexed local vocabulary definitions for term discovery and validation.
Retrieval performs remote RDF import and entity resolution, and it depends on
local graph import and provenance rather than defining a separate import path.

Goal: bring provider RDF and site metadata into a controlled graph with
inspectable provenance, and resolve entities through an explicit pipeline.

Procedure:

1. Retrieval middleware loads remote RDF into a controlled graph or dataset
   context.
2. Imported content carries provenance for origin, import method, and owning
   context.
3. Entity resolution identifies the target entities and returns schema-visible
   outputs.
4. The caller uses the imported graph through the same dataset session as
   manual updates and inference.

Planning implications:

- Providers MAY include DBpedia and, later, Wikidata.
- Retrieval MAY extract structured site metadata such as embedded JSON-LD from
  HTML pages.
- Retrieval results SHOULD reuse the graph-import and provenance contracts
  rather than defining provider-specific import semantics.
- Provenance and entity-resolution outputs that cross the runtime boundary
  SHOULD be `GraphBacked` structures rather than ad hoc dictionaries or
  transport-specific payloads.
- The entity-resolution pipeline MAY be a sequence of tools or a dedicated
  subagent with a constrained prompt and structured output. Inputs and outputs
  stay explicit, inspectable, and controllable for experiments.
- Retrieval SHOULD be enabled or disabled by inclusion of retrieval middleware,
  and it SHOULD compose over dataset middleware on the same dataset-session
  boundary.

Planning posture: post-`1.0.0` expansion after local graph import and
provenance exist. Roadmap section 15.1 is the delivery track.

## Knowledge Exchange

Knowledge exchange is multi-channel interchange between RDF graphs, structured
axioms, prose, proof objects, and schema-driven payloads. The same knowledge may
need to be supplied as RDF serialization, typed structural elements, generated
text, or a combination of these forms.

Goal: allow agents and tools to create, validate, store, and serialize structured
knowledge.

Procedure:

1. Middleware exposes an interface for creating structural elements or repeated
   knowledge patterns.
2. The interface validates the structure and checks grounding, provenance,
   citations, or trust metadata when available.
3. The agent adds the resulting content to a dataset through a controlled
   interface.
4. The dataset or selected subgraph is serialized as RDF, structural objects,
   prose, proof payloads, or other target output types.

Planning implications:

- Knowledge exchange depends on structural traversal and Axiom Rendering.
- Provenance should be modeled as a general capability, not only as remote
  retrieval metadata.
- Common patterns such as `skos:Concept` and `prov:Derivation` MAY eventually
  deserve structural helper models even when they are not OWL 2 mapping
  constructs.
- Append-only or time-sliced modeling patterns MAY become important for memory
  and trust workflows.
- Authoring of nested operands MAY later use typed operand wrappers (`*Ref`),
  an idempotent `lower()` operation, and bundle validation, as recorded in
  [DR-032](./decision-records/DR-032%20Authoring-Layer%20Composition%20and%20Persistence%20Lowering.md).
  [DR-035](./decision-records/DR-035%20Authoring-Layer%20Lowering%20Is%20Prospective.md)
  keeps that mechanism out of the current architecture.

Planning posture: core post-structural capability, currently expected after OWL
system integration and graph import/provenance baselines.

## Deductive Memory

Deductive memory treats an RDF dataset as agent memory that can be reasoned over.
Long-term, episodic, short-term, and blackboard memory architectures may all use
RDF-backed state with different persistence and access policies.

Goal: allow memory-backed agents to store atemporal facts, infer consequences,
and expose those consequences through traversal, retrieval, or explanation.

Planning implications:

- Memory support SHOULD build on dataset middleware rather than bypassing it.
- Inference-enabled datasets may materialize deductions eagerly or answer
  selected questions through query-time inference.
- Axiomatization and graph embeddings should automatically benefit from enabled
  reasoners.
- Memory architecture should remain a later capability until dataset,
  inference, structural traversal, and provenance contracts are stable.

## Backward-Chaining Inference

Backward-chaining inference answers queries without necessarily materializing all
consequences. This resembles query-time reasoning systems such as Apache Jena's
LP rule engine and can support eventual hybrid reasoning architectures.

Planning implications:

- Backward chaining is a post-core reasoning expansion.
- It should not interfere with the forward-chaining RETE/JTMS substrate.
- If introduced, it SHOULD compose with proof/explanation and structural
  traversal contracts rather than creating a separate explanation universe.

## Proof Authoring and Exchange

Proof authoring lets agents construct formal proof payloads directly, rather
than relying entirely on stock reasoning engines. Proof exchange lets those
proofs be validated, serialized, evaluated, and reused across tools.

Goal: represent generated, reconstructed, or agent-authored reasoning in a
schema-driven proof format backed by graph content where appropriate.

Planning implications:

- `DirectProof` remains the common proof interchange format for baseline work.
- Middleware MAY validate proof payloads against graph content, provenance, and
  expected structure.
- Agent-authored proof steps may go beyond stock engine derivations, but they
  should still be inspectable and evaluable.
- Proof serialization and exchange should stay separate from proof rendering.

### Proof Evaluation Harness

Goal: interrogate a formally expressed agent rationale.

Evaluation can support fine tuning, hallucination detection, grounding checks,
and critique workflows. Proofs may be backed by RDF graph content, expected
claims, provenance records, or other structured context.

Planning posture: reusable evaluation infrastructure should remain incremental.
The initial harness should stay narrow, while later proof authoring and exchange
work can broaden the evaluation contract.

## Packaging Experiments

Subagent packaging is an adoption experiment rather than a monotonic feature
milestone. It may improve usability or performance for specific workflows, and
it may also add overhead, fragmentation, or premature abstraction. Skills for
ontology extraction and vocabulary selection are part of release `1.0.0`.

Planning implications:

- Subagent packaging MAY be evaluated for bounded workflows such as retrieval,
  axiom authoring, proof critique, or structural summarization.
- The experiment SHOULD be measured against concrete use cases before it
  becomes committed architecture.
- Evaluation may result in adoption, partial adoption, or rejection.

Planning posture: post-core or use-case-driven experimental track for subagent
packaging.

## On-Retraction Callbacks

Callbacks are executed as a rule consequent which naturally supports triggering
external systems based on monotonic reasoning. This is a rich integration
feature that enables real-world applications to get more value from their RDF
data.

Truth management allows us to retract statements as well recursively prune
deductions that required the statements as support.
In other words, we "undo" the reasoning that would have happened if the
retracted statements had only just been added to the graph.

The inference engine remains logically sound, but the conditions that led to
a callback being invoked may no longer be satisfied.
In non-monotonic systems that depend on TMS retractions, the ability to use
callback integration now includes unmitigated risk where they cannot cleanly
respond to this change of inferred state.

This gap is intentional under
[DR-005](./decision-records/DR-005%20RETE%20Consequent%20Partitioning%20and%20Retraction%20Compatibility.md):
callbacks are observational consequents outside JTMS support bookkeeping.
Following `v1.0.0`, we may wish to close this gap by either modifying our
existing callbacks to allow an "undo" operations, or by introducing a new
callback type.

Planning implications:

- Predicates and callbacks may not be the only hooks types afforded to the engine.
- A new consequent type like `RetractionCallbackSchedule` may need to be introduced
- TMS records will likely need to be modified to associate retraction callbacks and retraction logic will need to invoke them.
