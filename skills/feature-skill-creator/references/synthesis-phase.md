# Phase 3: Skill Synthesis

**Goal:** Compress deep-dive notes and cross-repository synthesis into a feature skill — a main document with condensed approach summaries, plus per-approach reference files with full depth.

**Output:**
- `skills/features/{feature-name}/SKILL.md` — the main skill document
- `skills/features/{feature-name}/references/*.md` — one file per approach

## Writing the Skill

Work from the accumulated deep-dive notes and cross-repository synthesis — not from repositories directly. If a gap is found during writing, go back to ONE specific repo to fill it. Do not re-survey.

The skill should be:
- **Planning-ready** — an agent with this skill and a project's context should be able to produce a concrete, ordered implementation plan
- **Opinionated** where research supports a clear best practice
- **Explicit about tradeoffs** where it doesn't
- **Stack-agnostic** — code patterns illustrate architecture, not a specific framework

## Output Structure

Create the skill directory:
```
skills/features/{feature-name}/
  SKILL.md
  references/
    {approach-a-name}.md
    {approach-b-name}.md
    ...
```

Name approach reference files by approach, not by repo name. Use lowercase-hyphenated names. Example: `ability-based-casl.md`, `explicit-service-calls.md`, `event-sourcing.md`.

## Main SKILL.md Template

```markdown
---
name: {feature-name}
description: "{Trigger-friendly description. Include what the skill does AND specific
contexts for when to use it. Be slightly broad — trigger on related concepts even if
the user doesn't use the exact term. Example: 'Use when implementing role-based access
control, permissions, or authorization. Triggers: adding user roles, permission checking,
protecting routes/resources, controlling what users can see or do, authorization middleware,
access control, who-can-do-what questions.'}"
---

# {Feature Name}

## Intent
[1-2 sentences: What problem does this solve? When would you reach for this?]

## Using This Skill
[Tell the consuming agent what project context to gather before generating
an implementation plan. This section is critical — it turns the skill from
a passive reference into an active planning tool.

Example items to gather:
- Authentication mechanism (JWT, sessions, OAuth provider)
- ORM and database (Prisma/PostgreSQL, Drizzle/MySQL, SQLAlchemy/PostgreSQL)
- Framework (Next.js, NestJS, Express, Django, FastAPI)
- Existing relevant models (user schema, current role/permission storage)
- Multi-tenancy model (single-tenant, org-scoped, etc.)
- Scale expectations (number of roles, resources, checks per second)
- Compliance requirements if applicable

Tailor this list to the specific feature.]

## Scope
- **Language focus:** [e.g. "Researched across TypeScript, Python, Go" or "TypeScript/JavaScript (patterns transferable)"]
- **Stack-specific:** No — code patterns are from reference repos, not a target framework
- **Adaptation required:** [What specifically needs to change when applying to a real project]

## Core Concepts
[The 3-5 abstractions that every implementation shares, regardless of approach.
Describe their relationships. This section should make sense even if you read
nothing else in the skill. Include the fundamental check/operation shape that
all approaches share.]

## Approaches

### Approach A: [Name]
**Best when:** [2-3 specific conditions where this approach shines]
**Tradeoffs:** [What you gain vs. what you give up — one sentence each]
**Key insight:** [The one non-obvious thing that makes this approach distinctive]
**Reference:** [owner/repo] — see [references/{approach-a-name}.md](references/{approach-a-name}.md) for full analysis, integration patterns, and implementation roadmap

### Approach B: [Name]
[Same condensed structure — aim for 8-12 lines per approach]

### Approach C: [Name]
[Same structure, as many approaches as the research supports]

## Decision Framework
[A series of narrowing questions that lead to specific approach recommendations.
Each terminal recommendation points to the corresponding reference file.

End with a shortcut table for common scenarios:
| Scenario | Recommended approach |
|----------|---------------------|
| ... | Approach A |
| ... | Approach B |
]

## Implementation Roadmap
[The general build order that applies regardless of approach:
1. Schema / data model
2. Core abstraction (the central check/operation)
3. First enforcement/capture point (minimum viable version)
4. Integration (wiring into routes, services, queries)
5. Testing at each stage
6. Hardening (caching, revocation, retention, etc.)

Approach-specific roadmaps with more detail live in the reference files.
This section gives the consuming agent a high-level plan skeleton.

If the feature has fundamentally different paths (different protocols,
sync vs async, embedded vs external), fork the roadmap at the relevant
step rather than merging everything into one generic list.]

## Universal Implementation Notes

### Always (regardless of approach)
[Patterns every implementation needs. These are the non-negotiable elements
identified in cross-repository synthesis. Include code patterns from reference
repos where they help.]

### Conditional
[Patterns that depend on the chosen approach or project context.
Keep these brief with "if X then Y" structure. Detailed patterns
belong in the approach reference files.]

## Anti-Patterns
[Common mistakes observed across repositories. Be specific — link to
approaches where relevant, reference where you saw the problem.
Each anti-pattern should have a concrete "Fix" recommendation.]

## Research Trail
[3-5 lines minimum. Must include: (1) total repos surveyed and how many
clusters emerged, (2) which search strategies were used and which produced
the best candidates, (3) language scope, (4) notable gaps in coverage or
areas of reduced confidence. Per-repo detail lives in the approach
reference files.]
```

