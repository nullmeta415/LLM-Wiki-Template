---
type: entity
name: "ORM"
aliases: ["Object-Relational Mapping"]
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["database", "django"]
---

# ORM (Object-Relational Mapping)

## What

Django's ORM is a system that allows developers to interact with databases using Python objects instead of writing raw SQL. It maps database tables to Model classes and rows to instances of those classes.

## Context

The ORM is a core part of Django's "batteries-included" philosophy, providing database abstraction that works with multiple backends (PostgreSQL, MySQL, SQLite, etc.) through a consistent Python API.

## Related Entities

- [[entities/Django]] — Web framework that includes the ORM
- [[entities/Models]] — The classes that define database structure
- [[entities/Migrations]] — System for propagating schema changes
- [[entities/Admin-Interface]] — Auto-generated interface for managing data

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → Django ORM provides database abstraction with Model classes
- [[sources/django-roadmap-from-beginner-to-advanced]] → QuerySet API enables filtering, ordering, and chaining
- [[sources/django-roadmap-from-beginner-to-advanced]] → Migration system manages schema changes over time
- [[sources/django-roadmap-from-beginner-to-advanced]] → Supports relationships: ForeignKey, ManyToManyField, OneToOneField

## Contradictions

<!-- None found yet. -->
