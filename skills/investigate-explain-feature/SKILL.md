---
name: investigate-explain-feature
description: Systematically research a specific feature, component, or logic flow within the codebase and provide a multi-layered technical explanation based on user-defined depth.
---

This skill eliminates manual "grep-hopping" by forcing a structured discovery-then-analysis workflow. It is designed to provide high-level architectural overviews or "atomic" line-by-line breakdowns depending on the requested depth.

### Phase 1: Discovery (The "Map")
1. Search the codebase for the feature name/keywords using `grep` or `ripgrep`. Unless the user specifies otherwise or gives a specific files.
2. Identify entry points API endpoints, UI components, Message Consumers or main functions).
3. List the primary files involved in the implementation.

### Phase 2: Contextual Analysis (The "Trace")
1. Examine imports/exports to understand the dependency graph.
2. Trace the data flow: Where does the data enter, how is it transformed, and where is it stored/returned?
3. Identify external dependencies (DBs, APIs, or specific libraries).

### Phase 3: Depth-Adjusted Deep Dive
Adjust the level of detail based on the `depth` parameter (1-5):
- **Level 1-2 (Surface):** Focus on "What it does" and high-level architecture.
- **Level 3-4 (Technical):** Focus on "How it works," logic gates, and data structures.
- **Level 5 (Atomic):** Line-by-line analysis of critical paths, performance implications, and edge-case handling.

### Phase 4: Structured Explanation
Output the findings using this template:
1. **Executive Summary:** High-level purpose.
2. **Technical Architecture:** (Mermaid diagram if helpful).
3. **Key Components:** List of files/classes with their responsibilities.
4. **Detailed Flow:** Step-by-step logic.
5. **Focus Area Deep-Dive:** Specialized analysis on the user's `focus_areas`.
6. **Observations:** Potential bottlenecks, technical debt, or patterns identified.

## Input Format
To trigger this, the user will provide:
- **Feature:** [Name/Description]
- **Depth:** [1-5]
- **Focus:** [Specific areas like Security, Performance, Error Handling, etc.]