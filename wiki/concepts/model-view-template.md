---
type: concept
name: "model-view-template"
related_concepts: ["models", "views", "templates", "request-response-lifecycle"]
related_entities: ["Django", "MVT"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# model-view-template

## Definition

Model-View-Template (MVT) is Django's architectural pattern that separates concerns into three components: Model (data layer and database logic), View (request handling and business logic), and Template (presentation layer and HTML rendering).

## Why It Matters

MVT provides clean separation of concerns, making Django applications maintainable and scalable. Unlike traditional MVC, Django handles the "Controller" logic within the framework itself, allowing developers to focus on the three MVT components.

## Variants / Approaches

- Model: Defines data structure using Django ORM classes
- View: Handles request logic (can be function-based or class-based)
- Template: Handles presentation using Django Template Language (DTL)
- URL Configuration: Maps URLs to views (part of the View layer in practice)

## Evidence

- Django follows the MVT pattern where Models handle data, Views handle logic, Templates handle presentation [[sources/django-roadmap-from-beginner-to-advanced]]
- MVT analogy: Model = Chef/Pantry, View = Waiter, Template = Presentation [[sources/django-roadmap-from-beginner-to-advanced]]
- Framework handles the 'Controller' part via URL dispatcher and internal core [[sources/django-roadmap-from-beginner-to-advanced]]
- Each component can be developed and tested independently [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
