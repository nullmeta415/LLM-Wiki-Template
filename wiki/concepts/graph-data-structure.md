---
type: concept
name: "graph-data-structure"
related_concepts: ["path-expression", "query-language"]
related_entities: []
sources: ["sources/path-expression"]
evergreen: true
---

# graph-data-structure

## Definition

A graph data structure consists of a finite set of vertices (or nodes) and a set of edges connecting these vertices. Graphs can be directed or undirected, weighted or unweighted, and are used to represent pairwise relationships between objects.

## Why It Matters

Graphs are fundamental in computer science for modeling networks, dependencies, and relationships. They underlie algorithms for pathfinding, network flow, social network analysis, and many other applications.

## Variants / Approaches

- Directed vs. undirected graphs
- Weighted vs. unweighted graphs
- Cyclic vs. acyclic graphs (including trees and DAGs)
- Representation methods: adjacency matrix, adjacency list, edge list
- Specialized graphs: bipartite, planar, complete

## Evidence

- [[sources/path-expression]] → Path expressions in query languages navigate a graph of objects to identify a target object
- [[sources/path-expression]] → In query languages, path expressions identify an object by describing how to navigate to it in some graph of objects

## Open Questions

- What are the most efficient graph representations for different types of queries and updates?
- How do graph databases compare to traditional relational databases for relationship-heavy workloads?

## Contradictions

<!-- None found yet. -->