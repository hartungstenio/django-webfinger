# Contributing to django-webfinger

## Setup

Install [Hatch](https://hatch.pypa.io/) 1.18 or newer. Hatch manages every development environment; do not create a separate virtual environment manually.

Changes must work on every Python and Django version declared in `pyproject.toml`.

## Checks

```console
hatch test                            # current Python
hatch test tests/<test_file>.py       # a focused test file
hatch test --all                      # the full Python/Django matrix
hatch check code                      # Ruff lint
hatch check fmt                       # Ruff formatting
hatch check types                     # mypy and Pyrefly
hatch run deptry .                    # dependency declarations
```

## Tests

Every behavior change needs tests. Keep tests focused, and group related tests by class or module. Cover synchronous and asynchronous behavior when the public API provides both.

## Conventions

- Keep changes minimal and consistent with neighboring code.
- Preserve strict typing and existing type annotations.
- Follow the Ruff configuration and the 120-character line limit.
- Use Django APIs and existing project helpers rather than duplicating framework behavior.
- Keep synchronous and asynchronous variants behaviorally equivalent when both exist.
- Add user-visible changes to the `[Unreleased]` section of `CHANGELOG.md`.
- Update `README.md` when public APIs, configuration, installation, or usage change.

## Pull requests

Keep them small and focused. Describe what changed and why, how it was tested, and any breaking changes or migration or configuration steps required by users.
