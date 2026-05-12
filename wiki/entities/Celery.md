---
type: entity
name: "Celery"
aliases: []
first_mentioned: "2026-05-10"
last_updated: "2026-05-10"
sources: ["django-roadmap-from-beginner-to-advanced"]
tags: ["task-queue", "django", "async"]
---

# Celery

## What

Celery is an asynchronous task queue/job queue based on distributed message passing. It is focused on real-time operation but supports scheduling as well.

## Context

Celery is commonly used with Django to handle background tasks, allowing time-consuming operations to be processed asynchronously outside the request-response cycle.

## Related Entities

- [[entities/Django]] — Web framework that integrates with Celery
- [[entities/Redis]] — Common message broker used with Celery
- [[entities/RabbitMQ]] — Alternative message broker for Celery
- [[entities/Task-Queues]] — General concept of background task processing

## Claims by Source

- [[sources/django-roadmap-from-beginner-to-advanced]] → Celery & Redis for Background Tasks are covered in Module 10
- [[sources/django-roadmap-from-beginner-to-advanced]] → Celery enables asynchronous task processing
- [[sources/django-roadmap-from-beginner-to-advanced]] → Uses Redis/RabbitMQ as message brokers
- [[sources/django-roadmap-from-beginner-to-advanced]] → Handles background tasks outside request-response cycle

## Contradictions

<!-- None found yet. -->
