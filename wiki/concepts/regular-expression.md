---
type: concept
name: "regular-expression"
related_concepts: ["path-expression", "query-language", "concurrency-control"]
related_entities: []
sources: ["sources/path-expression"]
evergreen: true
---

# regular-expression

## Definition

A regular expression (regex or regexp) is a sequence of characters that defines a search pattern, mainly for use in pattern matching with strings, or string matching, i.e., "find and replace"-like operations.

## Why It Matters

Regular expressions provide a powerful and flexible means for matching patterns in text, enabling tasks such as data validation, parsing, and transformation. They are widely used in programming languages, text editors, and command-line tools.

## Variants / Approaches

- POSIX basic regular expressions (BRE)
- POSIX extended regular expressions (ERE)
- Perl-compatible regular expressions (PCRE)
- Unicode regular expressions
- Regular expressions in various programming languages (Python, JavaScript, Java, etc.)

## Evidence

- [[sources/path-expression]] → Path expressions can be extended with regular expression‑like flexibility for more powerful querying
- [[sources/path-expression]] → The usefulness of path expressions for synchronization stems from their relationship with stream expressions and regular expressions, simplifying reasoning about concurrent programs

## Open Questions

- How do regular expressions perform with very large texts or complex patterns?
- What are the trade-offs between different regex engines in terms of features and speed?

## Contradictions

<!-- None found yet. -->