---
type: concept
name: "decorator"
related_concepts: ["function", "first-class-function", "closure"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# decorator

## Definition

A decorator is a callable that takes a function as input and returns a wrapped version of that function. Decorators use the `@` syntax to apply wrapping behavior declaratively. Without `functools.wraps`, the wrapper function replaces the original function's metadata (`__name__`, `__doc__`).

## Why It Matters

Decorators are Python's primary mechanism for aspect-oriented concerns (logging, timing, authentication) without modifying function bodies. They are the foundation of frameworks like Flask and are used extensively for code that needs to wrap other code.

## Variants / Approaches

- Basic decorator: a function that takes a function and returns a wrapped function
- `@functools.wraps(func)`: preserves original function metadata in the wrapper
- Decorators with arguments: a decorator factory (function returning a decorator)

## Evidence

- Decorators are syntactic sugar: `@log_function` above `def my_function():` is equivalent to `my_function = log_function(my_function)` [[sources/learn-python-in-y-minutes]]
- Without `functools.wraps`, `my_function.__name__` becomes `"wrapper"` instead of `"my_function"` [[sources/learn-python-in-y-minutes]]
- `functools.wraps(func)` copies `__name__`, `__doc__`, and other metadata to the wrapper [[sources/learn-python-in-y-minutes]]
- Decorators make code easier to read by declaring wrapping behavior at definition time [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
