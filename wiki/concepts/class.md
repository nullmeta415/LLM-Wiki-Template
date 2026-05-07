---
type: concept
name: "class"
related_concepts: ["inheritance", "first-class-function"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# class

## Definition

A class in Python is a blueprint for creating objects, defined with the `class` statement. Classes can have class attributes (shared by all instances), instance attributes (per-object), instance methods (first argument `self`), class methods (`@classmethod`, first argument `cls`), static methods (`@staticmethod`), and properties (`@property` with optional setter/deleter).

## Why It Matters

Classes are the foundation of object-oriented programming in Python. The descriptor protocol (`@property`, `@staticmethod`, `@classmethod`) and special methods (`__init__`, `__str__`, `__repr__`) enable rich object behavior and operator overloading.

## Variants / Approaches

- Basic class with `__init__`: `class Human: def __init__(self, name): self.name = name`
- Class attributes: shared across all instances
- Special methods (dunders): `__init__`, `__str__`, `__repr__`, etc.
- `@property`: turns a method into a read-only attribute; `.setter` and `.deleter` for write/delete
- `@classmethod`: receives the class as first argument; shared across instances
- `@staticmethod`: no class or instance reference; behaves like a regular function namespaced to the class

## Evidence

- `self` is the conventional name for the first argument of instance methods [[sources/learn-python-in-y-minutes]]
- Dunder methods like `__init__`, `__str__`, `__repr__` are special methods used by Python internally [[sources/learn-python-in-y-minutes]]
- `@property` creates a getter; `@<prop>.setter` and `@<prop>.deleter` define setter and deleter [[sources/learn-python-in-y-minutes]]
- `if __name__ == "__main__":` guards ensure code only runs when the module is the main program [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
