---
type: concept
name: "generator"
related_concepts: ["iterator", "comprehension", "function"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# generator

## Definition

A generator is a function that yields values lazily using the `yield` keyword. Instead of computing all results upfront and returning them, a generator produces values one at a time, pausing after each `yield` and resuming on the next call to `next()`.

## Why It Matters

Generators are memory-efficient for processing large or infinite sequences because they only compute the next value when needed. They enable iteration over ranges that would not fit in memory (e.g., `range(1, 900000000)`).

## Variants / Approaches

- Generator function: uses `yield` instead of `return`
- Generator expression: `(x + x for x in iterable)` — like a list comprehension but lazy
- Casting to list: `list(generator_expr)` materializes all values

## Evidence

- Generators use `yield` to produce values one at a time [[sources/learn-python-in-y-minutes]]
- `next()` retrieves the next value from a generator; raises StopIteration when exhausted [[sources/learn-python-in-y-minutes]]
- Generator expressions use parentheses: `(x + x for x in iterable)` [[sources/learn-python-in-y-minutes]]
- Generators are memory-efficient because they only load data needed for the next value [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
