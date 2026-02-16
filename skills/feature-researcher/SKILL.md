---
name: feature-skill-researcher
description: "Use this skill when the user wants to create a 'feature skill' — a reusable, stack-agnostic architectural blueprint distilled from open source implementations. Triggers include: requests to research how a pattern is implemented across repositories, build a skill/blueprint for a subsystem (e.g. RBAC, billing, notifications, multi-tenancy), survey open source approaches to a problem, or create implementation guides from real-world code. This skill orchestrates the research, analysis, and synthesis process. It produces a feature skill document that can later be combined with a project's CLAUDE.md to generate one-shottable implementation plans."
---

# Feature Skill Researcher

A meta-skill for building architectural feature skills from open source research.

## What This Skill Does

Senior engineers build systems by recognizing patterns across implementations they've seen before. This skill automates that research process: it surveys how a feature or subsystem is implemented across many real-world repositories, extracts the structural patterns, and compresses them into a reusable skill document.

The output — a **feature skill** — is not a tutorial, a template, or an implementation. It's a condensed architectural blueprint: the core abstractions, the key design decisions, concrete code patterns from real repositories, and the tradeoffs between approaches. When combined with a project's codebase context (via CLAUDE.md or similar), a feature skill enables an agent to produce a detailed, one-shottable implementation plan.

## Critical: Stack Neutrality

**Feature skills are stack-agnostic architectural blueprints. They must NOT be tailored to any specific project, framework, or ORM.**

The entire value of a feature skill is reusability. A skill about RBAC should be useful whether the target project uses Prisma, Drizzle, TypeORM, or raw SQL. A skill about file storage should work for Express, Fastify, or Next.js.

