# LangChain Ecosystem Update

## Purpose

This document audits the current middleware approach for RDF-focused agent workflows against:

- LangChain custom middleware guidance
- LangChain prebuilt middleware guidance
- Deep Agents customization and middleware stack guidance

Primary goals in scope:

1. Establish a standard stack of complementary middleware for "model stuff as RDF"
2. Position the system to adopt `MemoryMiddleware` and `SkillsMiddleware`
3. Support usage of RDF middleware as a subagent capability in larger systems
4. Reduce reinvention and align with framework-native best practices

## Documentation Reviewed

- [LangChain custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom)
- [LangChain prebuilt middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
- [Deep Agents customization (middleware)](https://docs.langchain.com/oss/python/deepagents/customization#middleware)
- [Deep Agents middleware module reference](https://reference.langchain.com/python/deepagents/middleware)
- [LangGraph `add_messages` reducer semantics](https://reference.langchain.com/python/langgraph/graph/message/add_messages/)
- [LangChain `ExtendedModelResponse` reference](https://reference.langchain.com/python/langchain/agents/middleware/types/ExtendedModelResponse)
- [LangChain docs index (`llms.txt`)](https://docs.langchain.com/llms.txt)

Note from LangChain docs pages: they explicitly recommend starting discovery from `llms.txt` when surveying current docs.

## Current Repository State (Observed)

### Middleware Responsibilities

- `DatasetMiddleware`
  - Tool capability surface for RDF dataset operations
  - Namespace/vocabulary policy enforcement in tool paths
  - Continuation-mode effects and reminder policy interactions
- `RDFVocabularyMiddleware`
  - Vocabulary inspection/listing tools
  - Additional anti-loop tool-call controls
- `ContinuationGuardMiddleware`
  - Tool-transcript repair and provider-shape guards
  - Continuation orchestration (`normal`, `finalize_only`, `stop_now`)
  - Provider-adjacent reminders/system-message merge logic

### Notebook Agent Construction Path

The relevant notebooks are built with `create_deep_agent(...)` (Deep Agents), not direct hand-rolled `StateGraph(...)` construction:

- `notebooks/demo-dataset-middleware.ipynb`
- `notebooks/demo-vocabulary-middleware.ipynb`
- `notebooks/demo-vocabulary-middleware-ext.ipynb`
- `notebooks/demo-baseline-ontology-extraction.ipynb`

Implication: Deep Agents default middleware are in play unless explicitly overridden.

## Key Findings

### 1) You are partially duplicating framework capabilities

Deep Agents already includes a default stack with important robustness components (including `PatchToolCallsMiddleware`, summarization, and others in the standard stack). Some custom transcript-healing and continuation behavior overlaps with capabilities that upstream middleware can already provide.

### 2) Hook-role boundaries are the main source of fragility

LangChain's model strongly separates:

- node hooks for stateful control flow and updates
- wrap hooks for request/response interception

Most recent failures were reducer/update conflicts around message deletion semantics, which are far easier to trigger when message surgery is done via node-hook state updates.

### 3) Reducer semantics are first-class architecture constraints

`add_messages` is not imperative mutation; it is reducer merge logic. `RemoveMessage` of a non-existent id raises hard failures. This explains stale/duplicate delete crashes and reinforces that message-shape canonicalization should be done at provider-bound request time.

### 4) Current middleware boundaries are too coupled for future Memory/Skills integration

Dataset/vocabulary/policy/orchestration behaviors are tightly intertwined. This increases risk when introducing `MemoryMiddleware` and `SkillsMiddleware`, where independent state channels and clear authority boundaries become critical.

### 5) Subagent readiness requires capability contracts, not only prompt patterns

To be safely reusable as a subagent, the RDF stack needs clear tool and state contracts with minimal dependence on outer stack ordering and accidental middleware interactions.

## Recommendations

### A) Define a standard stack with explicit layering

Recommended order (outer to inner):

1. Deep Agents default middleware (retain unless deliberately replaced)
2. Generic resilience middleware from LangChain prebuilt set (retry/fallback/context editing), if needed
3. RDF capability middleware (`DatasetMiddleware`, `RDFVocabularyMiddleware`)
4. RDF policy/orchestration middleware (`ContinuationGuardMiddleware`)
5. Provider adapter middleware (only if model-specific quirks remain)

Rationale: keep framework-level concerns at framework layers, and RDF-specific concerns in RDF layers.

### B) Restrict message-shape canonicalization to wrap hooks

- Keep transcript/provider-shape normalization in `wrap_model_call`/`awrap_model_call`
- Keep node hooks (`before_model`/`after_model`) focused on mode transitions, jumps, and non-conflicting state writes
- Avoid node-hook `RemoveMessage` for transcript surgery when an equivalent provider-bound request repair path exists

### C) Use prebuilt middleware for generic concerns

Adopt prebuilt middleware for:

- model/tool retry
- fallback
- context editing/summarization
- limits

Keep custom middleware focused on RDF-specific semantics and policy.

### D) Prepare Memory/Skills integration as separate concern channels

- Add Memory/Skills only after stack boundaries are stabilized
- Reserve state-key namespaces by concern (example: `rdf_*`, `continuation_*`, `memory_*`, `skills_*`)
- Do not reuse continuation keys for unrelated control decisions

### E) Create a subagent packaging contract

For RDF-as-subagent:

- expose a minimal tool set
- define expected input/output schema
- forbid hidden dependence on outer middleware side effects
- include deterministic failure semantics for invalid transcript/tool states

## Critique of Goals, Scope, and Feasibility

### Goal: "Avoid reinvention as much as possible"

Feasible and correct. However, avoiding reinvention does not mean removing all custom middleware. It means:

- custom code only for RDF-specific policy/capability gaps
- generic resilience and context mechanics delegated to built-ins/defaults

### Goal: "Use MemoryMiddleware and SkillsMiddleware for RDF specialization"

Feasible, but should be staged. Memory/skills can improve dynamic specialization, but they increase interaction complexity with existing orchestration and state reducers. Introducing them before hardening current boundaries likely increases instability.

### Goal: "Use RDF middleware as subagent in larger systems"

Feasible and high leverage. But current design needs stricter contracts and reduced cross-middleware coupling first.

### Scope Risk

Current scope spans:

- capability tools
- policy constraints
- transcript repair
- provider compatibility
- orchestration mode transitions
- (future) memory and skills
- (future) subagent packaging

This is too broad to evolve safely without explicit layering and test gates.

## Proposed Phased Plan

### Phase 1: Stabilize boundaries (now)

- Keep transcript repair/provider-shape normalization at wrap boundary
- Remove remaining reducer-fragile message surgery paths in node hooks
- ~~Keep temporary diagnostics until notebook confirmation is stable~~ (OpenAI transcript REMOVEME diagnostics removed after demo reruns.)

### Phase 2: Normalize stack and reduce custom complexity

- Adopt prebuilt retry/fallback/context editing where applicable
- Retain custom middleware only for RDF-specific logic
- Document stack order as a project-level invariant

### Phase 3: Introduce memory/skills safely

- Integrate `MemoryMiddleware` and `SkillsMiddleware` with scoped state keys
- Add integration tests for interactions with continuation and dataset policies

### Phase 4: Package RDF as subagent capability

- Publish explicit subagent contract (tools, schema, state)
- Add dedicated integration tests for parent-agent orchestration

## Audit Rubric (Proposed)

Use this rubric for every middleware change (score each 0-2; total 20):

1. **Hook-role correctness**
   - 0: mixed/unclear responsibilities
   - 1: mostly correct with exceptions
   - 2: strict node-vs-wrap discipline

2. **Reducer safety**
   - 0: conflicting message/state writes possible
   - 1: mitigated but still brittle
   - 2: explicit reducer-aware strategy, no stale delete risk

3. **Framework leverage**
   - 0: custom logic duplicates built-ins
   - 1: partial use of built-ins
   - 2: built-ins used for generic concerns; custom only where necessary

4. **State isolation**
   - 0: shared keys/mutation risks
   - 1: partial namespacing
   - 2: clear state namespaces and ownership

5. **Middleware order clarity**
   - 0: undocumented/implicit
   - 1: partly documented
   - 2: explicit order contract and rationale

6. **Subagent readiness**
   - 0: hidden coupling to outer stack
   - 1: partial contract
   - 2: clear capability contract and deterministic behavior

7. **Memory/skills readiness**
   - 0: likely key/conflict collisions
   - 1: identified but unmitigated
   - 2: scoped integration plan + tests

8. **Observability quality**
   - 0: poor/no diagnostics
   - 1: temporary-only diagnostics
   - 2: actionable permanent invariants and traceability

9. **Test coverage depth**
   - 0: unit-only, no graph-level checks
   - 1: partial integration tests
   - 2: graph-level regression tests for known failure classes

10. **Operational safety**
    - 0: likely provider/runtime regressions
    - 1: moderate risk
    - 2: controlled fail-closed behavior and validated recovery paths

## Suggested Immediate Actions

1. Adopt this stack and hook-role boundary as documented policy.
2. ~~Keep and then remove temporary REMOVEME diagnostics only after successful notebook reruns.~~ Done: OpenAI tool→user transcript REMOVEME logging was removed from `ContinuationGuardMiddleware` after successful dataset and vocabulary demo reruns.
3. Add an internal "middleware contract" section in architecture docs that codifies:
   - hook responsibilities
   - reducer-safe message update rules
   - stack order
4. Prioritize Phase 2 before introducing memory/skills.
