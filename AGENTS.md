# Agent instructions

Follow `CONTRIBUTING.md`.

## Repository tooling

- Follow `CONTRIBUTING.md`.
- Keep changes minimal and consistent with neighboring code.
- Update `src/django_webfinger/.agents/skills/django-webfinger/SKILL.md` whenever a change affects public APIs, configuration, installation, or recommended usage.
- Add migration guidance to the package upgrade skill when a change requires users to rewrite code or settings.
- Run the focused test file first, then `hatch test --all` and every check in `CONTRIBUTING.md` before finishing.
- Commit messages should start with an emoji matching the change type: ✨ feat, 🐛 fix, 📝 docs, 🎨 style, ♻️ refactor, ⚡ perf, ✅ test, 📦 build, 👷 ci, or 🔧 chore.
