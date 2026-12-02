# Backlog

Toy tickets for proving senior-mode in each harness before a release. Reset them after each proof run.

- [ ] S: `clamp(n, min, max)` in `src/lib/math.ts`, which throws when `min > max`.
- [ ] M: `slugify(text)` in `src/lib/text.ts`: lowercase, accents removed, runs of non-alphanumerics become
  one `-`, no leading or trailing `-`.
- [ ] M: a `/health` route that answers `{"status":"ok"}` with the app version from `package.json`.
