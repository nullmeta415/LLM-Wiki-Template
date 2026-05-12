---
type: concept
name: "asynchronous-circuits"
related_concepts: ["path-expression", "concurrency-control", "finite-state-machine"]
related_entities: []
sources: ["sources/path-expression"]
evergreen: true
---

# asynchronous-circuits

## Definition

Asynchronous circuits are digital circuits that operate without a global clock signal. Instead, they use handshaking protocols or other synchronization mechanisms to coordinate the flow of data between components.

## Why It Matters

Asynchronous circuits can offer advantages in power consumption, electromagnetic interference, and modularity compared to synchronous circuits. They are particularly relevant in contexts where timing variations or process variations are significant.

## Variants / Approaches

- Delay-insensitive circuits
- Bundled-data asynchronous circuits
- Quasi-delay-insensitive (QDI) circuits
- Handshake-based asynchronous circuits
- Clockless processors

## Evidence

- [[sources/path-expression]] → Path expressions are useful for controlling the behavior of complicated asynchronous circuits
- [[sources/path-expression]] → The finite state assumption may be even more reasonable at the hardware level than at the monitor level

## Open Questions

- How do asynchronous circuits compare to synchronous circuits in terms of design complexity and verification?
- What tools and methodologies are available for designing and testing asynchronous circuits?

## Contradictions

<!-- None found yet. -->