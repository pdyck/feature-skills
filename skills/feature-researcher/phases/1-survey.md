# Phase 1: Survey (Broad Discovery)

**Goal:** Find 20-30 candidate repositories and identify 4-6 distinct architectural approaches.

**Output:** `research/{feature-name}/survey-notes.md`

## Search Strategy

Run searches across ALL required tools. Do not rely on a single tool.

### grep.app MCP (Primary — Run First)

Search for **function and class names** that signal the pattern. These are more specific than topic searches and find actual implementations.

Generate 4-6 queries using naming conventions common to the feature:
```
grep.app: "{functionName}" language:{language_filter}
grep.app: "{ClassName}" language:{language_filter}
grep.app: "{interfaceName}" language:{language_filter}
```

If the user specified no language preference, omit the `language:` filter or search across 2-3 popular languages.

Tips:
- Search for function signatures, not concepts: `hasPermission` finds implementations, `authorization best practices` finds blog posts
- Try different naming conventions: `checkAccess`, `canUser`, `isAllowed`, `authorize`
- Look for interface/type definitions that define the core contract

### GitHub MCP (Secondary — Quality Filtering)

Search at the repository level with quality signals:
```
GitHub: "{feature} OR {synonym1} OR {synonym2}" language:{lang} stars:>500
GitHub: topic:{feature-topic} language:{lang}
GitHub: "{feature} {pattern}" stars:>100 pushed:>{recent-date}
```

Use GitHub MCP to:
- Filter by stars, recent activity, and language
- Read README files for classification
- Check directory structures to find where the relevant code lives

### Web Search (Tertiary — Context)

Use web search for:
- Blog posts comparing approaches
- Architecture Decision Records (ADRs)
- Framework-specific integration guides
- "Best of" lists that point to repos you may have missed

### Parallel Sub-Agent Dispatch

Launch up to 4 sub-agents in parallel, one per search strategy. Each sub-agent should return a list of candidates with one-line classifications.

**Example sub-agent prompts:**

Sub-agent 1 (grep.app):
```
Search for {feature} implementations using grep.app MCP.
Run these queries: [list of grep.app queries].
For each relevant result, record: owner/repo — one-line architectural classification.
Return the complete list of candidates found.
```

Sub-agent 2 (GitHub):
```
Search for {feature} repositories using GitHub MCP.
Run these queries: [list of GitHub queries].
For each repo with >100 stars, read the README and classify.
Return: owner/repo — one-line classification, stars count.
```

Sub-agent 3 (web discovery):
```
Search for {feature} implementations and comparisons using web search.
Look for: blog posts comparing approaches, "awesome" lists, framework guides.
Extract any repository URLs mentioned.
Return: list of repos found with source URLs and one-line classifications.
```

Merge results from all sub-agents, deduplicate, and proceed to shallow scanning.

## Shallow Scan

For each promising candidate (use GitHub MCP to read files):
- README and project description
- Directory structure (where does the relevant code live?)
- Core file(s) implementing the pattern (identifiable from file names or imports)

Extract a **one-line classification** per repo:
```
owner/repo — Approach description, key architectural decision, notable feature
```

Classify quickly. Most repos won't make the cut.

## Cluster Approaches

Group by **architectural approach**, not surface features. Look for fundamentally different decompositions:

- Different **core abstractions** (e.g. policy engine vs. role hierarchy vs. attribute-based)
- Different **enforcement points** (e.g. middleware vs. decorator vs. query-level)
- Different **storage strategies** (e.g. code-defined vs. database-driven vs. external service)

Aim for **4-6 distinct clusters** with 2-3 representative repos each. Discard repos that don't add a new perspective.

## Write survey-notes.md

Save to `research/{feature-name}/survey-notes.md` using this template:

```markdown
# Survey: {Feature Name}

## Research Brief
- **Feature:** {description from user}
- **Language filter:** {from clarifying questions, or "none — searched across languages"}
- **Starting points:** {any repos the user specified}
- **Specific concerns:** {from clarifying questions}
- **Constraints:** {from clarifying questions}

## Search Queries Executed
- `grep.app: "{query1}"` — N results, M relevant
- `grep.app: "{query2}"` — N results, M relevant
- `GitHub: "{query3}" stars:>500` — N results, M relevant
- `Web search: "{query4}"` — key findings
- ...

## Candidates (with classification)
1. owner/repo — one-line classification
2. owner/repo — one-line classification
...

## Clusters Identified

### Cluster A: [Name]
**Repos:** repo1, repo2, repo3
**Core idea:** ...

### Cluster B: [Name]
**Repos:** repo4, repo5
**Core idea:** ...

## Selected for Deep Dive
- repo1 (Cluster A) — reason for selection
- repo4 (Cluster B) — reason for selection
...
```

## Research Tips

- **Look at tests.** Test files reveal the intended API surface more clearly than implementation files.
- **Check for ADRs.** Repos with `docs/adr/` or `docs/decisions/` have documented architectural reasoning — gold.
- **Don't over-index on libraries.** A well-implemented feature inside a full application teaches more than a standalone library, because you see integration with real concerns.
- **Note what's missing.** If most implementations ignore a concern (e.g. permission revocation, cache invalidation), flag it.
- **Prefer boring solutions.** Straightforward but well-structured beats clever.
- **Vary your sources.** Don't just use top GitHub results by stars. Search function names, explore dependency graphs.
