# AGENTS.md

Guidance for coding agents working in this repository. Humans: see `README.md`.

## Ground rules

- **mise is the single entrypoint.** Never invoke `hugo`, `sass`, or other tools directly; every operation is a task in `.mise/tasks/` (Usage scripts, each with `--help`). First run: `mise trust && mise install`.
- **Never edit `public/`, `resources/`, or `themes/` by hand.** `public/` is build output; the Stack theme is vendored and updated only via `mise run theme-update`.
- **Before finishing any change**, run `mise run check` (CI-style validation). For CI/CD config changes, also run `mise run plumber`.

## Writing a post

1. Scaffold with `mise run new-post "<Title>"` — creates `content/post/<YYYYMMDD>-<slug>/index.md` as a **draft**. Or hand-write the bundle for full control (front matter in TOML `+++`, like all existing posts).
2. Post bundle layout: `index.md` + images **inside the bundle folder**, referenced by relative path in markdown; the front matter `image` key picks the card/OG image (lowercase-kebab-case filename, e.g. `strata-qwen.png`).
3. Front matter conventions (TOML):
   ```toml
   +++
   title = '...'
   aliases = [ "/post/<bundle-dir-name>/" ]   # legacy URL redirect — keep it
   date = YYYY-MM-DDTHH:MM:SS+01:00
   draft = true
   tags = [ ... ]
   categories = [ ... ]
   image = '...'
   +++
   ```
4. After adding or renaming posts, run `mise run redirects` (idempotent) so every post keeps its `/post/<slug>/` alias. Canonical URLs are `/p/<slug>/` (see `permalinks` in `hugo.yaml`).
5. Keep `draft = true` until the post is complete, then flip it. Preview with `mise run serve -- --drafts`.
6. Language: posts are in **English** (site locale is `en-us`).
7. Before optimizing/shrinking screenshots, keep originals; `mise run images` optimizes in place.

## Commits

- Commit messages: short imperative summary, e.g. `Add article: ...`, `Slim the repo and fix legacy content issues`.
- Only `content/`, config, tasks, docs — never build output.