---
name: release
description: Prepare and publish a new django-webfinger release.
disable-model-invocation: true
---

# Release django-webfinger

A release has two stages: prepare the changelog in a pull request, then publish after the user confirms the merge. Never merge or publish automatically.

Conventions:

- Follow Semantic Versioning.
- Tags use `v<version>` and release names omit the `v`.
- The package version comes from the repository tag through hatch-vcs; there is no version to edit in source code.

## Prepare the changelog

1. Start from a clean, up-to-date `main`.
2. Read the `[Unreleased]` section of `CHANGELOG.md`; stop if it is empty.
3. Ask the user to confirm the version.
4. Create `chore/release-<version>` from `origin/main`.
5. Move the entries into a dated `## [<version>] - YYYY-MM-DD` section and leave `[Unreleased]` empty.
6. Commit as `🔧 prepare the changelog for <version>`, push, and open a PR to `main`.

## Publish

Ask the user to confirm before creating a tag or GitHub release. Tags must point to the changelog commit on `main`, and the `hatch version` result must match the requested version.
