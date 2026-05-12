---
type: entity
name: "Function-Based Views"
aliases: ["FBVs"]
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["django", "views"]
---

# Function-Based Views (FBVs)

## What

Function-Based Views in Django are views implemented as Python functions that take a request object and return a response object. They are the simpler, more straightforward way to create views in Django.

## Context

FBVs are the traditional way to create views in Django, offering direct control over the request-response cycle with minimal boilerplate.

## Related Entities

- [[entities/Django]] — Web framework that provides FBVs
- [[entities/Class-Based-Views]] — Alternative view implementation in Django
- [[entities/View]] — General concept of views in web frameworks

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → Function-Based Views (FBV) are covered in Module 3
- [[sources/django-roadmap-from-beginner-to-advanced]] → Example shows a simple FBV that returns HttpResponse
- [[sources/django-roadmap-from-beginner-to-advanced]] → FBVs must always return an HttpResponse object
- [[sources/django-roadmap-from-beginner-to-advanced]] → Common mistake: forgetting to return statement in FBVs

## Contradictions

<!-- None found yet. -->
