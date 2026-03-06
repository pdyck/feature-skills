# Feature Skills Library

Stack-agnostic architectural blueprints distilled from open-source research.

## What is a Feature Skill?

A feature skill is a condensed architectural blueprint for a common subsystem — things like RBAC, webhooks, audit logs, or single sign-on. Each skill captures core abstractions, decision frameworks, concrete code patterns from real repositories, and implementation roadmaps.

Skills are **not** tutorials, templates, or framework-specific guides. They describe architectural patterns that age slowly and travel across projects. A team using Rails and a team using Next.js can both derive a concrete implementation plan from the same skill. Adaptation to a specific stack happens downstream, when the skill is combined with a project's context.

## The Meta-Skill

The repository bootstraps itself. It contains a "skill creator" at `skills/feature-skill-creator/SKILL.md` — a skill whose job is to produce other skills.

When you point an AI agent at the meta-skill and give it a topic (e.g. "research how projects implement multi-tenancy"), it runs a structured three-phase workflow:

1. **Survey** — search across public repositories to find 20–30 candidates and cluster them into distinct architectural approaches.
2. **Deep Dive** — read key source files from the best implementations, extracting integration patterns, data models, and trade-offs.
3. **Synthesis** — compress the research into a new feature skill with a lean main document and per-approach reference files.

The result is a reusable skill ready to be applied to any project.

## Using a Skill

Copy a skill directory into your project (or reference it by path), then ask an agent to combine it with your project's context:

```
Using the webhooks feature skill, create an implementation plan for my project.
```

The agent reads the skill's decision framework, narrows to the approach that fits your stack and constraints, and produces a concrete implementation plan grounded in the patterns the skill documents.

## Skill Structure

Published skills live under `skills/features/{feature-name}/`. Each one contains:

- **`SKILL.md`** — the main document with core concepts, a decision framework, and an implementation roadmap.
- **`references/*.md`** — one file per architectural approach, providing detailed patterns, code snippets, and sequence diagrams for progressive disclosure.
