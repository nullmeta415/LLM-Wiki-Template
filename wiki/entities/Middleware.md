---
type: entity
name: "Middleware"
aliases: []
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["django", "web-framework"]
---

# Middleware

## What

Django Middleware is a framework of hooks into Django's request/response processing. It's a light, low-level plugin system for globally altering Django's input or output.

## Context

Middleware components process every request and response in Django, enabling cross-cutting concerns like security, session management, and caching to be applied globally.

## Related Entities

- [[entities/Django]] — Web framework that uses middleware
- [[entities/Signals]] — Another decoupling mechanism in Django
- [[entities/Request-Response-Lifecycle]] — The flow that middleware participates in

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → The power of Django lies in its Middleware and URL Routing
- [[sources/django-roadmap-from-beginner-to-advanced]] → Every piece of middleware adds a tiny bit of latency to every request
- [[sources/django-roadmap-from-beginner-to-advanced]] → Middleware processes requests before they reach views and after views return responses
- [[sources/django-roadmap-from-beginner-to-advanced]] → Examples include security features like CSRF and XSS protection

## Contradictions

<!-- None found yet. -->
