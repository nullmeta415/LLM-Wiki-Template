---
type: concept
name: "models"
related_concepts: ["django-orm", "migrations", "admin-interface"]
related_entities: ["Django", "ORM"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# models

## Definition

In Django, Models are Python classes that define the structure of your database data. Each model maps to a single database table, and each attribute of the model represents a database field.

## Why It Matters

Models are the single source of truth for your data in Django. They contain the essential fields and behaviors of the data you're storing, and Django follows the DRY principle by automatically deriving database schema from your model definitions.

## Variants / Approaches

- Field types: CharField, TextField, IntegerField, DateTimeField, BooleanField, ForeignKey, ManyToManyField, etc.
- Model methods: Custom methods defined on the model class
- Meta options: Configuration class for model metadata (ordering, verbose names, etc.)
- Model managers: Custom QuerySet interfaces (objects = models.Manager())

## Evidence

- Models define database structure using field types [[sources/django-roadmap-from-beginner-to-advanced]]
- Example shows Course model with CharField and TextField [[sources/django-roadmap-from-beginner-to-advanced]]
- Models are used with Django ORM for database operations [[sources/django-roadmap-from-beginner-to-advanced]]
- Model relationships: ForeignKey, ManyToManyField, OneToOneField [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
