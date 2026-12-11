# Authoring-Layer Lowering Is Prospective

## Status

Accepted

## Context

[DR-032 Authoring-Layer Composition and Persistence Lowering](DR-032%20Authoring-Layer%20Composition%20and%20Persistence%20Lowering.md)
accepted a two-layer composition model for structural elements: a typed
authoring layer with `*Ref` operand wrappers, joined to the DR-031 persistence
layer by an idempotent `lower()` operation and bundle-level declaration
validation. Its consequences state that introducing those types is downstream
work that the record alone does not mandate.

`docs/dev/architecture.md` nevertheless restated that model as current
architecture under "Composition layering", using MUST language, a lowering
diagram, and working names such as `DataRangeRef` and `ClassExpressionRef`.
The code does not match. The axioms package has no `lower` function and no
`*Ref` classes. Operand fields use the package-defined annotated N3 aliases
that [DR-031 Standalone Structural Elements](DR-031%20Standalone%20Structural%20Elements.md)
requires. Roadmap release `0.10.0` (knowledge exchange and axiom-authoring
tools) can be met by creating and validating `StructuralElement` values
directly, so the roadmap does not need the mechanism either.

The authoring feature itself remains an intended capability: tools that create
graphs in terms of OWL 2 structural elements. The `*Ref` and `lower()`
mechanism is one candidate way to give nested operands typed composition. It
has a plausible use case, in agent-facing authoring of nested operand bodies,
and no release slot.

## Decision

Typed operand lowering is a prospective design and is not part of the current
intended architecture.

- Schema-facing operand fields on `StructuralElement` models use the bare
  annotated N3 aliases (`N3IRIRef`, `N3Resource`, `N3Node`,
  `N3ContextIdentifier`) under DR-031. The architecture MUST NOT describe
  `*Ref` wrappers, `lower()`, or bundle validation as current structure.
- The authoring feature is the creation and validation of `StructuralElement`
  values, followed by insertion of their RDF projection into dataset-backed
  state through the existing `as_triples` and `as_quads` contracts.
- The DR-032 mechanism (typed `*Ref` operand wrappers, discriminated authoring
  unions, idempotent `lower()`, and bundle validation) remains recorded as a
  candidate design. It is not rejected. It is referenced from the Knowledge
  Exchange use case in `docs/dev/prospective-use-cases.md`.
- Release `0.10.0` does not require `*Ref`, `lower()`, or bundle validation as
  exit criteria.
- DR-031 is unchanged and remains the authority for the persistence layer:
  shallow `as_triples`, owned `StructuralFragment` fields sharing the owner's
  `context`, and cross-axiom references expressed as node identities.

## Consequences

- The architecture and the code agree on the structural-element model, and the
  `doc_eval.md` finding that `lower()` is normative and unscheduled no longer
  applies to the revised documents.
- Development Agents MUST NOT add `*Ref` types or `lower()` to the axioms
  package as current schema. Operand fields stay bare N3 aliases.
- Adopting the mechanism later requires a new decision record that supersedes
  this one for that purpose, together with a named roadmap release.
- DR-032's decision text remains available as the design write-up for that
  later decision. Readers consult it as a candidate, and the architecture is
  the source for the current structure.
- Authoring tools in `0.10.0` have less compile-time operand-family
  discipline than DR-032 describes. Wrong-family operands surface as
  validation errors from the structural-element models and the dataset
  boundary, and not as typed-wrapper schema narrowing.

## Supersedes

- [DR-032 Authoring-Layer Composition and Persistence Lowering](DR-032%20Authoring-Layer%20Composition%20and%20Persistence%20Lowering.md),
  for its effect on the current intended architecture. The mechanism write-up
  is retained as a candidate design and is not rejected. DR-031 is not
  superseded.
