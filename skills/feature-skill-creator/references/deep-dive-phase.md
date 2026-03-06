# Phase 2: Deep Dive (Focused Analysis)

**Goal:** Extract the architectural essence from the best 5-8 repositories — not just what the code does, but how it integrates into a real application and how you'd build it from scratch.

## Select Repositories

From each cluster identified in Phase 1, pick 1-2 implementations that are:
- Most complete and production-quality
- Best documented or most readable
- Most representative of the approach

Total: 5-8 repositories across all clusters.

## Analyze via Sub-Agents

**Launch one sub-agent per repository.** This is critical for context management — each sub-agent works with only one repo's code, then returns structured notes.

### Sub-agent prompt template

Copy and customize this for each repository:

```
Analyze the repository {owner/repo} for its {feature} implementation.

**Research context:**
- Feature being researched: {feature description}
- This repo represents the "{cluster name}" approach
- Language filter: {from research brief}

**Your task:**
1. Read the key implementation files. Start with the README to understand the
   project, then read at least 2-3 core source files that implement the central
   abstraction. The README tells you what the project does; the source files
   tell you how it works architecturally. You need both.
2. Extract structured notes in EXACTLY this format:

### {owner/repo}

**Repo:** https://github.com/{owner/repo}
**Files read:** `file1`, `file2`, `file3`

**Approach in one sentence:** [Core architectural decision]

**Key abstractions:**
- [Abstraction 1]: [What it does, how it relates to others]
- [Abstraction 2]: ...

**Essential code pattern** (10-30 lines):
[The snippet FROM THIS REPO that captures the architectural essence —
the core interface, the main decision point, the central abstraction.
Must be actual code from the repo, not rewritten. NOT boilerplate.
Prefer code that shows what a developer using this approach writes
(config, route setup, middleware registration) over library internals
they never touch. If both matter, show the consumer-facing pattern first.]

**Integration pattern:**
[How is this wired into a real application? Show the middleware, hook,
decorator, or service injection that connects this to the request lifecycle.
If this is a library, look for example apps or integration guides that
show real usage — not just standalone API calls. This is often the hardest
part to figure out from a README alone, and the most valuable for someone
implementing the pattern.

Include a mermaid sequence diagram showing the interaction between key
actors (user, app, library/service, external system). Keep to 4-8
participants/steps. If the repo doesn't have one, draft it from the
code you read.]

**Build order:**
[If you were implementing this approach from scratch, what would you build
first? Look at the repo's structure, getting-started guide, or tutorial
for clues. List 4-6 ordered steps.]

**MVP scope:**
[What is the minimum viable version of this approach? What can you skip
in v1 and add later? Distinguish between "need this to ship" and
"nice to have eventually."]

**What's non-obvious:** [Something surprising or counter-intuitive about this approach]

**Strongest at:** [What this approach handles particularly well]

**Weakest at:** [Where this approach struggles or adds complexity]

3. Return the completed notes as your final message. Include nothing else.
```

### Execution pattern

1. Launch sub-agents in batches of up to 4 (parallel)
2. Accumulate returned notes from each sub-agent
3. If a sub-agent fails or returns incomplete notes, retry with more specific file paths

### Rules for structured notes

- The **essential code pattern** must be concrete enough that an agent could use it as a structural reference when generating implementation code.
- The **integration pattern** is equally important — it shows how the library/pattern connects to a real application's request lifecycle, not just how to call its API in isolation.
- Code snippets must come **from the actual repository**. Do not rewrite into a different framework.
- The **"Files read"** field is mandatory — it's the research trail. It must include at least 2-3 source files beyond the README. If "Files read" lists only READMEs or config files, the analysis is too shallow.
- The **build order** should reflect what you'd actually implement first, not the order files appear in the repo. Look for getting-started guides, tutorials, or migration docs as clues.
- The **MVP scope** should be granular enough to be actionable. If the approach serves multiple distinct variants (different protocols, different deployment modes), split MVP by variant.
- If the sub-agent can't find the core implementation files, it should note what it found and what was missing.

## Cross-Repository Synthesis

After ALL repository notes are collected, the main agent (not a sub-agent) performs a cross-cutting analysis:

### Universal Patterns
What do ALL good implementations share, regardless of approach? These become the "always do this" elements in the skill.

### Key Decision Points
Where do implementations diverge, and what drives the choice? For each, note what factors determine the right answer (scale, team size, complexity, compliance requirements). These become the decision framework in the skill.

### Anti-Patterns
What do bad implementations (discarded in survey) have in common? Be specific — reference where you saw the problem. These become warnings in the skill.

### Implementation Ordering
Across all approaches, is there a common build order? (e.g. "everyone starts with the data model, then the core check function, then the enforcement layer.") This becomes the implementation roadmap in the skill.
