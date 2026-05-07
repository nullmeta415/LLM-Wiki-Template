---
type: concept
name: "tuple"
related_concepts: ["list", "dictionary"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# tuple

## Definition

A tuple is an immutable, ordered collection in Python. Once created, its elements cannot be modified, added, or removed. Tuples support most list operations (slicing, concatenation, `in` checks) but not mutation.

## Why It Matters

Tuples are used for fixed data that should not change, and as dictionary keys (since they are immutable/hashable). They are also the default return type for multiple return values from functions.

## Variants / Approaches

- Single-element tuple requires trailing comma: `(1,)` — `(1)` is just an int
- Empty tuple: `()`
- Tuple unpacking: `a, b, c = (1, 2, 3)`
- Extended unpacking: `a, *b, c = (1, 2, 3, 4)` — b becomes `[2, 3]`

## Evidence

- Tuples are immutable: `tup[0] = 3` raises TypeError [[sources/learn-python-in-y-minutes]]
- Tuples support slicing, concatenation, `len()`, and `in` checks [[sources/learn-python-in-y-minutes]]
- Tuples are created by default when leaving out parentheses: `a, b, c = 1, 2, 3` [[sources/learn-python-in-y-minutes]]
- Tuple unpacking enables easy value swapping: `a, b = b, a` [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
