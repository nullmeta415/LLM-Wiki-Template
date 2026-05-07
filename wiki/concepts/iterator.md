---
type: concept
name: "iterator"
related_concepts: ["iterable", "generator", "list", "tuple", "dictionary"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# iterator

## Definition

An iterator is an object that remembers its traversal state and produces values one at a time via `next()`. An iterator is created from an iterable using `iter()`. Once exhausted (all values produced), calling `next()` raises `StopIteration`.

## Why It Matters

Iterators are the mechanism behind Python's `for` loop — every `for` loop implicitly calls `iter()` on the iterable and then `next()` repeatedly. Understanding iterators is key to understanding Python's iteration protocol.

## Variants / Approaches

- Creating an iterator: `iter(iterable)` (e.g., `iter(dict.keys())`)
- Getting values: `next(iterator)`
- Iterators are themselves iterable — they return themselves from `iter()`

## Evidence

- An iterable is an object that knows how to create an iterator (has `__iter__` method) [[sources/learn-python-in-y-minutes]]
- `next(iterator)` returns the next value and advances state [[sources/learn-python-in-y-minutes]]
- After all data is returned, `next()` raises `StopIteration` [[sources/learn-python-in-y-minutes]]
- Iterators cannot be indexed: `our_iterator[1]` raises TypeError [[sources/learn-python-in-y-minutes]]
- `for` loops implicitly use iterators: they call `iter()` then `next()` until `StopIteration` [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
