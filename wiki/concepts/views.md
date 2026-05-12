---
type: concept
name: "views"
related_concepts: ["request-response-lifecycle", "class-based-views", "function-based-views", "templates"]
related_entities: ["Django", "Class-Based-Views", "Function-Based-Views"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# views

## Definition

In Django, views are Python functions or classes that take a web request and return a web response. They contain the logic necessary to process user requests and interact with models and templates.

## Why It Matters

Views are where the application logic lives in Django. They bridge the gap between the data layer (models) and the presentation layer (templates), making them central to the MVT pattern.

## Variants / Approaches

- Function-Based Views (FBVs): Simple functions that take a request and return a response
- Class-Based Views (CBVs): Classes that inherit from Django's view classes, providing inheritance and mixins
- Views can return various response types: HttpResponse, JsonResponse, HttpResponseRedirect, etc.

## Evidence

- Example shows a simple FBV: `def hello_world(request): return HttpResponse("Hello, Django learner!")` [[sources/django-roadmap-from-beginner-to-advanced]]
- Example shows a CBV: `class CourseListView(ListView): ...` [[sources/django-roadmap-from-beginner-to-advanced]]
- Views must always return an HttpResponse object [[sources/django-roadmap-from-beginner-to-advanced]]
- Common mistake: forgetting to return statement in FBVs [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
