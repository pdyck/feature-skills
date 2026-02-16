# Phase 2: Deep Dive (Focused Analysis)

**Goal:** Extract the architectural essence from the best 5-8 repositories.

**Output:** `research/{feature-name}/deep-dive-notes.md`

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
1. Use GitHub MCP to read the key implementation files (start with README, then core source files)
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
Must be actual code from the repo, not rewritten. NOT boilerplate.]

**What's non-obvious:** [Something surprising or counter-intuitive about this approach]

**Strongest at:** [What this approach handles particularly well]

**Weakest at:** [Where this approach struggles or adds complexity]

3. Return the completed notes as your final message. Include nothing else.
```

### Execution pattern

1. Launch sub-agents in batches of up to 4 (parallel)
2. As each returns, append its notes to `research/{feature-name}/deep-dive-notes.md`
3. If a sub-agent fails or returns incomplete notes, retry with more specific file paths

### Rules for structured notes

- The **essential code pattern** is the most important field. It must be concrete enough that an agent could use it as a structural reference when generating implementation code.
- Code snippets must come **from the actual repository**. Do not rewrite into a different framework.
- The **"Files read"** field is mandatory — it's the research trail.
- If the sub-agent can't find the core implementation files, it should note what it found and what was missing.

## Cross-Repository Synthesis

After ALL repository notes are collected, the main agent (not a sub-agent) appends a synthesis section to `deep-dive-notes.md`:

```markdown
## Cross-Repository Synthesis

### Universal Patterns
[What do ALL good implementations share, regardless of approach?
These become the "must-have" elements in the skill.]

### Key Decision Points
[Where do implementations diverge, and what drives the choice?
These become the decision framework in the skill.]

### Anti-Patterns
[What do bad implementations (discarded in survey) have in common?
These become warnings in the skill.]
```

Focus on:
- **Universal patterns**: Present in every good implementation. These are non-negotiable architectural elements.
- **Key decision points**: Where approaches diverge. For each, note what factors drive the choice (scale, team size, complexity).
- **Anti-patterns**: What bad or discarded implementations had in common. Be specific — reference where you saw the problem.

## Deep-Dive Notes Template

The complete `deep-dive-notes.md` file should look like:

```markdown
# Deep Dive Notes: {Feature Name}

## Repository Analysis

---

### {owner/repo1}
[structured notes from sub-agent]

---

### {owner/repo2}
[structured notes from sub-agent]

---

[... more repos ...]

## Cross-Repository Synthesis

### Universal Patterns
...

### Key Decision Points
...

### Anti-Patterns
...
```
