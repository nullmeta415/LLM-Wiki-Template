---
type: concept
name: "urls"
related_concepts: ["request-response-lifecycle", "views"]
related_entities: ["Django"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# urls

## Definition

In Django, URLconf (URL configuration) is a set of patterns that Django tries to match against the requested URL to find the correct view. It lives in the `urls.py` file and maps URL patterns to views.

## Why It Matters

URLs are the entry point to Django applications. Clean, well-structured URLs improve usability and SEO, and the URLconf is where you route requests to the appropriate view logic.

## Variants / Approaches

- `path()`: Simple URL patterns (since Django 2.0)
- `re_path()`: Regular expression-based URL patterns
- Including other URLconfs: `include()` for modular URL configuration
- Path converters: `<int:year>`, `<slug:slug>`, `<uuid:id>`, etc.
- Named URLs: `name` argument for reversing URLs in templates and code

## Evidence

- Example shows `path('welcome/', views.say_hi)` [[sources/django-roadmap-from-beginner-to-advanced]]
- URLconf lives in `urls.py` and maps patterns to views [[sources/django-roadmap-from-beginner-to-advanced]]
- Path converters allow capturing parts of the URL as arguments [[sources/django-roadmap-from-beginner-to-advanced]]
- `include()` enables splitting URLconf by app [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
