---
type: concept
name: "inheritance"
related_concepts: ["class", "first-class-function"]
related_entities: ["Python"]
sources: ["learn-python-in-y-minutes"]
evergreen: false
---

# inheritance

## Definition

Inheritance allows a child class to acquire the attributes and methods of a parent class. Python supports single inheritance (one parent) and multiple inheritance (multiple parents). The Method Resolution Order (MRO) determines the order in which classes are searched for attributes and methods.

## Why It Matters

Inheritance enables code reuse and polymorphism. Multiple inheritance allows composing behavior from several sources, but the MRO must be understood to predict which method executes. The `super()` function resolves to the next class in the MRO.

## Variants / Approaches

- Single inheritance: `class Superhero(Human):` inherits from one parent
- Multiple inheritance: `class Batman(Superhero, Bat):` inherits from multiple parents
- Using `super()`: calls the parent's method per the MRO
- Explicit parent call: `ParentClass.__init__(self, ...)` — needed in multiple inheritance when `super()` alone is insufficient
- MRO inspection: `ClassName.__mro__` or `help(ClassName)`

## Evidence

- `super()` only resolves to the next class in the MRO list, not all parents [[sources/learn-python-in-y-minutes]]
- In multiple inheritance, explicitly calling each parent's `__init__` may be necessary [[sources/learn-python-in-y-minutes]]
- `__mro__` attribute shows the method resolution order [[sources/learn-python-in-y-minutes]]
- Child classes can override parent methods (e.g., `sing()` in Superhero overrides Human's `sing()`) [[sources/learn-python-in-y-minutes]]
- `isinstance()` checks instance type; `type()` checks exact type; `issubclass()` checks inheritance [[sources/learn-python-in-y-minutes]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
