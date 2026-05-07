---
type: concept
name: "dictionary"
related_concepts: ["list", "tuple", "set"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# dictionary

## Definition

A dictionary (dict) is a mutable collection of key-value pairs in Python. Keys must be immutable (hashable) types such as ints, floats, strings, or tuples. Values can be of any type. As of Python 3.7, dictionaries maintain insertion order.

## Why It Matters

Dictionaries are the primary mapping type in Python, used for fast lookups, structured data, and as the underlying structure for keyword arguments (`**kwargs`).

## Variants / Approaches

- Prefilled: `{"one": 1, "two": 2}`
- Empty dict: `{}`
- Safe access: `get(key, default)` avoids KeyError
- Conditional insert: `setdefault(key, value)` only inserts if key is missing
- Dictionary unpacking (Python 3.5+): `{"a": 1, **{"b": 2}}`

## Evidence

- Keys must be immutable types; using a list as a key raises TypeError [[sources/learn-python-in-y-minutes]]
- `keys()`, `values()`, `items()` return view objects; wrap in `list()` to materialize [[sources/learn-python-in-y-minutes]]
- `in` checks test key existence: `"one" in filled_dict` [[sources/learn-python-in-y-minutes]]
- Python 3.7+ maintains insertion order of keys [[sources/learn-python-in-y-minutes]]
- `update()` merges another dict into the current one [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