Stack adaptation happens at **plan generation time** (when the skill is combined with a project's CLAUDE.md), never at **research time**.

Rules:
- Code snippets come from the reference repositories or are written as idiomatic, framework-specific examples from those repos — NOT rewritten into a hypothetical target stack
- If the user specifies a language preference for research (e.g., "focus on TypeScript repos"), that filters which repos you survey — it does NOT mean the skill output should be tied to a specific TypeScript framework
- If the current working directory contains a project, IGNORE its stack when writing the skill. The skill describes architectural patterns, not implementations in your ORM
- When in doubt, use pseudocode or the reference repo's actual code

## Environment & Repository Setup

This skill is designed to run inside a dedicated skill library repository, not inside a client project. This prevents context contamination.

### Using a produced skill in a project

When you want to apply a feature skill to a specific codebase:

1. Copy the skill file into the project (or reference it via path)
2. Ensure the project has a CLAUDE.md describing its stack, conventions, and structure
3. Prompt the agent: "Using the [feature] skill, create an implementation plan for [specific need]"

The agent then adapts the architectural patterns to the project's concrete stack. This is where framework-specific code gets written.

## Prerequisites

This skill works best with code search tools available:

| Tool | Purpose | Priority |
|------|---------|----------|
| **grep.app MCP** | Search code patterns across ~1M public repos | High — primary discovery tool |
| **GitHub MCP** | Repo search (stars, topics, language), file access | High — quality filtering + deep reading |
| **Web search** | Find blog posts, ADRs, documentation | Medium — supplements code research |
| **context7 MCP** | Fetch library/framework documentation | Low — useful for understanding integration patterns |

Without MCPs, the skill still works but requires the user to provide repository URLs or code samples manually.

**Important:** You MUST actually use these tools to survey repositories. Do not synthesize a skill from training data alone. The value of this process is in discovering how real, current codebases implement the pattern — including approaches and details that may not be in your training data. If no code search tools are available, tell the user and discuss alternatives (they provide repo URLs, or you use web search to find repos and web_fetch to read them).

---

## The Research Process

The process has three phases: **Survey** (broad, shallow), **Deep Dive** (narrow, deep), and **Synthesis** (compress into skill). Each phase produces a written artifact that persists in the `research/` directory.

### Phase 1: Survey (Broad Discovery)

**Goal:** Find 20-30 candidate repositories and identify 4-6 distinct approaches to the problem.

**Output artifact:** `research/{feature-name}/survey-notes.md`

**Step 1 — Frame the research brief.**

Work with the user to define:
- The feature or subsystem to research (e.g., "role-based access control," "event-driven notifications," "multi-tenant data isolation")
- Language filter, if any (e.g., "focus on TypeScript repos") — this is a research filter, NOT a skill output constraint
- Any known implementations to include as starting points
- Specific concerns or constraints to investigate (e.g., "how do people handle dynamic permissions?", "does anyone do row-level security well?")

**Step 2 — Discover candidate repositories.**

Use code search tools to find implementations. Run multiple searches with varied queries to cover different naming conventions and approaches:

```
# Example: Researching RBAC implementations in TypeScript
grep.app: "hasPermission" language:TypeScript
grep.app: "checkAccess" language:TypeScript
grep.app: "PolicyEngine" language:TypeScript
grep.app: "canUser" language:TypeScript
GitHub: "rbac OR permissions OR authorization" language:TypeScript stars:>500
GitHub: topic:authorization language:TypeScript
```

Search strategy:
- Start with **function/class names** that signal the pattern (these are more specific than topic searches)
- Follow with **repository-level searches** filtered by quality signals (stars, recent activity)
- Look for the pattern in **different architectural contexts** — standalone libraries, framework middleware, full applications
- Try **3-5 meaningfully different queries** — don't just rephrase the same thing

**Step 3 — Shallow scan each candidate.**

For each promising repository, read just enough to classify it:
- README and project description
- Directory structure (where does the relevant code live?)
- The core file(s) that implement the pattern (usually identifiable from file names or imports)

Extract a **one-line classification** per repo:
```
repo: oso-hq/oso — Polar-based policy engine, declarative rules, separate policy language
repo: casbin/node-casbin — Model-conf approach, PERM metamodel, adapter pattern for storage
repo: stalniy/casl — Ability-based, MongoDB-style conditions, framework-agnostic
```

**Step 4 — Cluster approaches.**

Group repositories by architectural approach, not by surface features. You're looking for fundamentally different ways to decompose the problem. Typical clusters:

- Different **core abstractions** (policy engine vs. role hierarchy vs. attribute-based)
- Different **enforcement points** (middleware vs. decorator vs. query-level)
- Different **storage strategies** (code-defined vs. database-driven vs. external service)

Discard repositories that don't add a meaningfully different perspective. Aim for **4-6 distinct clusters** with 2-3 representative repos each.

**Step 5 — Write survey-notes.md.**

Save the survey results to `research/{feature-name}/survey-notes.md`:

```markdown
# Survey: {Feature Name}

## Research Brief
- Feature: ...
- Language filter: ...
- User constraints: ...

## Search Queries Executed
- `grep.app: "hasPermission" language:TypeScript` → N results, M relevant
- `GitHub: topic:authorization stars:>500` → N results, M relevant
- ...

## Candidates (with classification)
1. owner/repo — one-line classification
2. owner/repo — one-line classification
...

## Clusters Identified
### Cluster A: [Name]
Repos: repo1, repo2, repo3
Core idea: ...

### Cluster B: [Name]
Repos: repo4, repo5
Core idea: ...

## Selected for Deep Dive
- repo1 (Cluster A) — reason for selection
- repo4 (Cluster B) — reason for selection
...
```

This artifact is the research trail. It proves the survey happened and makes it possible to revisit or expand the research later.

---

### Phase 2: Deep Dive (Focused Analysis)

**Goal:** Extract the architectural essence from the best 5-8 repositories.

**Output artifact:** `research/{feature-name}/deep-dive-notes.md`

**Step 6 — Select repositories for deep reading.**

From each cluster, pick the 1-2 implementations that are:
- Most complete and production-quality
- Best documented or most readable
- Most representative of the approach

**Step 7 — Extract structured notes per repository.**

For each selected repository, produce exactly these fields:

```markdown
### [owner/repo]

**Repo:** https://github.com/owner/repo
**Files read:** `src/auth/policy.ts`, `src/middleware/permissions.ts`, `test/auth.test.ts`

**Approach in one sentence:** [What's the core architectural decision?]

**Key abstractions:**
- [Abstraction 1]: [What it does, how it relates to others]
- [Abstraction 2]: ...

**Essential code pattern** (10-30 lines):
[The snippet FROM THIS REPOSITORY that captures the architectural essence —
the core interface, the main decision point, the central abstraction.
This must be actual code from the repo, not rewritten into another framework.
NOT boilerplate setup code.]

**What's non-obvious:** [Something surprising, elegant, or counter-intuitive
about this approach that you'd miss from a high-level description]

**Strongest at:** [What this approach handles particularly well]

**Weakest at:** [Where this approach struggles or adds unnecessary complexity]
```

CRITICAL rules for this step:
- The **essential code pattern** is the most important field. This is what distinguishes a useful skill from a platitude-filled summary. The snippet must be concrete enough that an agent could use it as a structural reference when generating implementation code.
- Code snippets must come **from the actual repository being analyzed.** Do not rewrite them into a different framework or ORM. The skill is documenting how *this repo* solves the problem.
- The **"Files read"** field is mandatory. It serves as a research trail and helps anyone who wants to go deeper.
- Process repositories **one at a time**: read, extract notes, then move on. The notes ARE the memory. Once written, the raw repo code can be released from context.

**Step 8 — Cross-repository synthesis.**

After analyzing all selected repositories, append a synthesis section to deep-dive-notes.md:

- **Universal patterns**: What do ALL good implementations share, regardless of approach? These become the "must-have" elements in the skill.
- **Key decision points**: Where do implementations diverge, and what drives the choice? These become the decision framework.
- **Anti-patterns**: What do bad implementations (ones you discarded in the survey) have in common? These become warnings.

---

### Phase 3: Skill Synthesis

**Goal:** Compress everything into the feature skill document.

**Step 9 — Write the feature skill.**

Use the output format defined below. Work from the deep-dive notes and cross-repository synthesis, not from repositories directly. If a gap is found during writing, go back to ONE specific repo to fill it — don't re-survey.

The skill should be:
- **Opinionated** where the research supports a clear best practice
- **Explicit about tradeoffs** where it doesn't
- **Stack-agnostic** — code patterns illustrate architecture, not a specific framework

**Step 10 — Validate by test-planning.**

Before finalizing, mentally simulate: "If an agent had this skill plus a CLAUDE.md for a Drizzle/PostgreSQL project, could it produce a concrete implementation plan? What about for a Prisma/MySQL project? What about for a Python/SQLAlchemy project?"

If the plan would be vague or generic for any of these, the skill needs more concrete architectural guidance. If the plan would only work for one of these, the skill is too stack-specific.

**Step 11 — Save to skills directory.**

Write the skill to `skills/feature-skill-{feature-name}/SKILL.md`.

---

## Feature Skill Output Format

The researched skill should follow this structure:

```markdown
---
name: [feature-name]
description: "[When to use this skill — what trigger phrases or situations should activate it]"
---

# [Feature Name]

## Intent
[1-2 sentences: What problem does this solve? When would you reach for this?]

## Scope
- **Language focus:** [e.g., "TypeScript/JavaScript (patterns transferable to any language)"]
- **Stack-specific:** No — code patterns are from reference repos, not a target framework
- **Adaptation required:** [What needs to change when applying to a real project, e.g.,
  "ORM syntax, framework middleware integration, client components"]

## Core Concepts
[The 3-5 abstractions that every implementation of this feature shares,
regardless of approach. Describe their relationships.]

## Approaches

### Approach A: [Name]
**Best when:** [conditions where this approach shines]
**Tradeoffs:** [what you gain vs. what you give up]
**Reference pattern** (from [owner/repo]):
[10-30 line code snippet FROM the reference repo showing the structural essence.
Attribute the source repo.]

### Approach B: [Name]
[Same structure]

### Approach C: [Name]
[Same structure, if applicable]

## Decision Framework
[A series of questions that narrow down which approach to use:
- "Are permissions defined at deploy time or runtime?" → ...
- "Do you need row-level filtering?" → ...
- "How many distinct permission types?" → ...]

## Universal Implementation Notes
[Things that apply regardless of which approach you choose:
- Common patterns (with code from reference repos where helpful)
- Lifecycle / state machines
- Testing strategies
- Migration considerations]

## Dependencies & Touchpoints
[What parts of a typical codebase this feature interacts with:
- Auth middleware
- Database schema
- API layer
- Event bus
- etc.
This helps the engineer know what context to provide when using the skill.]

## Anti-Patterns
[Common mistakes observed across repositories. Be specific — reference
where you saw the problem if possible.]

## Research Trail

### Repositories Surveyed
[Total count and query summary]

### Repositories Analyzed in Depth
| Repository | Why it was selected | Key files read |
|-----------|-------------------|----------------|
| owner/repo | Best example of X approach | `src/auth/policy.ts`, `src/middleware/check.ts` |
| ... | ... | ... |

### Recommended Further Reading
[Links to the 3-5 best repositories with one-line descriptions
of why each is worth reading directly]
```

---

## Managing the Context Window

The research process involves reading a lot of code. Use these strategies to stay within context limits:

**During Survey (Phase 1):**
- Only read READMEs and key files — never load full repositories
- Classify and discard quickly — most repos won't make the cut
- Write the one-line classification immediately, don't hold repo contents in memory

**During Deep Dive (Phase 2):**
- Process repositories **one at a time**: read, extract structured notes, then move on
- The structured notes (Step 7) ARE the memory — once written, the raw code can be forgotten
- Keep a running file (`deep-dive-notes.md`) that accumulates insights across repos
- Extract code snippets into the notes immediately — don't plan to "go back for them later"

**During Synthesis (Phase 3):**
- Work from the structured notes and cross-repo synthesis, not from repositories
- If a gap is found, go back to ONE specific repo to fill it — don't re-survey

The structured notes are the critical intermediate artifact. They must be detailed enough to write the final skill from, because the raw source code will not be available at synthesis time.

---

## Tips for Effective Research

- **Search for function signatures, not concepts.** `hasPermission` finds implementations; `authorization best practices` finds blog posts. Both are useful, but code search is primary.
- **Look at tests.** Test files often reveal the intended API surface more clearly than implementation files.
- **Check for ADRs.** Repositories with `docs/adr/` or `docs/decisions/` directories have explicitly documented their architectural reasoning — these are gold.
- **Don't over-index on libraries.** A well-implemented feature inside a full application often teaches more than a standalone library, because you can see how it integrates with real concerns.
- **Note what's missing.** If most implementations ignore a concern (like permission revocation, cache invalidation, or audit logging), that's worth flagging in the skill.
- **Prefer boring solutions.** The most clever implementation is rarely the most useful reference. Look for approaches that are straightforward but well-structured.
- **Vary your sources.** Don't just look at the top 5 GitHub results by stars. Search for function names, explore dependency graphs, check who depends on a library to find real-world usage.

---

## Example Prompts

To create a feature skill:
```
"Research how TypeScript projects implement event-driven notification systems
and create a feature skill from your findings."

"Survey RBAC implementations in Node.js — I need a skill that helps me
implement permissions in my projects."

"Build me a feature skill for multi-tenant data isolation.
Focus on PostgreSQL-based approaches."
```

To use a feature skill in a project (outside this repo):
```
"Using the RBAC skill at ~/feature-skills/skills/rbac/SKILL.md and my
CLAUDE.md, create an implementation plan for adding role-based
permissions to my API."

"I need to add notifications to my project. Use the notification-system
skill to plan the implementation."
```
