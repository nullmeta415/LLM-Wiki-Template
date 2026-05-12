---
type: source
title: "Path expression"
source_url: https://en.wikipedia.org/wiki/Path_expression
source_path: raw/articles/Path_expression.md
fetched_at: "2026-05-12"
ingested_at: "2026-05-12"
authors: ["Wikipedia"]
tags: ["clippings"]
key_entities: ["XPath"]
key_concepts: ["query-language", "concurrency-control", "regular-expression", "graph-data-structure", "asynchronous-circuits"]
---

# Path expression

## Summary

In query languages, path expressions identify an object by describing how to navigate to it in a graph of objects, such as the expression *p*.Manager.Home.City referring to the city of residence of someone's manager. Path expressions have been extended to support regular expression‑like flexibility, with XPath being a prominent example of a path expression language. In concurrency control, path expressions are a mechanism for expressing permitted sequences of execution; for instance, a path expression like "{read}, write" might specify that either multiple simultaneous executions of read or a single execution of write—but not both—are allowed at any point in time. This mechanism provides a clear and structured approach to describing shared data and coordinating communication between concurrent processes at the monitor level. Path expressions are useful for process synchronization because of their close relationship with stream expressions and regular expressions, which simplifies reasoning about programs that use this synchronization. Since many concurrent programs can be adequately described by regular expressions due to finite‑state assumptions, path expressions can also control the behavior of complicated asynchronous circuits, where the finite‑state assumption may be even more reasonable at the hardware level than at the monitor level.

## Key Claims

- Path expressions in query languages navigate a graph of objects to identify a target object [[sources/path-expression]]
- Path expressions can be extended with regular expression‑like flexibility for more powerful querying [[sources/path-expression]]
- XPath is an example of a path expression language used for querying XML data [[sources/path-expression]]
- In concurrency control, path expressions specify allowed sequences of execution, such as "{read}, write" permitting multiple reads or a single write but not both [[sources/path-expression]]
- Path expressions provide a structured approach to shared data description and coordination between concurrent processes at the monitor level [[sources/path-expression]]
- The usefulness of path expressions for synchronization stems from their relationship with stream expressions and regular expressions, simplifying reasoning about concurrent programs [[sources/path-expression]]
- Finite‑state assumptions allow path expressions to describe the behavior of many concurrent programs and asynchronous circuits [[sources/path-expression]]
- At the hardware level, the finite‑state assumption may be more reasonable, making path expressions suitable for controlling asynchronous circuits [[sources/path-expression]]

## Notable Quotes

- "It is important to know that the path expressions are a mechanism for the synchronization of processes at the monitor level in the software."

## Open Questions

- How do modern query languages like GraphQL or JSONPath compare to XPath in terms of expressiveness and performance?
- Are there standardized notations for path expressions in concurrent programming beyond the example notation shown?

## Related Pages

- [[entities/XPath]]
- [[concepts/query-language]]
- [[concepts/concurrency-control]]
- [[concepts/regular-expression]]
- [[concepts/graph-data-structure]]
- [[concepts/asynchronous-circuits]]