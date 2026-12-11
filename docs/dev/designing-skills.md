# Designing Skills

This report is for people who design or review Agent Skills libraries. It asks five questions that official format guides leave open: how to judge one skill on its own, how to judge it inside a library, which neighboring roles a new skill should expect in the wider skill ecosystem and leave alone, how that skill's wording stays valid whether those roles are mounted or not, and which hosts and applications will actually run it.

A later assessment can score an arbitrary skill set with the [analysis worksheet](#analysis-worksheet) at the end. That worksheet is the only section written as assessment criteria. The rest of the report is interpretive. It may mention a prospective skill library as a framing device. It does not prescribe a product inventory.

## Official baselines

The following sources already define the format and the first layer of authoring advice. This report links them and then discusses how widely used libraries go further. It does not restate the specification.

- The [Agent Skills specification](https://agentskills.io/specification) defines `SKILL.md`, frontmatter (`name`, `description`, optional fields), the optional `scripts/`, `references/`, and `assets/` layout, and three-level progressive disclosure.
- [Agent Skills best practices](https://agentskills.io/skill-creation/best-practices.md) add scope advice (one coherent job), a test for whether an instruction changes behavior, and guidance on when to move material out of the body.
- Anthropic's [planning and design guide](https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude/planning-and-design) starts from concrete use cases and groups skills into document or asset creation, workflow automation, and MCP enhancement. It also sketches rough success checks such as trigger rate and fewer user redirects.
- Anthropic's [authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) cover description craft, degrees of freedom, and keeping the body focused while supporting files stay on demand.

Those documents tell an author how to produce a valid, readable skill. They do not, by themselves, tell a reviewer how that skill should sit beside Superpowers, a grilling interview, a Vercel rule catalog, or a Deep Agents harness that already plans, reads files, and spawns subagents.

## Gold-standard corpus

"Gold standard" here means a library whose behavior is widely copied or widely installed, not a library with the most stars. The useful signal is what changes in the agent's trajectory: when it stops, what it refuses to reimplement, and how it hands work to the next skill.

| Source | What quality looks like there | Informs |
| --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | Production-shaped progressive disclosure: a short procedure in `SKILL.md`, heavy schemas and scripts only when a branch needs them (see `pdf`, `mcp-builder`, `skill-creator`) | A |
| [obra/superpowers](https://github.com/obra/superpowers) | A process suite that is installed across major coding harnesses (Claude Code, Cursor, Codex, and others). Skills form a gated lifecycle rather than a bag of prompts. Descriptions stay trigger-only. Discipline rules include rationalization counters | A, B, C, D, E |
| [mattpocock/skills](https://github.com/mattpocock/skills) | A split between user-invoked doors (`grill-me`) and a model-invoked interview primitive (`grilling`). Peers call the primitive; they do not copy it | A, B, C, D |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Small, job-specific skills, often paired with deterministic checks. Rule catalogs keep an index in the body and one file per rule | A, B, C |
| [langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) `SKILLS_PHILOSOPHY.md` | A skill earns its place only if removing it would change decisions or tool use. Adjacent topics consolidate. Distinct steps point at the skill that owns them | A, B, D |
| [Deep Agents skills documentation](https://docs.langchain.com/oss/python/deepagents/skills) and the Deep Agents Code built-ins | The Python SDK loads no skills unless the caller passes them. Planning, filesystem, and subagents are middleware. Deep Agents Code ships a few lowest-precedence built-ins (`skill-creator`, `remember`, plugin discovery, thread inspection) | C, D, E |

Two distinctions matter throughout. First, a coding-agent process suite such as Superpowers is an industry pattern for *layering* general work, even when its subject is software delivery. A domain library can learn the layering without copying the delivery process. Second, Deep Agents the library and Deep Agents Code the product do not ship the same skill surface. Assessments that treat "Deep Agents" as one bag of default skills will mis-place a prospective library.

## Subject A: judging a skill in isolation

Official guidance already requires a name, a description that says what the skill does and when to use it, and a body that is not a dump of every reference. The libraries above treat several further properties as part of whether the skill actually works.

### It earns its context

LangChain's skills philosophy states the sharpest version of this test: if deleting the skill would leave only a prompt to read the documentation, the skill should not exist. Official best practices ask whether the model would get the step wrong without the instruction. The expansion is to apply that test to the whole skill, not only to a paragraph. A prospective skill that restates a public spec, an API catalog, or a harness feature the agent already has fails the test even when the frontmatter is valid.

What belongs instead is durable judgment: a default, a tradeoff, a failure mode the model rationalizes away, or a sequence whose order matters. Anthropic's planning guide pushes authors to start from two or three use cases with a trigger, steps, and a result. That is a useful drafting habit. The gold-standard bar is stricter: those use cases should be ones the model mishandles without the skill.

### It is one job, with a trigger that matches that job

The Agent Skills best-practice note compares a skill to a function: too narrow and the agent loads several overlapping skills; too broad and activation becomes vague. Vercel's React skills illustrate a clean split that official docs do not spell out. Performance rules and composition or API-shape rules can share the word "React" and still stay distinct because each skill's description is about a different job. LangChain's philosophy adds the complementary rule: consolidate topics when the user is making one decision; split only when the second topic has its own recognizable trigger.

Descriptions in strong libraries are pointers, not summaries of the procedure. Superpowers documents this as a correctness issue, not a style preference. In `writing-skills` and its discovery notes, the `description` field is what the catalog always shows. If that field retells the workflow, models follow the summary and skip the body. The body is where gates, order, and exceptions live. Anthropic's authoring guide already says the description should include triggers. Superpowers adds that the description should not be a substitute for reading the skill.

Matt Pocock's libraries split description style by who may invoke the skill. A model-invoked skill needs a description rich enough that the model reaches for it. A user-invoked skill such as `grill-me` is reached by typing its name; a long trigger list in the description only competes with other skills for attention. Official docs rarely separate those two audiences. An isolated review should.

### Progressive disclosure is a behavior property

The specification's three levels (metadata, body, supporting files) are necessary and not sufficient. In [anthropics/skills](https://github.com/anthropics/skills), the PDF skill keeps a short path and a tool table in `SKILL.md` and leaves form-filling and reference material in sibling files and scripts. Vercel's React best-practices skill keeps a priority index in the body and one file per rule under `rules/`. LangChain's eval-engineering skill keeps the flow in the body and routes the reader to a reference only when that decision appears.

The expansion beyond the spec is the branch test from Pocock's writing guidance: material every activation needs stays in the body; material only some branches need waits in `references/`, `scripts/`, or `assets/`. Pointers say when to open the file ("read this if the response is not success"), not "see references." Scripts carry deterministic work so the model does not re-derive it, and only their output needs to enter context. That pattern shows up in both Anthropic document skills and Vercel tool-paired skills.

A related split is hot versus cold knowledge. Gotchas that contradict the model's habits belong in the body, because the model may never open the reference that contains them. Exhaustive catalogs, version-sensitive flags, and long schemas stay cold. LangChain's philosophy goes one step further for fast-moving APIs: do not freeze signatures in the skill; point at current docs, installed packages, or help text.

### Completion is observable

Pocock's writing guidance treats vague endings ("once you understand") as a failure mode. Strong skills end a step on something a reviewer can see: a file written, a check that failed then passed, a question the user answered, a claim backed by a command output. Anthropic's planning guide suggests measuring trigger rate and whether users have to steer the next step. Those metrics are rough, and the guide says so. They are still more useful than an untested claim that the skill "helps."

### Discipline skills need a form that matches the failure

When a skill encodes a rule agents skip under pressure, Superpowers does not rely on "prefer" language. `writing-skills` and `bulletproofing` match the form to the failure: an iron-law sentence for a rule that must not be negotiated, a table of excuses and what is actually true, and a red-flag list that sends the agent back to the start. Test-driven development, systematic debugging, and verification-before-completion in that repository are written this way because softer wording lost to rationalizations such as "this is too small to test" or "I'll verify after I claim success."

That pattern expands official "be specific" advice. Specificity without a counter to the model's usual excuse still loses. Not every skill needs a red-flag table. A skill that only applies a format, or that only indexes rules, can stay procedural. A skill that says "do not skip this gate" is incomplete if it does not name the excuses that skip the gate.

### Degrees of freedom stay calibrated

Anthropic's authoring guide already distinguishes high freedom (heuristics) from low freedom (fragile sequences). Gold-standard skills apply that inside one file: a recommended default, then an explicit escape when the user constrained the choice. Equal-weight menus ("you could also…") read as helpful and behave as indecision. LangChain's build-agent skill is an example of stating a default (start with Deep Agents for a new reasoning agent) while still honoring an explicit constraint to use a lower-level API.

## Subject B: judging a skill relative to a library

Isolation checks can pass and the skill can still be a poor member of a set. The question is whether the skill has a role, whether its trigger collides with siblings or with common third-party suites, and whether it hands work off or swallows it.

### Roles, not a flat list

Superpowers separates meta skills (`using-superpowers`, `writing-skills`, `diagnosing-superpowers`), a workflow chain (brainstorming, worktrees, plans, execution, review, finishing a branch), techniques that apply inside a phase (test-driven development, systematic debugging, verification before completion), and nested references that load only after a parent skill. Its writing guide names technique, pattern, and reference as types. A prospective library that publishes twenty top-level skills with the same shape is harder to route than a library that says which skills are entry points, which are phases, and which are depth.

The practical partition test used across these libraries:

- A new top-level skill needs its own discovery trigger and judgment that is wrong without it.
- A reference or sibling file fits when the material only makes sense after a parent skill is already active, or when it is long and optional.
- A short section fits when the point is a principle, a small table, or a default.
- A shared convention for one repository belongs in that repository's instructions (`AGENTS.md` or equivalent), not in a portable skill pack.
- A check a machine can enforce belongs in a script or a linter, not in prose the model may skip.

Pocock's out-of-scope notes add a compose-first test: if the behavior is "call these existing skills in order," it does not get a new skill. LangChain's philosophy says the same thing from the other direction: point at the skill that owns a distinct step; do not re-encode that step.

### Triggers have to partition the catalog

When several skills are visible at once, the model chooses from descriptions alone. Overlapping "use when building, planning, or debugging" lines cause the wrong skill to load or none to load. Vercel's split by job noun, and LangChain's rule that a description be broad enough to catch the class and specific enough to miss unrelated work, are the operational versions of that problem. Tuning a description to a single benchmark prompt, which LangChain's philosophy warns against, makes the skill look precise in one eval and collide everywhere else.

User-invoked and model-invoked skills also share a catalog in some harnesses and not in others. Pocock's invocation notes treat model-invoked skills as the ones peers may call, and user-invoked skills as doors a person opens. A user-invoked skill that calls another user-invoked skill tends to fail; it should call the model-invoked primitive instead. `grill-me` is only a door. The interview lives in `grilling`. That split is easy to miss if a reviewer only checks that each file is valid.

### Handoffs are typed

Superpowers does not say "consider the next skill." A design approval is a hard gate whose only next skill is writing a plan. A plan header names the required execution skill. A required background skill is a prerequisite, not a suggestion. LangChain's philosophy is milder but points the same way: when another skill owns the step, say so.

Soft cross-references ("you may also want") are appropriate for optional depth inside one skill. They are a weak way to compose a library. Agents treat them as optional, which is correct for a reference and wrong for a phase change.

### Process suites go first when they are present

Superpowers states an explicit priority: process skills first, then implementation or domain skills. Its bootstrap skill tells the agent to check for a relevant skill before clarifying questions or file reads, and its session hook injects that bootstrap so the catalog is not dead weight. User and project instructions still outrank skills. The suite does not claim to be the only skills an agent may have. It does claim the process layer.

A prospective library installed beside that suite, or beside a harness that already plans, should assume those process skills may already have run, accept their artifacts (a spec, a plan, a decision), and supply the domain step those artifacts do not contain. A domain skill that opens by re-running brainstorming, re-planning the whole effort, or restating a generic interview will fight a suite the user already trusts.

The roles those suites fill, and the jobs a domain skill leaves to them, are catalogued in [Subject C](#subject-c-the-skill-ecosystem). The sentences that keep a domain skill valid whether those roles are mounted or not are in [Subject D](#subject-d-wording-that-stays-agnostic).

### Suite size is part of quality

Practitioners who work with large public skill packs report trigger collisions and context spent on skills that never apply. LangChain's own repository consolidated many small skills into fewer jobs for that reason. A library can be excellent as a shelf and poor as a default mount. The review question is which three to five skills would be on for a typical task, and whether the rest are references, optional sources, or user-invoked.

Security is a library-level property as well. Public registries have shipped skills with unsafe shell instructions. Popularity is not a review. Any suite that bundles `scripts/` needs a human pass over those scripts before it is treated as trusted, including suites this report cites as behavioral examples.

### Declared non-goals

The cleanest complementary libraries say what they do not own. Superpowers keeps domain tools in separate plugins. LangChain's philosophy refuses skills that only route to documentation. Pocock refuses a new skill when composition already covers the behavior. A prospective domain library that publishes a non-goal list is easier to install beside those suites than a library that tries to be complete. Those non-goals are usually the external roles catalogued in [Subject C](#subject-c-the-skill-ecosystem).

## Subject C: the skill ecosystem

A production agent rarely has one skill pack. The roles below show up often enough that a new library should know what they already do, where they come from, and which jobs a new skill leaves to them. The same skill still has to make sense when a role is absent. How the wording does that is [Subject D](#subject-d-wording-that-stays-agnostic). Where the agent is actually running is [Subject E](#subject-e-deployments-and-applications).

### Planning

Two neighbors already break work into tasks. A domain skill that adds a third method for breaking any goal into tasks will ignore those neighbors or fight them.

Superpowers breaks work into a design, then a plan of small tasks, then execution with review. Its priority is process skills first, then implementation or domain skills. Deep Agents exposes `write_todos` through middleware whether or not any skill is loaded. That tool is a harness behavior. It is not a skill in the catalog.

The shape that cooperates is a domain procedure with explicit phases and done-conditions, written so an external planner can lift those phases into todos or into a Superpowers-style plan. The skill can say what a finished domain artifact looks like. It does not need to say how to manage a git worktree or how to schedule subagents for arbitrary coding work.

If a process suite already planned the work, the domain skill runs as the implementation step inside that plan. Without the process suite, the domain skill's own phases are still readable as a short plan a todo tool can mirror.

### User decisions

`grilling` and the thin `grill-me` door are the neighbor for decisions the user should make. `grill-me` only invokes the protocol. The protocol maps a design tree, asks the current frontier of questions with a recommended answer, separates facts (the agent looks them up) from decisions (the user makes them), and does not act until the user confirms. `triage` and `grill-with-docs` call that protocol rather than embedding a second interview.

A domain skill cooperates when it leaves genuine choices open instead of burying a guess in the first paragraph. Choices that compose well with this role:

- The user has not said whether a missing piece may be invented or must be supplied.
- The user has said they will supply a missing piece themselves.
- Several faithful options remain, and the skill's own default would be a guess.

If the user already said they will supply that piece, the skill waits, and an interview skill is a natural place for the user to provide it. If the user said nothing, an interview skill can ask before the domain skill invents a permanent name. Without the interview skill, the domain skill applies its documented default and continues. Cloning the design-tree interview inside the domain skill makes the two skills argue about who is asking.

A domain skill that only works when `grill-me` is installed is too coupled. A domain skill that ignores open decisions and always guesses is hostile to that stack. The wording that sits between those two is in [Subject D](#subject-d-wording-that-stays-agnostic).

Domain skills also leave `to-spec`, ticket splitting, and "implement the plan" to the process suite. Those skills consume artifacts. A domain skill can produce an artifact they can carry.

### Verification

Superpowers' `verification-before-completion` skill exists because agents declare success without looking. Deep Agents and IDE harnesses often have test runners, filesystem reads, or domain tools that can play the same role. A domain skill that ends with "produce the artifact and stop" is easier to combine with those neighbors when the last step names the evidence (a serialized file, a tool result, a check that failed) and treats a bare assertion as unfinished. It does not need its own generic debugging methodology if `systematic-debugging` or an equivalent may already be installed. It does need to say what "fixed" means in its own domain.

### Standing rules

Deep Agents documentation separates always-on memory from on-demand skills. Deep Agents Code's `remember` skill writes learnings into that memory or into a new skill. It does not perform a domain task. Project instruction files (`AGENTS.md` or the harness equivalent) outrank skills in Superpowers' priority list.

A prospective skill should not duplicate the standing rules of a repository. If a rule is true on every turn (house style, safety, identity), it belongs in memory or project instructions. If it is true only when a task type appears, it belongs in a skill. Capturing a new lesson can be left to `remember` or to the user. The domain skill does not need a second "write down what we learned" workflow unless capturing that lesson is the product.

### Authoring

Deep Agents Code's `skill-creator` and Superpowers' `writing-skills` are how many agents will create or edit skills. A library that follows the specification, keeps descriptions trigger-only, and keeps one-level references is easier for those authoring skills to validate and extend. A library that invents a private layout those tools reject will be "fixed" by them in ways the author did not intend.

### Rule catalogs

Vercel's skills are a common pattern when the job is "apply this project's rules" or "verify with a tool," with the catalog split so each file stays small. A rule catalog is an index plus disclosed rules. It is not a second planner. A prospective library whose job is a catalog should stay in that shape. A prospective library whose job is a domain procedure should not grow a second index of unrelated rules in order to look complete.

### How these roles are reached

The roles above are not all invoked the same way. Pocock's notes ask a skill to call another skill through the harness's skill tool, one skill per call, rather than pasting that skill's body. Superpowers uses explicit required-skill markers for phase changes. Deep Agents exposes `write_todos` as a middleware tool, which is not a skill name at all. Those differences are a wording problem, spelled out in [Subject D](#subject-d-wording-that-stays-agnostic). The host that provides the mechanism is in [Subject E](#subject-e-deployments-and-applications).

### Where a prospective library usually sits

Anthropic's three categories (assets, workflows, MCP enhancement) plus the gold-standard packs suggest where a new library usually sits:

| Niche | Examples already in the wild | What a new library adds |
| --- | --- | --- |
| Asset or format expertise | Anthropic PDF, documents, slides | How to produce or read one artifact type |
| Workflow that is the product | `skill-creator`, a coauthoring flow | A multi-step method users invoke on purpose |
| Tool or MCP enhancement | Builder skills, vendor review skills | Order of operations and defaults around tools the harness already exposes |
| Rule catalog | Vercel React rules | An index plus disclosed rules, not a second planner |
| Ecosystem judgment | LangChain build-agent | Which existing stack to use, then live docs for details |

A prospective domain library is in better shape when it can point at one of those rows and can name the roles in this subject as something it cooperates with. A library that tries to occupy those roles and a domain at the same time tends to duplicate harnesses users already chose. That is the non-goal list: planning, a generic interview, generic verification, standing repository rules, skill authoring, and a second rule catalog.

## Subject D: wording that stays agnostic

The neighbors in [Subject C](#subject-c-the-skill-ecosystem) are not dependencies. The domain skill stays the same file. What changes is whether a skill for that role is mounted. The file has to say enough that the neighbor can attach, and enough that the task still finishes when the neighbor is absent.

### Name the edge, then the fallback

A skill stays agnostic with role language plus a default.

- Name the open edge in role words: an unresolved user decision, a phase boundary, evidence still missing.
- Say to use a skill for that role when one is available.
- Say the fallback when it is not: ask once, or apply a documented default and say that the default was applied.

That is the graceful path. With `grilling` mounted, an open decision is something that skill can take. With only a notebook prompt, the same sentence is the cue to ask. With neither an interview skill nor a person waiting on a prompt, the documented default still runs.

A domain skill should not embed the neighbor's protocol. It should not paste a second planner, a second design-tree interview, or a second verifier into its body. It should not inline the neighbor's steps, and it should not `@`-load an entire third-party tree into context.

### A name is a hint, not a contract

Naming `grilling`, `write_todos`, or `verification-before-completion` inside the body helps only when a skill or tool by that name is mounted. It does nothing when the catalog uses a different name. Put the role sentence and the fallback first. A specific name beside them is an optional hint.

There is no shared phrase that makes every planner search for those other skills. Discovery uses each skill's own description in the catalog. Wording inside a skill body only matters after that skill is already loaded. Invocation syntax is per harness. Superpowers uses required-skill markers. Pocock's notes say to call the Skill tool, one skill per call. Deep Agents exposes `write_todos` as a middleware tool, not as a phrase in a skill file. A sentence that depends on one of those syntaxes is noise in the other two. The role sentence and the documented default are the portable part.

### What the sentences look like

Consider a domain task that sometimes requires a new term, a new parameter, or a new local convention. The skill text can stay the same across mounts:

- It names the open edge: a durable name has not been chosen.
- If an interview skill is available, that skill asks. If the user already said they will supply the name, the skill waits.
- If no interview skill is available, the skill asks once or applies its documented default and says that it did so.
- If a planner is available, the skill's phases and done-conditions are liftable into that plan. If it is not, those phases are still the procedure.
- Completion names the evidence. A bare assertion is unfinished whether or not `verification-before-completion` is installed.

None of those sentences require the domain library to ship a planner, an interview, or a verifier.

## Subject E: deployments and applications

[Subject C](#subject-c-the-skill-ecosystem) is the catalog of roles. This section is where an agent actually runs, and which applications mount the skills. A skill that reads cleanly beside those roles can still be awkward on a particular host if it assumes a tool or a prompt that host does not have.

### Deep Agents as a Python library

[Deep Agents skills documentation](https://docs.langchain.com/oss/python/deepagents/skills) is explicit: if `skills` is omitted, no skills load. `create_deep_agent` still provides a harness. Planning is a todo-list middleware tool. Filesystem tools (`ls`, `read_file`, `write_file`, and the rest) go through a pluggable backend. Subagents exist as a middleware capability; a general-purpose subagent can inherit the parent's skills when skills were configured, while a custom subagent does not inherit them unless it is given its own sources. Memory, when enabled, is always-on context such as `AGENTS.md`, which is a different channel from on-demand skills.

Skills in this runtime are files the backend can read. Sources are path prefixes. Later sources override earlier ones when names collide. `CompositeBackend` can mount one library at one prefix and another library at another. State backends need the files supplied for the thread; filesystem backends read what is already under the root.

For a prospective library, this ecosystem means: do not reimplement todos, generic file tools, or "spawn a subagent" as skills. Do write skills whose procedures use those tools. Do expect an empty skill catalog until someone passes `skills=`. Do keep names from colliding with skills the operator will also mount.

### Deep Agents Code

Deep Agents Code is a different surface from the Python SDK. It ships a small set of built-in skills at the lowest precedence, including `skill-creator`, `remember`, plugin discovery, and thread inspection. User and project skills override those names if they reuse them. `skill-creator` and `remember` are the host's copies of the authoring role and the standing-rules role in [Subject C](#subject-c-the-skill-ecosystem). Example skills in the Deep Agents repository (documentation lookup, web research, and similar) are examples, not defaults of `create_deep_agent`.

A prospective library aimed at a Research Agent or another runtime task is a different audience from `langchain-skills`, which teaches developers how to build LangChain applications. Both can be installed on one machine. Their descriptions should not fight over the word "agent."

### IDE and coding-agent harnesses

Superpowers is published for Claude Code, Cursor, Codex, Gemini CLI, Copilot CLI, OpenCode, and others, with a shared `skills/` tree and thin per-harness install and bootstrap. In those environments the agent often already has project instructions (`AGENTS.md`, `CLAUDE.md`, or the harness equivalent) that outrank skills, plus editor-native planning and edit tools that are not skills at all. The process suite and interview stack those harnesses may also have are the roles in [Subject C](#subject-c-the-skill-ecosystem), not a different procedure per IDE.

A prospective domain library here is a plugin or an extra source, not the session bootstrap. It should still trigger when the domain job appears after planning, and it should not require its own session-start hook unless it is offering a non-overlapping bootstrap. Multi-harness portability, as Superpowers practices it, means one skill text and small adapter notes, not a fork of the procedure per IDE.

### Analysis notebooks

An analysis notebook is an application. It mounts a chosen subset of skills and compares runs of the same task under different mounts. The skill text has to stay valid across those mounts, which is why the wording in [Subject D](#subject-d-wording-that-stays-agnostic) cannot require `grilling` to be present. One run may include it, and the next run may not. The comparison is only meaningful if the skill file itself did not change between those runs.

### Asking from a blocked notebook cell

When no interview skill is mounted, a notebook can still collect a decision by blocking the running cell until the person replies. In Jupyter, VS Code, and Cursor, `input()` blocks the cell, shows its prompt, and returns the reply as a string, so the same loop can sit in any of those notebooks. The Deep Agents thread stays in that cell: `result` is the latest `invoke` return, `config` carries the thread id, and `Command` is LangGraph's resume value.

```python
while True:
    if not result.get("__interrupt__"):
        break
    answer = input("Reply: ")
    result = agent.invoke(
        Command(resume={"decisions": [{"type": "respond", "message": answer}]}),
        config=config,
    )
```

`answer` is only what was typed. An empty reply is an empty string. Stopping the kernel raises `KeyboardInterrupt` and does not return a value.

That loop is host code. It belongs in the notebook, not in a skill. A skill that pasted it would bind itself to Deep Agents and a notebook kernel, which is the coupling [Subject D](#subject-d-wording-that-stays-agnostic) exists to avoid. The skill says that an open decision is asked, or that a documented default was applied. The application is what blocks and resumes. The loop is how that host asks when no interview skill is mounted. It is not a second interview beside one that is.

## Analysis worksheet

This section is the normative aid for secondary use. The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) **only in this section**. The preceding sections are a report, not a conformance profile.

Record the skill set under review, the date, which [Subject C](#subject-c-the-skill-ecosystem) roles are assumed present or absent, and which [Subject E](#subject-e-deployments-and-applications) hosts are in scope. Then fill the tables. A failing row needs a sentence of evidence, not only a mark.

### Per-skill isolation (Subject A)

For each skill, mark pass or fail.

| Criterion | Requirement |
| --- | --- |
| Earns context | The skill MUST change a decision, a tool choice, or a failure response that documentation alone would not change. |
| One job | The skill SHOULD cover one recognizable job. It MUST NOT be a router whose only content is links to other files. |
| Description | A model-invoked description MUST state when the skill applies and MUST NOT summarize the procedure so fully that the body can be skipped. A user-invoked description SHOULD stay a short human label. |
| Disclosure | Material every run needs SHOULD be in `SKILL.md`. Branch-only depth SHOULD be in `references/`, `scripts/`, or `assets/`, with a condition for when to open it. |
| Gotchas | Facts that contradict ordinary model behavior MUST appear in the body if skipping them changes the outcome. |
| Completion | Each major step SHOULD end on an observable condition. |
| Discipline form | A skill that forbids skipping a gate SHOULD include the usual rationalizations and the required recovery, not only a preference. |
| Defaults | The skill SHOULD state one default and the condition that escapes it. |

### Library-relative fit (Subject B)

| Criterion | Requirement |
| --- | --- |
| Role | Each skill MUST be classifiable as meta, workflow, technique, or reference. Nested techniques MUST NOT all be top-level skills. |
| Triggers | Descriptions in one mounted set MUST partition jobs. They SHOULD NOT rely on the same generic verbs (plan, implement, review, grill) unless that verb is the skill's actual job. |
| Compose-first | If the behavior is only "call these other skills," the library MUST NOT add another skill for it. |
| Handoffs | Phase changes SHOULD name the next skill and whether that hop is required. Optional depth MAY use a soft pointer. |
| Non-goals | The library SHOULD state which Subject C roles it does not replace. |
| Default mount | The intended always-on subset SHOULD be small enough that unrelated tasks do not pay for the whole shelf. |
| Scripts | Bundled scripts MUST be reviewed before the library is treated as trusted. |

### Ecosystem fit (Subject C)

For each role, record present or absent. Mark leave-alone as yes or conflict.

| Role | What to record |
| --- | --- |
| Planning | Domain phases and done-conditions MUST be liftable into an external plan or into `write_todos`. The set MUST NOT ship a second general planner. |
| User decisions | Open user decisions MUST stay explicit. The set MUST NOT embed a second interview protocol. |
| Verification | Completion MUST name evidence. The set SHOULD NOT claim success from narration alone, and SHOULD NOT ship a second generic debugging method. |
| Standing rules | Standing rules SHOULD stay out of skills. Task procedures SHOULD stay out of always-on memory. |
| Authoring | Layout and descriptions SHOULD remain valid under `skill-creator` and `writing-skills`. |
| Rule catalogs | A domain procedure MUST NOT grow a second general rule index. A library whose job is a catalog SHOULD stay an index plus disclosed rules. |
| Niche | Record which niche row in Subject C the set claims, and that it cooperates with the roles above. |

### Wording (Subject D)

| Criterion | Requirement |
| --- | --- |
| Role language | Open edges MUST be named in role words (an unresolved user decision, a phase boundary, or missing evidence). A vendor skill name alone MUST NOT be the only way the edge is named. |
| Fallback | When the role is absent, the skill MUST say to ask once or to apply a documented default and say so. |
| No embedded protocol | The set MUST NOT paste a neighbor's planner, interview, or verifier into the skill body. |
| Names are hints | A specific skill or tool name MAY appear beside the role sentence. The skill MUST still be usable when that name is not mounted. |
| Invocation syntax | The skill MUST NOT depend on one harness's invocation syntax, whether a required-skill marker, a Skill-tool call, or `write_todos` as a phrase. |

### Hosts and applications (Subject E)

| Question | What to record |
| --- | --- |
| Deep Agents SDK | Does the set assume `skills=` is passed, and does it avoid reimplementing todo, filesystem, and subagent middleware? |
| Deep Agents Code | Do names avoid accidental override of `skill-creator`, `remember`, plugin discovery, and thread inspection unless that override is intentional? |
| IDE harness | Is the set an extra source rather than a session bootstrap, with one skill text across harnesses? |
| Audience | Is the set for a runtime domain task, for people building agents, or for both, and do descriptions keep those audiences apart? |
| Notebook mount | If a notebook compares mounts, the skill text MUST stay valid when a Subject C role is absent. |
| Blocking ask | If the application blocks on `input()` or an equivalent, that loop MUST live in the application rather than in skill text. |

### How to read a score

A set is in good shape for secondary review when isolation rows pass, library-relative non-goals are written down, each Subject C role is marked present or absent and left to the ecosystem, Subject D wording is in place, and Subject E matches the hosts and applications in scope. Conflict on planning or on user decisions is the usual sign that the set tried to be a second harness.

## Shipped inventory

The packaged Research Agent skill library lives under [`rdflib-reasoning-middleware/src/rdflib_reasoning/middleware/skills/_bundled/`](../../rdflib-reasoning-middleware/src/rdflib_reasoning/middleware/skills/_bundled/). `RdflibReasoningSkillsBackend` serves that tree read-only at `/skills/rdflib_reasoning/`.

| Skill | Role | Job |
| --- | --- | --- |
| [`rdf-graph-extraction`](../../rdflib-reasoning-middleware/src/rdflib_reasoning/middleware/skills/_bundled/rdf-graph-extraction/SKILL.md) | Workflow entry | Represent explicit source claims as RDF and stop on a Turtle artifact |
| [`vocabulary-selection`](../../rdflib-reasoning-middleware/src/rdflib_reasoning/middleware/skills/_bundled/vocabulary-selection/SKILL.md) | Technique | Choose established terms with one bounded pass before minting |

Minting, bridging, Turtle delivery, and closed-vocabulary constraints are `references/` under those skills. They are not additional top-level skills. The library does not replace planning, interviews, generic verification, standing memory, or skill authoring.

## What this report is not

This report is not a catalog of skills for any one product, not a replacement for the Agent Skills specification, and not an installation guide for Superpowers, Matt Pocock's skills, Vercel skills, LangChain skills, or Deep Agents. Those projects remain the sources for their own procedures. This report only records how that behavior should change the way a new library is judged. The blocked-cell loop in Subject E is an illustration of host code, not a skill to copy into a library.
