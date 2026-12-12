---
name: django-webfinger
description: Use and maintain django-webfinger, including installation, configuration, public APIs, and Django integration patterns.
---

# django-webfinger

Use this skill when changing or integrating django-webfinger. Keep guidance synchronized with `README.md`, public APIs, and the package implementation.

## Project structure

- Library code lives in `src/django_webfinger/`.
- Tests live in `tests/`.
- Django support and test settings follow `pyproject.toml`.

## Integration rules

- Prefer the package's existing public helpers and Django APIs.
- Keep configuration names and defaults consistent across code, docs, and tests.
- When behavior changes, update README examples and add focused tests.
- When a change requires users to rewrite code or settings, add migration steps under an upgrade skill or `CHANGELOG.md`.
