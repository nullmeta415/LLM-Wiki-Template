---
type: concept
name: "comprehension"
related_concepts: ["list", "set", "dictionary", "generator", "function"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# comprehension

## Definition

A comprehension is a concise syntax for building collections by transforming and filtering elements from an iterable. Python supports list comprehensions, set comprehensions, and dictionary comprehensions. Generator expressions are the lazy equivalent for generators.

## Why It Matters

Comprehensions replace `map()` and `filter()` with more readable, Pythonic syntax. They are the idiomatic way to transform collections without explicit loops.

## Variants / Approaches

- List comprehension: `[expr for x in iterable if condition]`
- Set comprehension: `{expr for x in iterable if condition}`
- Dict comprehension: `{key: value for x in iterable if condition}`
- Generator expression: `(expr for x in iterable if condition)` — lazy, not a collection

## Evidence

- List comprehensions: `[add_10(i) for i in [1, 2, 3]]` → `[11, 12, 13]` [[sources/learn-python-in-y-minutes]]
- Set comprehensions: `{x for x in "abcddeef" if x not in "abc"}` → `{'d', 'e', 'f'}` [[sources/learn-python-in-y-minutes]]
- Dict comprehensions: `{x: x**2 for x in range(5)}` → `{0:0, 1:1, 2:4, 3:9, 4:16}` [[sources/learn-python-in-y-minutes]]
- Comprehensions can include `if` filters [[sources/learn-python-in-y-minutes]]
- `map()` and `filter()` are higher-order alternatives but comprehensions are preferred for readability [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
