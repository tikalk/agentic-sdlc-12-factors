# Graph Report - agentic-sdlc-12-factors  (2026-12-30)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 5 nodes · 4 edges · 2 communities (1 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `add4c351`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1

## God Nodes (most connected - your core abstractions)
1. `context7` - 3 edges
2. `npx` - 1 edges
3. `@upstash/context7-mcp` - 1 edges
4. `agent-async-copilot` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (2 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.67
Nodes (3): npx, context7, @upstash/context7-mcp

## Knowledge Gaps
- **3 isolated node(s):** `npx`, `@upstash/context7-mcp`, `agent-async-copilot`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 3 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `context7` connect `Community 0` to `Community 1`?**
  _High betweenness centrality (0.833) - this node is a cross-community bridge._
- **What connects `npx`, `@upstash/context7-mcp`, `agent-async-copilot` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._