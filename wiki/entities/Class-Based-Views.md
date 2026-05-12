---
type: entity
name: "Class-Based Views"
aliases: ["CBVs"]
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["django", "views"]
---

# Class-Based Views (CBVs)

## What

Class-Based Views in Django are views implemented as Python classes rather than functions. They provide inheritance and mixins for reusable view logic, organizing common patterns into reusable components.

## Context

CBVs are an alternative to Function-Based Views (FBVs) that leverage object-oriented programming principles to reduce code duplication and promote reuse through inheritance and mixins.

## Related Entities

- [[entities/Django]] — Web framework that provides CBVs
- [[entities/Function-Based-Views]] — Alternative view implementation in Django
- [[entities/View]] — General concept of views in web frameworks
- [[entities/Mixins]] — Reusable components that can be combined with CBVs

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → Class-Based Views (CBVs) & Mixins are covered in Module 6
- [[sources/django-roadmap-from-beginner-to-advanced]] → CBVs provide inheritance and mixins for reusable view logic
- [[sources/django-roadmap-from-beginner-to-advanced]] → Example shows CourseListView inheriting from ListView
- [[sources/django-roadmap-from-beginner-to-advanced]] → CBVs allow advanced filtering at the architectural level

## Contradictions

<!-- None found yet. -->
