---
type: entity
name: "MVT"
aliases: ["Model-View-Template"]
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["architecture", "pattern", "django"]
---

# MVT (Model-View-Template)

## What

MVT is Django's architectural pattern that separates concerns into three components: Model (data and database logic), View (request handling and business logic), and Template (presentation layer and HTML rendering).

## Context

This is the core architectural pattern used by Django, distinguishing it from traditional MVC by handling the "Controller" logic within the framework itself.

## Related Entities

- [[entities/Django]] — Uses MVT as its architectural pattern
- [[entities/Models]] — Data layer component
- [[entities/Views]] — Logic layer component
- [[entities/Templates]] — Presentation layer component

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → Django follows the MVT (Model-View-Template) pattern
- [[sources/django-roadmap-from-beginner-to-advanced]] → Model = Chef/Pantry, View = Waiter, Template = Presentation (restaurant analogy)
- [[sources/django-roadmap-from-beginner-to-advanced]] → Framework handles the 'Controller' part via URL dispatcher and internal core

## Contradictions

<!-- None found yet. -->
