---
name: feature-skill-researcher
description: "Use this skill when the user wants to create a 'feature skill' — a reusable, stack-agnostic architectural blueprint distilled from open source implementations. Triggers include: requests to research how a pattern is implemented across repositories, build a skill/blueprint for a subsystem (e.g. RBAC, billing, notifications, multi-tenancy), survey open source approaches to a problem, or create implementation guides from real-world code. This skill orchestrates the research, analysis, and synthesis process. It produces a feature skill document that can later be combined with a project's CLAUDE.md to generate one-shottable implementation plans."
---

# Feature Skill Researcher

Build architectural feature skills from open source research. Survey real implementations, extract structural patterns, compress into a reusable blueprint.

The output is a **feature skill** — not a tutorial or template, but a condensed architectural blueprint with core abstractions, design decisions, concrete code patterns from real repos, and tradeoffs between approaches.

## Stack Neutrality (Non-Negotiable)

Feature skills are **stack-agnostic**. They describe architectural patterns, not implementations for a specific framework.

- Code snippets come from reference repositories as-is — never rewritten into a hypothetical target stack
- A user-specified language preference (e.g. "focus on TypeScript") filters which repos to survey — it does NOT tie the skill output to any framework
- If the current directory contains a project, IGNORE its stack. Adaptation happens at plan-generation time, not research time
- When in doubt, use the reference repo's actual code or pseudocode

## Required Tools

You MUST use code search tools — do not synthesize skills from training data alone.

**Use tools in this priority order:**

1. **grep.app MCP** (primary) — search code patterns across ~1M public repos. Use for function/class name discovery.
2. **GitHub MCP** (secondary) — repo search by stars/topics/language, read specific files. Use for quality filtering and deep reading.
3. **Web search** (tertiary) — find blog posts, ADRs, documentation. Supplements code research.
4. **context7 MCP** (on-demand) — fetch library/framework documentation when you need to understand integration patterns.

If grep.app or GitHub MCPs are unavailable, tell the user immediately and discuss alternatives (they provide repo URLs, or you use web search + web_fetch to find and read repos).

## Step 0: Clarifying Questions (Mandatory)

Before any research, you MUST ask the user these questions. Use the AskQuestion tool if available, otherwise ask conversationally. Do NOT assume defaults.

1. **Feature scope** — What feature or subsystem to research? (e.g. "role-based access control," "event-driven notifications")
2. **Language/ecosystem** — Any language preference for surveying repos, or search across all languages?
3. **Starting points** — Any known implementations or libraries to include?
4. **Specific concerns** — Particular aspects to investigate? (e.g. "how do people handle dynamic permissions?")
5. **Constraints** — Anything to exclude or deprioritize?

Record the answers in the research brief at the start of `survey-notes.md`.

## Research Process

Three phases, each producing a persistent artifact in `research/{feature-name}/`.

### Phase 1: Survey (Broad Discovery)

**Read [phases/1-survey.md](phases/1-survey.md) and execute.**

Goal: Find 20-30 candidates, identify 4-6 distinct architectural approaches.
Output: `research/{feature-name}/survey-notes.md`

### Phase 2: Deep Dive (Focused Analysis)

**Read [phases/2-deep-dive.md](phases/2-deep-dive.md) and execute.**

Goal: Extract architectural essence from 5-8 best repositories.
Output: `research/{feature-name}/deep-dive-notes.md`

### Phase 3: Synthesis

**Read [phases/3-synthesis.md](phases/3-synthesis.md) and execute.**

Goal: Compress research into the feature skill document.
Output: `skills/feature-skill-{feature-name}/SKILL.md`

## Sub-Agent Strategy

Use the **Task tool** to delegate work and manage context. This is critical — research involves reading many repositories, and the main agent's context window cannot hold all that code simultaneously.

### When to use sub-agents

| Phase | Delegation pattern |
|-------|--------------------|
| Survey | Launch up to 4 parallel sub-agents for different search strategies (e.g. one for grep.app function signatures, one for GitHub topic/stars search, one for web/blog discovery). Each returns a list of candidates with one-line classifications. |
| Deep Dive | Launch one sub-agent per repository. Give it the repo URL, the structured notes template, and instructions to read key files and return completed notes. Accumulate returned notes into `deep-dive-notes.md`. |
| Synthesis | Run in main agent context — works from accumulated notes, no new repo reading needed. |

### Sub-agent prompt requirements

Every sub-agent prompt must include:
- The specific task (which repo to analyze, which search to run)
- The exact output format expected (paste the template from the phase file)
- Instruction to return results as text in its final message
- The research brief from Step 0 (language filter, scope, constraints)

## Context Management

- **Survey**: Only read READMEs and key files. Classify and discard quickly. Write classifications immediately.
- **Deep Dive**: Sub-agents handle individual repos. Notes ARE the memory — raw code is released after extraction.
- **Synthesis**: Work from notes only. If a gap is found, go back to ONE specific repo — don't re-survey.

## Environment

This skill runs inside a dedicated skill library repository, not a client project.

To **use** a produced skill in a project:
1. Copy the skill file into the project (or reference it by path)
2. Ensure the project has a CLAUDE.md describing its stack
3. Prompt: "Using the [feature] skill, create an implementation plan for [specific need]"
