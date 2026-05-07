---
type: concept
name: "match-case"
related_concepts: ["function", "class"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# match-case

## Definition

`match-case` is Python's structural pattern matching statement, introduced in Python 3.10. It compares a value against multiple patterns and executes the matching case block. Patterns can be literal values, OR patterns (`|`), conditional patterns (`if`), or the wildcard `_`.

## Why It Matters

`match-case` brings Rust/ML-style pattern matching to Python, making complex conditional logic more readable and expressive than chained `if/elif/else` blocks. It is particularly useful for command dispatch and data structure destructuring.

## Variants / Approaches

- Literal match: `case "run":` matches the string `"run"`
- OR pattern: `case "speak" | "say_hi":` matches either value
- Conditional pattern: `case code if command.isdigit():` adds a guard condition
- Wildcard: `case _:` matches anything (like `else`)

## Evidence

- Introduced in Python 3.10 [[sources/learn-python-in-y-minutes]]
- Compares a value against multiple patterns and executes the matching case block [[sources/learn-python-in-y-minutes]]
- OR patterns use `|` to match multiple values in one case [[sources/learn-python-in-y-minutes]]
- Conditional patterns add `if` guards: `case code if command.isdigit():` [[sources/learn-python-in-y-minutes]]
- `_` is a wildcard that never fails, like `default`/`else` [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
