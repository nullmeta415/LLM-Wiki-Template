---
type: concept
name: "set"
related_concepts: ["list", "dictionary"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# set

## Definition

A set is a mutable, unordered collection of unique elements in Python. Sets automatically eliminate duplicates and support mathematical set operations: union (`|`), intersection (`&`), difference (`-`), symmetric difference (`^`), and subset/superset checks.

## Why It Matters

Sets provide O(1) average-case membership testing and eliminate duplicates automatically. They are the go-to for membership tests on large collections and set-algebra operations.

## Variants / Approaches

- Initialize with values: `{1, 2, 3, 4}` (duplicates are removed)
- Empty set: `set()` — `{}` creates an empty dict, not a set
- Set comprehensions: `{x for x in "abcddeef" if x not in "abc"}`

## Evidence

- Sets only store unique elements; adding a duplicate does nothing [[sources/learn-python-in-y-minutes]]
- Elements must be immutable/hashable; sets cannot contain lists [[sources/learn-python-in-y-minutes]]
- Set operations: `&` (intersection), `|` (union), `-` (difference), `^` (symmetric difference) [[sources/learn-python-in-y-minutes]]
- Subset/superset: `<=` and `>=` operators [[sources/learn-python-in-y-minutes]]
- `add()`, `copy()` methods available [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
