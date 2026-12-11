# System Features Target and Roadmap Rebalance

## Status

Accepted

## Context

[DR-034 Roadmap Rebalance OWL Substrate Before Inference Middleware](DR-034%20Roadmap%20Rebalance%20OWL%20Substrate%20Before%20Inference%20Middleware.md)
set the post-`0.4.0` order: the OWL 2 RL and structural-axiom substrate, then
inferred-content traversal and text representation, then Research Agent
inference middleware, then OWL integration, import, and authoring, with a
stable core at `1.0.0`. It described `0.4.0` and `0.5.0` as complete RDFS and
complete OWL 2 RL coverage.

The shipped profiles are narrower than those sentences. `PRODUCTION_RDFS_RULES`
omits informative ids `rdfs4a`, `rdfs4b`, `rdfs6`, `rdfs8`, `rdfs10`, and
`rdfs13`. The repository OWL 2 RL profile limits list expansion and rejects
literal-subject conclusions from `dt-type2`, `dt-eq`, and `dt-diff` under the
default RDF 1.1 policy. Specification-complete coverage is still a target, and
it is not what those releases delivered.

The architecture now opens with a System Features catalog: structural elements
and axiomatization, RDFLib inference, LangChain middleware, and vLLM
interoperability shims. That catalog is a more accurate statement of the
intended system than the older outline. The specification that follows was
still the pre-catalog body, including a proof-evaluation harness and remote
provider retrieval written as current architecture.

[DR-006 Derivation Logging and DirectProof Reconstruction](DR-006%20Derivation%20Logging%20and%20DirectProof%20Reconstruction.md)
places proof evaluation interfaces in middleware. The harness is a research
evaluation use case. Proof reconstruction and proof rendering are part of the
inference substrate and stay there.

Item 1.2 of the catalog ("built-in natural language translation"), the
prospective procedure titled "Axiom Traversal", and the `0.6.0` text bullet
name one feature in three ways. The feature is agent-facing prose rendered
from structural elements. The lift from RDF to those elements is a different
operation, `axiomatize`.

## Decision

The System Features catalog is the target system. The specification is grouped
under that catalog.

- **Axiom Rendering** is the agent-facing prose feature. The proposed
  operation is `describe_subgraph`: render structural elements as prose using
  labels, CURIEs, and deterministic fallbacks, without changing the structured
  payload. Structural traversal remains `axiomatize`. Release `0.6.0` keeps
  inferred-content traversal and residue policy, and its text work implements
  Axiom Rendering.
- `0.4.0` and `0.5.0` shipped the production RDFS profile and the repository's
  forward-chaining OWL 2 RL profile. Specification-complete coverage of the
  informative RDFS rules and of the OWL 2 RL profile limits named above is
  release `0.11.0`, after `0.10.0` and before `1.0.0`.
- The proof-evaluation harness is not current architecture. It remains the
  Proof Authoring and Exchange use case. Release `0.8.0` keeps the
  asserted-and-inferred OWL integration demonstration and does not require
  the harness. This narrows the DR-006 bullet that places proof evaluation
  interfaces in middleware. `DirectProof` reconstruction is unchanged.
  DR-006 remains superseded by DR-007 for the proof model.
- Skills for ontology extraction and vocabulary selection are part of release
  `1.0.0`.
- Vocabulary & Ontology Indexing and vLLM interoperability shims (a contextual
  embedding interface and preservation of reasoning) are target capabilities.
  Graph-level embeddings, Graph Inference Layers, learned reasoners, and
  backward chaining stay post-`1.0.0` research tracks.
- Local graph import and provenance stay release `0.9.0`. Remote provider
  retrieval stays a post-`1.0.0` roadmap track and is not current
  architecture.
- The order from DR-034 is otherwise preserved: OWL substrate before
  inference middleware, then integration, import, and authoring, then the
  stable core. Prospective use cases remain non-authoritative planning input
  under
  [DR-029](DR-029%20Prospective%20Use%20Cases%20as%20Non-Authoritative%20Planning%20Input.md).

`docs/dev/roadmap.md` is the delivery-scope document for this sequence.

## Consequences

- Development Agents read section 3 as the target catalog and section 4 as
  the specification. Shipped behavior and `0.11.0` completeness are different
  claims.
- `0.6.0` has one name for its prose work. `axiomatize` is not that work.
- The proof harness is no longer a `0.8.0` exit criterion. Proof rendering
  stays an inference-group capability.
- Skills for ontology extraction and vocabulary selection are in `1.0.0`.
- Remote provider retrieval is specified only on the post-`1.0.0` roadmap.

## Supersedes

- [DR-034 Roadmap Rebalance OWL Substrate Before Inference Middleware](DR-034%20Roadmap%20Rebalance%20OWL%20Substrate%20Before%20Inference%20Middleware.md),
  for its release sequence and its completeness claims about `0.4.0` and
  `0.5.0`. The OWL-substrate-before-inference-middleware order, the
  non-authoritative role of prospective use cases, and the post-`1.0.0`
  deferral of remote retrieval, Graph Inference Layers, learned reasoners,
  and backward chaining are preserved.
