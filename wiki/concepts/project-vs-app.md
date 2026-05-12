---
type: concept
name: "project-vs-app"
related_concepts: ["models", "views", "settings"]
related_entities: ["Django"]
sources: ["django-roadmap-from-beginner-to-advanced"]
evergreen: false
---

# project-vs-app

## Definition

In Django, a Project is the entire web application and its configurations (settings, URLs, WSGI/ASGI), while an App is a self-contained module that does one specific thing (e.g., a blog system, polling system, or user manager).

## Why It Matters

This distinction enables reusability and maintainability. Apps can be developed independently and plugged into multiple projects, promoting clean architecture and separation of concerns.

## Variants / Approaches

- Project: Contains manage.py, settings.py, urls.py, wsgi/asgi.py
- App: Contains models.py, views.py, templates/, tests/, migrations/, admin.py, apps.py
- Project can contain multiple apps; an app can be used in multiple projects
- Apps must be registered in INSTALLED_APPS in settings.py

## Evidence

- Project = Global settings + URL routing + Configuration; App = Models + Views + Logic for a specific feature [[sources/django-roadmap-from-beginner-to-advanced]]
- Register apps in settings.py via INSTALLED_APPS list [[sources/django-roadmap-from-beginner-to-advanced]]
- Think of Project as Shopping Mall (provides infrastructure) and App as Store inside mall (can be moved to different malls) [[sources/django-roadmap-from-beginner-to-advanced]]
- Settings.py is the brain of the project; models.py is the heart of the app [[sources/django-roadmap-from-beginner-to-advanced]]

## Open Questions

-

## Contradictions

<!-- None found yet. -->
