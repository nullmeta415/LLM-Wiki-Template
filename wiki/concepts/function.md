---
type: concept
name: "function"
related_concepts: ["first-class-function", "closure", "decorator", "lambda", "comprehension"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# function

## Definition

A function in Python is a first-class object defined with the `def` keyword. Functions can take positional arguments, keyword arguments, variable-length positional arguments (`*args`), and variable-length keyword arguments (`**kwargs`). They can return single or multiple values (as a tuple).

## Why It Matters

Functions are the primary unit of code organization in Python. The ability to accept and return functions makes Python powerful for higher-order programming, decorators, and functional programming patterns.

## Variants / Approaches

- Basic: `def add(x, y): return x + y`
- Keyword arguments: `add(y=6, x=5)` — order doesn't matter
- `*args`: variable positional arguments, received as a tuple
- `**kwargs`: variable keyword arguments, received as a dict
- Default arguments: `def f(x, y=10): ...`
- Lambda (anonymous): `lambda x: x > 2`
- Multiple return values: `return y, x` — returned as a tuple

## Evidence

- Functions are first-class: can be passed as arguments, returned from other functions, assigned to variables [[sources/learn-python-in-y-minutes]]
- `global` keyword allows modifying module-level variables from inside a function [[sources/learn-python-in-y-minutes]]
- `nonlocal` keyword allows modifying variables in enclosing (non-global) scope [[sources/learn-python-in-y-minutes]]
- Higher-order functions: `map()`, `filter()` work with function arguments [[sources/learn-python-in-y-minutes]]
- Nested functions (closures) capture enclosing scope variables [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
