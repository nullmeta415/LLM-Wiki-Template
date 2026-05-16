---
type: entity
name: "PyPy"
aliases: []
first_mentioned: "2026-05-12"
last_updated: "2026-05-12"
sources: ["sources/python-complete-roadmap"]
tags: ["python", "jit-compiler"]
---

# PyPy

## What

PyPy is an alternative implementation of the Python programming language that features a Just-In-Time (JIT) compiler. It aims to improve the execution speed of Python programs while maintaining compatibility with the CPython implementation.

## Context

PyPy is relevant for Python developers seeking performance improvements, especially for long-running processes where the JIT compilation overhead is amortized over many executions.

## Related Entities

- [[entities/Python]] — The reference implementation of the Python language
- [[entities/NumPy]] — Numerical library that may have different performance characteristics under PyPy

## Claims by Source

- [[sources/python-complete-roadmap]] → Advanced setups often involve PyPy (a JIT compiler for speed) to bypass GIL limitations or improve performance

## Contradictions

<!-- None found yet. -->