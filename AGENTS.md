# AGENTS.md

Guidance for coding agents working in this repository. Humans: see `README.md`.

## Ground rules

- **mise is the single entrypoint, locally and in CI.** We take a mise-centric approach for both local development and CI/CD pipelines: never invoke `hugo`, `sass`, or other tools directly; every operation is a task in `.mise/tasks/` (Usage scripts, each with `--help`). First run: `mise trust && mise install`.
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
7. Writing style: never use LLM-sounding phrasing in posts, notably no em-dashes (`—`); use commas or restructure the sentence instead.
8. Keep the repository light: **try to shrink image sizes with ImageMagick and oxipng** via `mise run images` — JPEGs are stripped and recompressed in place (original kept if the recompression is bigger), PNGs are losslessly optimized with oxipng. Before optimizing, keep the originals (see below); preview with `--dry-run`.
9. Before optimizing/shrinking screenshots, keep originals; `mise run images` optimizes in place.

## CI/CD & GitHub

- GitHub Actions workflows use **mise** (`jdx/mise-action`) and run the same tasks as locally.
- **All third-party GitHub Actions must be pinned to a full commit SHA** (never a mutable tag like `@v4`), with the version noted in a comment. Pin with least-privilege `permissions:` per workflow/job, and never echo secrets.
- The CI/CD config is scanned by **[Plumber](https://getplumber.io)** (`mise run plumber`). Plumber is pinned in `mise.lock` and **must be updated regularly** (keep the pinned version fresh via `mise outdate` / `mise upgrade plumber`).
- **All GHA pins must conform and are verified automatically** (`mise run gha-pins`, wired into `mise run check`): every `uses:` is pinned to a full commit SHA whose trailing comment (`# vX.Y.Z`) must resolve to that exact upstream commit — after any version bump, update the SHA and the comment together (Plumber releases often: check its latest tag via `mise outdate` or the GitHub API).
- **Versions documented in `README.md` must match the pinned ones** (verified by `mise run readme-versions`, wired into `mise run check`): after bumping a tool in `mise.toml` or the theme via `mise run theme-update` (which maintains `THEME_VERSION`), update the README's "Stack" section in the same change.

## Commits

- Commit messages: short imperative summary, e.g. `Add article: ...`, `Slim the repo and fix legacy content issues`.
- Only `content/`, config, tasks, docs — never build output.

## Pull requests

- PR titles and bodies must be written in **English** (the site, docs and commit history are all in English).