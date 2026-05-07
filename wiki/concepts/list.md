---
type: concept
name: "list"
related_concepts: ["tuple", "dictionary", "set", "comprehension"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# list

## Definition

A list is a mutable, ordered collection in Python that stores sequences of values. Lists support dynamic resizing, element access by index, slicing, and a wide range of mutating operations (append, pop, insert, remove, extend).

## Why It Matters

Lists are the most commonly used collection type in Python. They serve as dynamic arrays and are the default choice for ordered, mutable sequences.

## Variants / Approaches

- Prefilled lists: `[4, 5, 6]`
- Empty list: `[]`
- Shallow copy via slice: `li[:]`
- List comprehensions: `[x for x in iterable if condition]`

## Evidence

- Lists support `append()`, `pop()`, `insert()`, `remove()`, `extend()`, `index()` [[sources/learn-python-in-y-minutes]]
- Lists are mutable: elements can be added, removed, or changed after creation [[sources/learn-python-in-y-minutes]]
- Slice syntax: `li[start:end:step]` — start inclusive, end exclusive [[sources/learn-python-in-y-minutes]]
- Negative indices access from the end: `li[-1]` is the last element [[sources/learn-python-in-y-minutes]]
- Lists can be concatenated with `+` or extended with `extend()` [[sources/learn-python-in-y-minutes]]
- Existence check with `in`: `1 in li` [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
