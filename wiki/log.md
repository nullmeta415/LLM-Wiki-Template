---
type: log
format: "## [YYYY-MM-DD HH:MM] <operation> | <short-title>"
---

# Wiki Log

_Chronological, append-only. Do not reorder or edit past entries._
_Grep all entries: `grep "^## \[" wiki/log.md`_

---

## Format Reference
```
## [2026-04-19 14:30] ingest | Karpathy LLM Wiki Gist

- Pages created: [[sources/karpathy-llm-wiki]], [[entities/AndrejKarpathy]], [[concepts/compile-once-maintain-forever]]
- Pages updated: [[wiki/index]]
- Contradictions found: none
- Notes: First ingest. Source language: English.
```

```
## [2026-04-19 15:00] query | Unterschied Wiki vs RAG

- Query: "Was ist der Unterschied zwischen LLM-Wiki und RAG?"
- Pages consulted: [[concepts/compile-once-maintain-forever]], [[sources/karpathy-llm-wiki]]
- Filed as: none (User declined)
```

```
## [2026-04-19 16:00] lint | Weekly health check

- Orphans: [[entities/SomeName]] (no inbound links)
- Stubs: [[concepts/foo]] (32 words)
- Missing Concepts: "attention mechanism" (mentioned in 4 pages, no own page)
- Contradictions: [[sources/paper-a]] ↔ [[sources/paper-b]] on claim X
- Broken Links: none
- Index-Drift: none
- Report: [[lint-reports/2026-04-19]]
```

---

## [2026-05-07 00:00] ingest | Learn Python in Y Minutes

- Pages created: [[sources/learn-python-in-y-minutes]], [[entities/Python]], [[entities/GuidoVanRossum]], [[entities/LearnXInYMinutes]], [[concepts/list]], [[concepts/tuple]], [[concepts/dictionary]], [[concepts/set]], [[concepts/function]], [[concepts/class]], [[concepts/inheritance]], [[concepts/generator]], [[concepts/decorator]], [[concepts/iterator]], [[concepts/comprehension]], [[concepts/closure]], [[concepts/first-class-function]], [[concepts/match-case]]
- Pages updated: [[wiki/index]]
- Contradictions found: none
- Notes: Focus on all topics. Language: English. First ingest for this workspace.

## [2026-05-10 00:00] ingest | Django Roadmap-From Beginner to Advanced

- Pages created: [[sources/django-roadmap-from-beginner-to-advanced]], [[entities/Django]], [[entities/MVT]], [[entities/ORM]], [[entities/Middleware]], [[entities/Class-Based-Views]], [[entities/Function-Based-Views]], [[entities/Django-REST-Framework]], [[entities/Celery]], [[entities/Django-Channels]], [[concepts/model-view-template]], [[concepts/request-response-lifecycle]], [[concepts/project-vs-app]], [[concepts/models]], [[concepts/views]], [[concepts/templates]], [[concepts/urls]], [[concepts/middleware]], [[concepts/signals]], [[concepts/class-based-views]], [[concepts/function-based-views]], [[concepts/django-orm]], [[concepts/migrations]], [[concepts/admin-interface]], [[concepts/forms]], [[concepts/authentication]], [[concepts/security]], [[concepts/caching]], [[concepts/task-queues]], [[concepts/websockets]], [[concepts/deployment]], [[concepts/testing]]
- Pages updated: [[wiki/index]]
- Contradictions found: none
- Notes: Focus on everything. Language: English.

## [2026-05-12 00:00] ingest | Path expression

- Pages created: [[sources/path-expression]], [[entities/XPath]], [[concepts/query-language]], [[concepts/concurrency-control]], [[concepts/regular-expression]], [[concepts/graph-data-structure]], [[concepts/asynchronous-circuits]]
- Pages updated: [[wiki/index]]
- Contradictions found: none
- Notes: Focus on every aspect and every entity and concept. Language: English.