## Per-Approach Reference File Template

One file per approach. Name by approach with the primary reference repo as qualifier: `{approach-name}-{repo}.md` (e.g. `ability-based-casl.md`, `orm-interception-typeorm.md`).

```markdown
# Approach: {Name}

## Source
**Repository:** [owner/repo](https://github.com/owner/repo)
**Files read:** `file1`, `file2`, `file3`
**Why selected:** [One sentence — best example of this approach because...]

## Architecture

**Approach in one sentence:** [Core architectural decision]

**Key abstractions:**
- [Abstraction 1]: [What it does, how it relates to others]
- [Abstraction 2]: ...

## Essential Code Pattern

[10-30 lines FROM the reference repo showing the structural essence.
This is the core interface, the main decision point, the central abstraction.
Attribute the source file.]

## Integration Pattern

[How this is wired into a real application's request lifecycle.
Show the middleware/hook/decorator/service injection — the parts that
are hard to figure out from the library's README alone. This is what
the consuming agent needs most when generating an implementation plan.

Include the full request flow if available:
Request → [where auth context is extracted] → [where the check happens]
→ [where data is filtered] → Response]

## Sequence Diagram

[Mermaid sequence diagram showing the interaction between key actors
for this approach. Derived from the deep-dive notes.
Keep to 4-8 participants/steps. This is the first thing a consuming
agent reads to understand the approach's moving parts.]

## Implementation Roadmap

[Ordered steps for implementing this approach from scratch:]
1. [First thing to build — usually the data model or core abstraction]
2. [Second — usually the check function or rule definition]
3. [Third — first enforcement point, minimum viable authorization/capture]
4. [Fourth — integration with routes, services, or queries]
5. [Fifth — testing]
6. [Sixth — hardening, caching, monitoring]

## MVP Scope

**Build in v1:**
[The minimum that works — what you ship first]

**Defer to v2:**
[What you can safely skip initially and add later]

## What's Non-Obvious

[Surprising or counter-intuitive aspects of this approach.
Things you'd only learn from reading the actual implementation.]

## Strengths and Weaknesses

**Strongest at:** [What this approach handles particularly well]
**Weakest at:** [Where this approach struggles or adds complexity]
```

If an approach was studied through multiple repos (e.g. ORM interception examined via both typeorm-auditing and directus), combine them into one reference file and attribute each code snippet to its source.

## Validation Checklist

Before saving, verify the skill against these criteria.

### Planning Readiness Test
Mentally simulate: "If an agent had this skill plus a CLAUDE.md for a Drizzle/PostgreSQL project, could it produce a concrete, ordered implementation plan? What about Prisma/MySQL? What about Python/SQLAlchemy?"

- If the plan would be vague for any of these → the skill needs more concrete architectural guidance or the approach reference files need more integration detail
- If the plan would only work for one of these → the skill is too stack-specific

### Structure Check
- [ ] "Using This Skill" section tells the consuming agent what project context to gather
- [ ] Each approach is condensed to ~8-12 lines in the main skill, with a link to its reference file
- [ ] Each approach reference file includes an integration pattern and implementation roadmap
- [ ] Each approach reference file includes a mermaid sequence diagram
- [ ] Decision framework narrows to a specific recommendation for each scenario and points to the right reference file
- [ ] Implementation Roadmap section provides a high-level build order
- [ ] Implementation Roadmap forks explicitly when the feature has divergent paths
- [ ] Universal Implementation Notes are split into "always" and "conditional"

### Content Check
- [ ] Every approach reference has real code snippets from a reference repo (not pseudocode, not rewritten)
- [ ] Every approach reference lists source files read beyond READMEs — if only READMEs were read, the analysis is too shallow
- [ ] Code snippets show consumer-facing patterns (what developers write), not library internals
- [ ] Core concepts section is self-contained and makes sense without reading approaches
- [ ] Core Concepts covers all key abstractions including contextual ones (multi-tenant resolution, etc.) — not just protocol-level concepts
- [ ] Anti-patterns are specific, not generic advice
- [ ] Tradeoffs are honest (every approach has weaknesses)
- [ ] MVP scope granularity is consistent across approach references
- [ ] Research trail includes at least 3 substantive lines (strategies, candidates, clusters, gaps)

### Stack-Agnosticism Check
- [ ] No hardcoded language/framework bias that wasn't in the research brief
- [ ] Code snippets are attributed to source repos
- [ ] Language scope in "Scope" section matches what was actually researched
