# blog.hgomez.net

My personal blog, built with [Hugo](https://gohugo.io/) and the [Stack theme](https://themes.gohugo.io/themes/hugo-theme-stack/) (v4), deployed to GitHub Pages via GitHub Actions.

History: WordPress → Octopress → Hutspot → Hugo.

## Stack

Everything is pinned in [`mise.toml`](mise.toml) (with checksums in
[`mise.lock`](mise.lock)) — mise is the single entrypoint
for both humans and agents:

- **Hugo** 0.172.0
- **Dart Sass** 1.109.0 (installed from the official release via mise's `http` backend; Hugo calls `sass --embedded`, so the native build is required)
- **usage** 7.6.0 (the task scripts are [Usage specs](https://usage.jdx.dev))
- **Plumber** 0.7.37 ([getplumber.io](https://getplumber.io)) — CI/CD security scanner, installed from GitHub releases via mise's `github` backend
- **ImageMagick** + **oxipng** (the `images` maintenance task)
- **Theme**: hugo-theme-stack v4.0.4, vendored in `themes/`

## Local setup

Install [mise](https://mise.jdx.dev/) once, then:

```bash
mise trust      # trust this repo's config (one time)
mise install    # install Hugo, Dart Sass and usage
```

## Tasks

Every operation is a task file in [`.mise/tasks/`](.mise/tasks), described with
[Usage](https://usage.jdx.dev): each one supports `--help` and parses its own
arguments and flags.

| Task | What it does |
| --- | --- |
| `mise run serve` | Dev server with live reload (`-p/--port`, `--drafts`, `--bind`, `--no-livereload`) |
| `mise run build` | Production build into `public/` (`--drafts`, `--base-url`) |
| `mise run check` | CI-style validation: build + assertions on key outputs |
| `mise run plumber` | Security scan of the repo's CI/CD config ([Plumber](https://getplumber.io)) |
| `mise run clean` | Remove `public/`, `resources/` and the Hugo build lock |
| `mise run new-post "<title>"` | Scaffold a draft post bundle under `content/post/` |
| `mise run redirects` | Ensure every post keeps its legacy `/post/<slug>/` alias |
| `mise run images` | Optimize content images (JPEG recompress, PNG lossless) |
| `mise run theme-update` | Update the vendored theme to the latest v4 release |

Pass task arguments after `--`:

```bash
mise run serve -- --port 8080
mise run build -- --base-url https://example.org/
mise run serve -- --help
```

The CI (`.github/workflows/hugo.yaml`) installs the same tools via
`jdx/mise-action` and runs the same `mise run build` task.

## URLs

- Posts: `/p/<slug>/` (see `permalinks` in `hugo.yaml`)
- Old `/post/<slug>/` URLs are preserved through Hugo `aliases` in each post's
  front matter; `mise run redirects` re-syncs them after adding or renaming posts.

## Comments

Disqus (`services.disqus.shortname` in `hugo.yaml`).