---
type: concept
name: "request-response-lifecycle"
related_concepts: ["model-view-template", "urls", "views", "middleware"]
related_entities: ["Django"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# request-response-lifecycle

## Definition

The Request-Response lifecycle in Django is the sequence of steps that occurs when a client makes a request to the server and receives a response. It involves URL routing, middleware processing, view execution, and template rendering.

## Why It Matters

Understanding the request-response lifecycle is crucial for debugging Django applications, optimizing performance, and knowing where to implement custom logic (middleware, signals, etc.).

## Variants / Approaches

- Basic flow: URL → View → Template → Response
- With middleware: Request → Middleware → View → Middleware → Response
- With class-based views: URL → CBV as_view() → HTTP method handler (get, post, etc.)

## Evidence

- Django's request-response lifecycle: URL routing → View logic → HttpResponse [[sources/django-roadmap-from-beginner-to-advanced]]
- When a URL is entered, Django: 1) looks at urls.py for match, 2) calls the linked Python function (view), 3) view returns HttpResponse [[sources/django-roadmap-from-beginner-to-advanced]]
- Middleware processes requests before they reach views and after views return responses [[sources/django-roadmap-from-beginner-to-advanced]]
- HttpRequest contains metadata (headers, user-agent, GET/POST data); HttpResponse is what views must return [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
