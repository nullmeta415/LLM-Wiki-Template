---
type: concept
name: "query-language"
related_concepts: ["regular-expression", "path-expression"]
related_entities: ["XPath"]
sources: ["sources/path-expression"]
evergreen: true
---

# query-language

## Definition

A query language is a computer language used to make queries into databases and information systems. It allows users to retrieve and manipulate data by specifying what they want rather than how to get it.

## Why It Matters

Query languages are fundamental to interacting with structured data, enabling applications to efficiently extract relevant information from large datasets. They abstract away the complexity of data access patterns.

## Variants / Approaches

- Declarative query languages (SQL, XPath) where users specify what data they want
- Procedural query languages where users specify how to retrieve the data
- Graph query languages (SPARQL, Cypher) for navigating graph structures
- XML query languages (XPath, XQuery) for hierarchical data

## Evidence

- [[sources/path-expression]] → XPath is an example of a path expression language used for querying XML data
- [[sources/path-expression]] → Path expressions in query languages navigate a graph of objects to identify a target object
- [[sources/path-expression]] → Path expressions can be extended with regular expression‑like flexibility for more powerful querying

## Open Questions

- How do modern query languages like GraphQL compare to traditional ones in terms of performance and expressiveness?
- What role will query languages play in emerging data paradigms like vector databases?

## Contradictions

<!-- None found yet. -->