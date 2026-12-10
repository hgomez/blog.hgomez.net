# Decisions

Chronological log of significant decisions in this repository.

## 2026-12-10 — Writing style rules for posts

- No LLM-sounding phrasing in articles, notably no em-dashes (`—`); use
  commas or restructure the sentence instead. Recorded in `AGENTS.md`.

## 2026-12-10 — New article: local LLM on consumer hardware

- Added post `content/post/20261210-RTX3060-Strata-Qwen4-35B-A3B/` covering
  [Strata Engine](https://github.com/Niko1221/Strata) running Qwen4-35B-A3B
  (GSQ-RCO-IQ3_XXS) on an RTX 3060 12 GB (Fedora 45, i5 12th gen, 32 GB DDR4).
- Measured results documented in the post: ~120 tok/s generation (peaks ~160),
  ~1,378 tok/s prefill, 9–10 GB VRAM, ~17 W draw.
- Screenshots copied from `~/Images` into the bundle and renamed to
  lowercase-kebab-case (`strata-qwen.png`, `strata-chat.png`) per repo convention.
- The post's front matter notes it was drafted with the local LLM described.

## 2025 — Plumber for CI/CD security

- Adopted [Plumber](https://getplumber.io) (pinned 0.7.36 via mise's `github`
  backend) to scan the GitHub Actions CI config; task `mise run plumber`.
- Plumber must be **updated regularly**: keep the version pinned in `mise.lock`
  fresh so the scan keeps up with new supply-chain checks.
- Companion rule: all third-party GitHub Actions are pinned to a full commit
  SHA (never a mutable tag), with least-privilege `permissions:`.

## 2025 — Repo slimming and legacy content fixes

- Removed build artifacts and legacy content issues so the repo contains only
  source, tasks, and vendored theme.

## 2024 — Image optimization with ImageMagick and oxipng

- Adopted **ImageMagick** (strip metadata + recompress, quality 85) for JPEGs
  and **oxipng** (lossless) for PNGs, wrapped in the `mise run images` task
  that rewrites files under `content/` in place. Originals are kept before
  optimizing; recompressed JPEGs are kept only when smaller. We should
  consistently try to reduce image sizes with these tools to keep the repo
  and the site light.

## 2024 — mise as the single entrypoint (DevEx/AgentEx)

- Migrated from ad-hoc tooling to **mise** for all tool installs (pinned with
  checksums in `mise.lock`) and all operations as Usage task scripts in
  `.mise/tasks/`. Deliberate mise-centric approach for both local development
  and CI/CD: CI uses the same tools via `jdx/mise-action` and runs the same
  `mise run build`.
- Upgraded to **Hugo 0.172.0** with **Stack theme v4** (vendored in `themes/`).
- Dart Sass is installed via mise's `http` backend because Hugo calls
  `sass --embedded` (native build required); no glibc-compatible aqua package exists.

## Earlier — URL scheme

- Post permalinks are `/p/<slug>/`; legacy `/post/<slug>/` URLs are preserved via
  Hugo `aliases` in front matter, kept in sync by the idempotent
  `mise run redirects` task.
- Blog history: WordPress → Octopress → Hutspot → Hugo.