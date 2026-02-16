# Feature Skills Library

This repository contains architectural feature skills — reusable blueprints distilled from open source research.

## Purpose

Skills in this repo are STACK-AGNOSTIC.
They describe architectural patterns, not implementations for a specific framework.
When a skill is used in a real project, it gets combined with that project's AGENTS/CLAUDE.md to generate a stack-specific implementation plan.

## Creating a new skill

Use the meta-skill at `skills/feature-researcher/SKILL.md`.
It guides the full research process: survey open source repos, extract architectural patterns, and synthesize a reusable skill.

Example: `"Research how TypeScript projects implement RBAC and create a feature skill."`

## Using a skill in a project

Copy the skill into your project or reference it by path, then combine it with your project's AGENTS/CLAUDE.md:

`"Using the RBAC feature skill, create an implementation plan for my project."`

## Conventions

- Each skill lives in `skills/feature-skill-{feature-name}/SKILL.md`
- Research notes are preserved in `research/{feature-name}/`
- Skills must include a research trail (repos accessed, files read)
- Code snippets in skills come from reference repos, not a target stack
- Skills describe architectural patterns — framework adaptation happens at plan time

## MCP Tools

This repo works best with code search MCPs configured:
- **grep.app MCP** — search code across ~1M public repos
- **GitHub MCP** — repo search, file access, quality filtering
