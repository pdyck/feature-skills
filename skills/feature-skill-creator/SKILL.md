---
name: feature-skill-creator
description: "Create or improve a feature skill — a reusable, stack-agnostic architectural blueprint distilled from open source implementations. Use this skill whenever the user wants to research how a pattern is implemented across repositories, build a blueprint for a subsystem (e.g. RBAC, billing, notifications, multi-tenancy, audit logs), survey open source approaches to a problem, compare architectural strategies, update or refine an existing feature skill, or create implementation guides grounded in real-world code. Even if the user doesn't say 'feature skill' explicitly — if they want to understand how something is built across multiple codebases and capture that as reusable knowledge, this is the right skill."
---

# Feature Skill Creator

Create architectural feature skills from open source research. Survey real implementations, extract structural patterns, synthesize into a reusable planning-ready blueprint.

The output is a **feature skill** — not a tutorial or template, but a condensed architectural blueprint with core abstractions, decision frameworks, concrete code patterns from real repos, per-approach reference files for progressive disclosure, and implementation roadmaps that help an agent produce a concrete plan for any stack.

## Stack Neutrality

Feature skills describe architectural patterns, not implementations for a specific framework. This matters because:

- Architectural patterns age slowly; framework details age fast. A skill grounded in patterns stays useful for years.
- The same skill should travel across projects. A team using Prisma/PostgreSQL and a team using SQLAlchemy/MySQL should both get a concrete implementation plan from the same skill.
- Adaptation to a specific stack happens downstream, when the skill is combined with a project's context. Baking in framework assumptions during research narrows the skill's usefulness.

In practice:
- Code snippets come from reference repositories as-is — never rewritten into a hypothetical target stack.
- A user-specified language preference (e.g. "focus on TypeScript") filters which repos to survey — it does not tie the skill to any framework.
- If the current directory contains a project, ignore its stack during research. Adaptation happens at plan-generation time.

## Capture Intent

Before researching, understand what the user needs. Extract as much as possible from the conversation — the user may have already specified the feature, language, known repos, or constraints. Only ask for what's missing.

**Required:**
- **Feature scope** — What feature or subsystem to research? (e.g. "role-based access control," "event-driven notifications," "multi-tenant data isolation")

**Ask only if not already clear from context:**
- **Language/ecosystem** — Any language preference for surveying repos, or search across all languages?
- **Starting points** — Known implementations or libraries to include?
- **Specific concerns** — Particular aspects to investigate? (e.g. "how do people handle dynamic permissions?")
- **Constraints** — Anything to exclude or deprioritize?

Record the answers as a research brief — it travels with every sub-agent prompt.

## Tooling

Ground the skill in real code, not training data. Use whatever code search and repository browsing tools are available, in this priority:

1. **Broad code search** (e.g. grep.app or similar) — search function/class names across public repos. Finds actual implementations, not blog posts.
2. **Repository search and browsing** (e.g. GitHub API) — filter by stars, recency, language. Read READMEs, directory structures, source files.
3. **Web search** — blog posts comparing approaches, ADRs, "awesome" lists, framework integration guides. Supplements code search.
4. **Documentation lookup** — fetch library/framework docs when you need to understand integration patterns.

If broad code search is unavailable, fall back to repository search + web discovery. If the user provides specific repos, start from those. State reduced confidence if the search scope was limited, so downstream users know to verify.

## Research Workflow

Three phases. Each produces knowledge that feeds the next.

### Phase 1: Survey (Broad Discovery)

**Read [references/survey-phase.md](references/survey-phase.md) and execute.**

Goal: Find 20-30 candidates, identify 4-6 distinct architectural approaches.
Stop when you can name 4-6 clusters with 2-3 representative repos each.

### Phase 2: Deep Dive (Focused Analysis)

**Read [references/deep-dive-phase.md](references/deep-dive-phase.md) and execute.**

Goal: Extract architectural essence, integration patterns, and implementation roadmaps from 5-8 best repositories.

### Phase 3: Synthesis

**Read [references/synthesis-phase.md](references/synthesis-phase.md) and execute.**

Goal: Compress research into a feature skill with a lean main document and per-approach reference files.
Output: `skills/features/{feature-name}/SKILL.md` + `references/*.md`

## Sub-Agent Strategy

Research involves reading many repositories. A single agent's context window cannot hold all that code simultaneously. Use sub-agents to parallelize and manage context.

| Phase | Delegation pattern |
|-------|--------------------|
| Survey | Up to 4 parallel sub-agents, one per search strategy (code search, repo search, web discovery, user-provided repos). Each returns a candidate list with one-line classifications. |
| Deep Dive | One sub-agent per repository. Give it the repo URL, the structured notes template, and the research brief. It reads key files and returns completed notes. |
| Synthesis | Main agent context — works from accumulated notes, no new repo reading needed. |

Every sub-agent prompt must include:
- The specific task and expected output format (paste the template)
- The research brief (feature scope, language filter, constraints)
- Instruction to return results as text in its final message

## Context Management

Research generates a lot of text. Keep the main agent's context focused:

- **Survey**: Read only READMEs and key files. Classify quickly, discard non-contenders immediately.
- **Deep Dive**: Sub-agents handle individual repos. Their returned notes are the memory — raw code doesn't need to persist in the main context after extraction.
- **Synthesis**: Work from accumulated notes only. If a gap surfaces, go back to ONE specific repo. Don't re-survey.

If a session may be interrupted or spans many turns, write intermediate notes to a `scratchpad.md` file in the skill directory for durability. Delete it after synthesis completes.

## Evaluate and Iterate

After synthesis, test whether the skill actually serves its purpose: helping an agent produce a concrete implementation plan.

1. Draft 2-3 realistic test prompts, varying the target stack:
   - "Using the {feature} skill, create an implementation plan for a Next.js/Prisma/PostgreSQL project"
   - "Using the {feature} skill, plan {feature} for a Django/SQLAlchemy application"
2. Mentally simulate (or actually run) each prompt against the skill.
3. Check: Does the decision framework narrow to a specific approach? Does the approach reference file give enough detail to plan concrete implementation steps? Is anything vague or missing?
4. Review the skill for content quality:
   - Do code snippets in reference files show what developers write, or library internals?
   - Do reference files include sequence diagrams showing actor interactions?
   - Is MVP scope consistent in granularity across approach references?
   - Does Core Concepts cover all key abstractions — including contextual ones (e.g. tenant resolution, connection mapping) that are easy to overlook but critical for common use cases?
   - Does the Research Trail meet the minimum (3 substantive lines)?
5. If gaps are found, revise the skill. Common issues:
   - Decision framework doesn't cover the user's scenario
   - Approach reference file lacks integration patterns for the chosen stack type
   - Implementation roadmap is too abstract to act on
   - "Using This Skill" section doesn't list the right project context to gather
   - Code snippets show library internals instead of consumer-facing patterns
   - Reference files lack sequence diagrams
   - Core Concepts misses abstractions that only surface in specific contexts (multi-tenant, multi-protocol) but are central to common use cases
6. If the skill is for a user who will review it, share the test prompts and ask whether the output quality meets their expectations.
