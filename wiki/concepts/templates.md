---
type: concept
name: "templates"
related_concepts: ["views", "django-template-language"]
related_entities: ["Django"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# templates

## Definition

In Django, templates are text files that define the structure or layout of an output (usually HTML), using placeholders and logic that get replaced with actual values when the template is rendered. Django uses its own Django Template Language (DTL) for this purpose.

## Why It Matters

Templates separate presentation logic from business logic, allowing designers and developers to work independently. They enable reuse through template inheritance and inclusion tags.

## Variants / Approaches

- Template inheritance: base templates with blocks that child templates can override
- Template tags: `{% tag %}` for logic (loops, conditionals, includes)
- Template variables: `{{ variable }}` for inserting values
- Filters: `{{ variable|filter }}` for modifying display (date, truncate, etc.)
- Context: Dictionary of variables passed from view to template

## Evidence

- Templates handle HTML output in the MVT pattern [[sources/django-roadmap-from-beginner-to-advanced]]
- Example shows `render(request, 'courses.html', {'courses': courses})` [[sources/django-roadmap-from-beginner-to-advanced]]
- Django Template Language (DTL) provides tags and filters for templating [[sources/django-roadmap-from-beginner-to-advanced]]
- Template inheritance allows base templates with overridable blocks [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
