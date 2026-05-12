---
type: concept
name: "signals"
related_concepts: ["request-response-lifecycle", "middleware"]
related_entities: ["Django"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# signals

## Definition

Django Signals are a form of inter-process communication that allows certain senders to notify a set of receivers when certain actions have occurred. They enable decoupled applications to get notified when events happen elsewhere in the framework.

## Why It Matters

Signals promote loose coupling between components, allowing different parts of a Django application to communicate without direct dependencies. They're particularly useful for triggering side effects when model instances are saved, deleted, or when users log in/out.

## Variants / Approaches

- Built-in signals: `pre_save`, `post_save`, `pre_delete`, `post_delete`, `migrated`, `request_started`, etc.
- Custom signals: Define your own signals using `django.dispatch.Signal()`
- Signal receivers: Functions decorated with `@receiver` or connected manually
- Connecting signals: `pre_save.connect(my_handler, sender=MyModel)`

## Evidence

- Signals are connected during app startup in the `ready()` method of AppConfig [[sources/django-roadmap-from-beginner-to-advanced]]
- Used to avoid AppRegistryNotReady errors by importing signals in ready() [[sources/django-roadmap-from-beginner-to-advanced]]
- Enable decoupled applications to get notified when certain actions occur [[sources/django-roadmap-from-beginner-to-advanced]]
- Commonly used for audit trails, notifications, and cache invalidation [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
