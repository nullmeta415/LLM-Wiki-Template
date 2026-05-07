---
type: concept
name: "first-class-function"
related_concepts: ["function", "closure", "decorator", "higher-order-function"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# first-class-function

## Definition

A first-class function is a function that is treated as a first-class citizen: it can be passed as an argument to other functions, returned as a value from functions, assigned to variables, and stored in data structures. Python functions have all these properties.

## Why It Matters

First-class functions are the foundation of higher-order programming in Python. They enable decorators, callbacks, function factories, and functional programming patterns (`map`, `filter`).

## Variants / Approaches

- Assign to variable: `f = add` then `f(1, 2)` calls `add(1, 2)`
- Pass as argument: `map(add, [1, 2, 3])`
- Return from function: `create_adder(10)` returns an adder function
- Store in data structures: `[add, subtract, multiply]`

## Evidence

- Python functions can be assigned to variables, passed as arguments, and returned from functions [[sources/learn-python-in-y-minutes]]
- `map(add_10, [1, 2, 3])` passes a function as an argument to `map()` [[sources/learn-python-in-y-minutes]]
- `create_adder(x)` returns a function that captures `x` — a function factory [[sources/learn-python-in-y-minutes]]
- `lambda` creates anonymous first-class functions: `(lambda x: x > 2)(3)` → True [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
