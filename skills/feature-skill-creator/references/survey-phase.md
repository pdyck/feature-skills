# Phase 1: Survey (Broad Discovery)

**Goal:** Find 20-30 candidate repositories and identify 4-6 distinct architectural approaches.

**Stop condition:** You have enough candidates when you can name 4-6 distinct clusters with 2-3 representative repos each. If you have fewer than 3 clusters after searching, broaden your queries. If you have more than 6, merge similar ones.

## Search Strategy

Run searches across multiple tool types. Relying on a single source biases results.

### Broad Code Search (Primary)

Search for **function and class names** that signal the pattern. These are far more specific than topic searches and find actual implementations.

Generate 4-6 queries using naming conventions common to the feature:
- Function signatures: `hasPermission`, `checkAccess`, `canUser`, `isAllowed`
- Class/interface names: `PolicyEngine`, `AuditLogger`, `PermissionGuard`
- Type definitions that define the core contract

Tips:
- Search for function signatures, not concepts: `hasPermission` finds implementations, `authorization best practices` finds blog posts.
- Try different naming conventions — the same concept has many names across ecosystems.
- Look for interface/type definitions that define the core contract.
- If the user specified a language preference, filter by language. Otherwise search across 2-3 popular languages.

### Repository Search (Secondary — Quality Filtering)

Search at the repository level with quality signals:
- Filter by stars (>100-500), recent activity, and language
- Search by topic tags relevant to the feature
- Read README files for quick classification
- Check directory structures to find where the relevant code lives

### Web Search (Tertiary — Context)

Use web search for:
- Blog posts comparing approaches
- Architecture Decision Records (ADRs)
- Framework-specific integration guides
- "Best of" lists that point to repos you may have missed

### Tool Inventory

Before launching sub-agents, enumerate the tools actually available to you (code search, repository search/browsing, web search, documentation lookup). Match each search strategy to the best available tool. If you have specialized code search or repository browsing tools, use them — they produce better results than raw URL fetches. If a search strategy has no suitable tool, note the gap and compensate with other strategies.

### Parallel Sub-Agent Dispatch

Launch up to 4 sub-agents in parallel, one per search strategy. Each returns a candidate list with one-line classifications.

**Example sub-agent prompts:**

Sub-agent 1 (code search):
```
Search for {feature} implementations using broad code search.
Run these queries: [list of function/class name queries].
For each relevant result, record: owner/repo — one-line architectural classification.
Return the complete list of candidates found.

Research brief: {paste the research brief}
```

Sub-agent 2 (repo search):
```
Search for {feature} repositories using repository search.
Filter for repos with >100 stars and recent activity.
For each repo, read the README and classify the approach.
Return: owner/repo — stars, one-line classification.

Research brief: {paste the research brief}
```

Sub-agent 3 (web discovery):
```
Search for {feature} implementations and comparisons via web search.
Look for: blog posts comparing approaches, "awesome" lists, framework guides.
Extract any repository URLs mentioned.
Return: list of repos found with source URLs and one-line classifications.

Research brief: {paste the research brief}
```

Merge results from all sub-agents, deduplicate, and proceed to shallow scanning.

## Shallow Scan

For each promising candidate, read:
- README and project description
- Directory structure (where does the relevant code live?)
- Core file(s) implementing the pattern (identifiable from file names or imports)

Extract a **one-line classification** per repo:
```
owner/repo — Approach description, key architectural decision, notable feature
```

Classify quickly. Most repos won't make the cut.

### Repo Selection Rubric

Score candidates on these dimensions when deciding what to keep:

| Dimension | What to look for |
|-----------|-----------------|
| **Architectural distinctness** | Does this repo represent a fundamentally different approach from what you already have? |
| **Production maturity** | Is this used in production? Signs: CI, releases, changelogs, issue triage |
| **Documentation quality** | README explains architecture, not just installation. ADRs are gold. |
| **Test coverage** | Tests reveal the intended API surface and edge cases better than source |
| **Recency** | Active in the last 1-2 years. Abandoned repos may reflect outdated patterns. |
| **Teaching value** | Could another agent learn the pattern from this repo's code? Readable > clever. |

You don't need a formal score — use the rubric as a lens for quick triage.

## Cluster Approaches

Group by **architectural approach**, not surface features. Look for fundamentally different decompositions:

- Different **core abstractions** (e.g. policy engine vs. role hierarchy vs. attribute-based)
- Different **enforcement points** (e.g. middleware vs. decorator vs. query-level)
- Different **storage strategies** (e.g. code-defined vs. database-driven vs. external service)

Aim for **4-6 distinct clusters** with 2-3 representative repos each. Discard repos that don't add a new perspective.

Clustering is the exit gate for Phase 1. Do not proceed to Phase 2 until you can name your clusters and their representative repos. If a cluster has only one representative, flag it as under-represented and attempt one more targeted search.

## Research Tips

- **Look at tests.** Test files reveal the intended API surface more clearly than implementation files.
- **Check for ADRs.** Repos with `docs/adr/` or `docs/decisions/` have documented architectural reasoning — gold.
- **Don't over-index on libraries.** A well-implemented feature inside a full application teaches more than a standalone library, because you see integration with real concerns.
- **Note what's missing.** If most implementations ignore a concern (e.g. permission revocation, cache invalidation), flag it as a gap to address in the skill.
- **Prefer boring solutions.** Straightforward but well-structured beats clever.
- **Vary your sources.** Don't just use top search results by stars. Search function names, explore dependency graphs, check framework-specific implementations.
