---
type: concept
name: "closure"
related_concepts: ["function", "first-class-function", "decorator"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# closure

## Definition

A closure is a nested function that captures and remembers variables from its enclosing (non-global) scope, even after the outer function has finished executing. In Python, closures require the `nonlocal` keyword to modify captured variables.

## Why It Matters

Closures enable factory functions (functions that create and return specialized functions) and are the mechanism behind decorators. They allow data to be "attached" to a function without using classes.

## Variants / Approaches

- Basic closure: inner function captures outer variable
- `nonlocal` keyword: allows modifying captured variables in the enclosing scope
- Factory pattern: `create_adder(x)` returns a function that adds `x` to its argument

## Evidence

- Inner functions can access variables from the enclosing function's scope [[sources/learn-python-in-y-minutes]]
- `nonlocal total, count` allows modifying captured variables in `create_avg()` example [[sources/learn-python-in-y-minutes]]
- Closures are used to create specialized functions: `add_10 = create_adder(10)` then `add_10(3)` → 13 [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
