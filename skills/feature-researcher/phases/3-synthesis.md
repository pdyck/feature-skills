# Phase 3: Skill Synthesis

**Goal:** Compress deep-dive notes and cross-repository synthesis into the feature skill document.

**Output:** `skills/feature-skill-{feature-name}/SKILL.md`

## Writing the Skill

Work from `deep-dive-notes.md` and its cross-repository synthesis section — not from repositories directly. If a gap is found during writing, go back to ONE specific repo to fill it. Do not re-survey.

The skill should be:
- **Opinionated** where research supports a clear best practice
- **Explicit about tradeoffs** where it doesn't
- **Stack-agnostic** — code patterns illustrate architecture, not a specific framework

## Feature Skill Output Format

```markdown
---
name: {feature-name}
description: "{When to use this skill — trigger phrases or situations that should activate it}"
---

# {Feature Name}

## Intent
[1-2 sentences: What problem does this solve? When would you reach for this?]

## Scope
- **Language focus:** [e.g. "Researched across TypeScript, Python, Go" or "TypeScript/JavaScript (patterns transferable)"]
- **Stack-specific:** No — code patterns are from reference repos, not a target framework
- **Adaptation required:** [What needs to change when applying to a real project]

## Core Concepts
[The 3-5 abstractions that every implementation shares, regardless of approach.
Describe their relationships. This section should make sense even if you read
nothing else in the skill.]

## Approaches

### Approach A: [Name]
**Best when:** [conditions where this approach shines]
**Tradeoffs:** [what you gain vs. what you give up]
**Reference pattern** (from [owner/repo]):
[10-30 line code snippet FROM the reference repo showing structural essence.
Attribute the source.]

### Approach B: [Name]
[Same structure]

### Approach C: [Name]
[Same structure, if applicable]

## Decision Framework
[A series of narrowing questions:
- "Are permissions defined at deploy time or runtime?" -> ...
- "Do you need row-level filtering?" -> ...
- "How many distinct permission types?" -> ...]

[End with shortcut recommendations for common scenarios.]

## Universal Implementation Notes
[Things that apply regardless of approach:
- Common patterns (with code from reference repos)
- Lifecycle / state machines
- Testing strategies
- Migration considerations]

## Dependencies & Touchpoints
[What parts of a typical codebase this feature interacts with.
Presented as a table: touchpoint | interaction description.
Helps engineers know what context to provide when using the skill.]

## Anti-Patterns
[Common mistakes observed across repositories. Be specific —
reference where you saw the problem if possible.]

## Research Trail

### Repositories Surveyed
[Total count and query summary]

### Repositories Analyzed in Depth
| Repository | Why selected | Key files read |
|-----------|-------------|----------------|
| owner/repo | Best example of X approach | `file1`, `file2` |

### Recommended Further Reading
[3-5 best repositories with one-line descriptions of why each is worth reading]
```

## Validation Checklist

Before saving, verify the skill against these criteria:

### Stack-Agnosticism Test
Mentally simulate: "If an agent had this skill plus a CLAUDE.md for a Drizzle/PostgreSQL project, could it produce a concrete implementation plan? What about Prisma/MySQL? What about Python/SQLAlchemy?"

- If the plan would be vague for any of these: the skill needs more concrete architectural guidance
- If the plan would only work for one of these: the skill is too stack-specific

### Completeness Check
- [ ] Every approach has a real code snippet from a reference repo (not pseudocode, not rewritten)
- [ ] Decision framework narrows to a specific recommendation for each scenario
- [ ] Core concepts section is self-contained and makes sense without reading approaches
- [ ] Anti-patterns are specific, not generic advice
- [ ] Research trail includes actual files read, not just repo names
- [ ] Language scope in "Scope" section matches what was actually researched (from clarifying questions)

### Quality Check
- [ ] No hardcoded language/framework bias that wasn't in the research brief
- [ ] Code snippets are attributed to source repos
- [ ] Tradeoffs are honest (every approach has weaknesses)
- [ ] "Universal Implementation Notes" section provides actionable patterns, not platitudes

## Save

Write the completed skill to `skills/feature-skill-{feature-name}/SKILL.md`.

Create the directory if it doesn't exist:
```
mkdir -p skills/feature-skill-{feature-name}
```
