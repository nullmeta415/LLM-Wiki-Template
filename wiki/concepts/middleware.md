---
type: concept
name: "middleware"
related_concepts: ["request-response-lifecycle"]
related_entities: ["Django", "Middleware"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# middleware

## Definition

Django Middleware is a framework of hooks into Django's request/response processing. It's a light, low-level plugin system for globally altering Django's input or output.

## Why It Matters

Middleware allows you to process requests globally before they reach views and after views return responses, enabling cross-cutting concerns like security, session management, and caching.

## Variants / Approaches

- Middleware classes: Implement `__init__`, `__call__`, and optionally `process_view`, `process_template_response`, `process_exception`
- Order matters: Django processes middleware in the order listed in `MIDDLEWARE` setting
- Built-in middleware: Security, sessions, CSRF, authentication, messages, etc.
- Custom middleware: For application-specific global processing

## Evidence

- The power of Django lies in its Middleware and URL Routing [[sources/django-roadmap-from-beginner-to-advanced]]
- Every piece of middleware adds a tiny bit of latency to every request [[sources/django-roadmap-from-beginner-to-advanced]]
- Middleware processes requests before they reach views and after views return responses [[sources/django-roadmap-from-beginner-to-advanced]]
- Examples include security features like CSRF and XSS protection [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
