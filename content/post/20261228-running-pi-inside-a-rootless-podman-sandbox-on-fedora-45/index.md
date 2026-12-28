+++
title = 'Running pi inside a rootless Podman sandbox on Fedora 45'
aliases = [ "/post/20261228-running-pi-inside-a-rootless-podman-sandbox-on-fedora-45/" ]
date = 2026-12-28T13:39:51+01:00
draft = false
tags = [ 'AI', 'LLM', 'Homelab', 'Podman', 'Security' ]
categories = [ 'Tech' ]
image = 'sandbox-strata-pi-working.png'
+++

pi runs coding agents against local and remote models, and on my Fedora 45 machine I wanted the agent to work in a sandbox: a rootless Podman container, a dedicated non-root user, and no host credentials baked into the image. This post walks through the whole setup: the container image (pi-sandbox), the launcher script (pi-box), how secrets are injected, how state persists across restarts, how to reset to a clean slate, and what turned out to be true about clipboard access from inside the container (spoiler: OSC 52 does not work on VTE 8403).

It is preferable not to give a coding agent full access to your working environment. Agent activity should be isolated as much as possible: its own workspace, its own credentials, no reach into the rest of the machine. The report [What Does Claude Actually See?](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md), a field guide to client-side risk-control reporting in Claude Desktop and Claude Code CLI, decided me to look at how to isolate pi.dev best. In the end, pi.dev only gets a limited PAT scoped to the work it has to do, inside the sandbox, and the models stay on the host.

## Why a sandbox at all

- Agents run arbitrary commands. A container isolates filesystem writes, and rootless Podman keeps the whole thing user-owned, no daemon as root.
- Local Strata models are served over HTTP on the host. `--network=host` (when enabled) lets the container reach them without exposing anything beyond the host's own ports.
- The host machine keeps its own toolchain and dotfiles. The container gets its own `.pi`, `.cargo`, `.rustup`, and mise state, mounted from a dedicated directory so restarts do not lose work.

## The image: pi-sandbox

The image lives in `~/containers/pi-sandbox/Containerfile` and is built with:

```bash
podman build -t pi-sandbox:fedora ~/containers/pi-sandbox/Containerfile
```

It is based on Fedora 45 with a dedicated non-root agent user (`uid 1000`) and `/workspace` as the working directory.

Key points from the build:

- **Toolchain pinning.** Python 3 stays available for agent operations, alongside a C/C++ toolchain for building native deps. Node (26.15.1), pi (1.12.0), gh (2.108.0), Go (1.27.5), Rust (1.101.0), and Plumber (0.7.40) are pinned through `ARG` values and installed via mise, so every rebuild is reproducible. Rust now goes through mise like every other toolchain, and the `PATH` puts the mise shims ahead of cargo explicitly.
- **Extension seeding.** The extensions in `PI_EXTENSIONS` (`npm:pi-requesty-provider`, `npm:pi-strata`, `npm:pi-token-speed`) are pre-seeded into `/opt/pi-seed` during the build, one by one, with `pi install --no-approve` and `PI_CODING_AGENT_DIR` pointed at the seed directory. That avoids runtime network installs on every cold start. The seed lives outside `/home/agent/.pi` so persistent volume mounts do not mask it. The `:src` suffix in `[Extensions]` reflects source/manifest-backed loading, not a broken symlink.
- **Build log hygiene.** `NPM_CONFIG_UPDATE_NOTIFIER=false` (and `npm_config_update_notifier=false`) silences npm upgrade notices during seeding. Upgrading global npm (11.21.3 to 12.2.3 for instance) is optional, do it only when a concrete resolver, npx, or security issue demands it.

The full `Containerfile` lives in the companion repository: [Containerfile](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45/blob/main/Containerfile).

## The launcher: pi-box

pi-box lives at `~/.local/bin/pi-box` and starts the container. Its mechanics:

- **Image and identity.** The image defaults to `localhost/pi-sandbox:fedora` (override with `PI_SANDBOX_IMAGE`). The container runs with `--userns=keep-id`, so the in-container `agent` uid 1000 maps to your host user and mounted files stay writable.
- **Networking.** `--network=host` is on by default (`PI_HOST_NET=1`), which lets the container reach local Strata servers on the host. Set `PI_HOST_NET=0` to cut it off.
- **Mounts.** The current directory is mounted as `/workspace` (`:Z` for SELinux labels), and persistent state lives under `~/.local/share/pi-sandbox`: `pi`, `cargo`, `rustup`, and `mise` directories are bind-mounted onto the matching paths in the container, so toolchains and agent state survive restarts.
- **Secrets handling.** Credentials (`REQUESTY_API_KEY`, `STRATA_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GH_TOKEN`, `GITHUB_TOKEN`) are injected via Podman secrets named `pi_<lowercase>` when they exist, and via `-e` when the variable is set in the host shell. Tokens never land in image layers or shell history.
- **Terminal environment.** Only `TERM` (with an `xterm-256color` fallback) and `COLORTERM` when set are propagated. Nothing else is.
- **Entry point override.** The image's `ENTRYPOINT ["pi"]` is replaced with `--entrypoint bash`, and a bootstrap script is passed with `-c`. That bootstrap:
  - loads secrets from `/run/secrets/pi_*` into the environment when the variables are not already set;
  - bootstraps or repairs mise if the persistent volume masked the shims (copy from `/opt/mise-seed`, or reinstall and reshim);
  - normalizes `PATH` (mise shims first, then cargo) and verifies both required directories are present, failing loudly otherwise;
  - runs `gh auth setup-git` only when `GH_TOKEN` is set;
  - seeds `/opt/pi-seed/npm` into `~/.pi/npm` only if it does not exist yet, preserving local installs;
  - merges `settings.json` from the seed non-destructively with `jq`, unioning the `packages` lists instead of overwriting;
  - then either drops into an interactive shell (`pi-box --shell`) or resolves `pi` through a fallback chain (`command -v pi`, then the mise shim, then `mise exec -- pi`) and execs it with your arguments.

The full `pi-box` script lives in the companion repository: [pi-box](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45/blob/main/pi-box).

## Clean-slate reset

When the sandbox needs to go back to pristine: wipe `~/.local/share/pi-sandbox` and rebuild with `podman build --no-cache`. That resets extensions, caches, and shims, while podman secret entries and the `/workspace` repository are preserved.

```bash
rm -rf ~/.local/share/pi-sandbox
podman build --no-cache -t pi-sandbox:fedora ~/containers/pi-sandbox/Containerfile
```

## Clipboard reality check: OSC 52 and VTE 8403

The sandbox is deliberately isolation-first: no `wl-copy`, `xclip`, `xsel`, or tmux helpers are installed, and Wayland/X11 sockets are not mounted. So the only clipboard channel left is OSC 52 escape sequences, and I tested them empirically.

Findings:

- Host `wl-copy` / `wl-paste` worked cleanly.
- Both container and host OSC 52 probes (BEL and ST terminators, clipboard `c` and primary `p` targets) left the clipboard unchanged under VTE 8403 with `TERM=xterm-256color`.
- A "Copied" toast from pi does not confirm a host clipboard write.

Workflows that hold up:

- Use native terminal selection and copy shortcuts (Shift + drag, or Ctrl+Shift+C).
- Or export snippets to `/workspace` and copy them from a host tab.

## Terminal environment variables

Two rules of thumb for what pi-box should pass through:

**Propagate:** `TERM` (with a safe `xterm-256color` fallback) and `COLORTERM` when set, so TUI colors and escape sequences stay aligned with the host instead of falling back to plain `xterm`.

**Do not propagate:** `VTE_VERSION` (read-only diagnostic metadata with no effect on OSC 52 or sandbox behavior), and `WAYLAND_DISPLAY`, `DISPLAY`, or `XDG_RUNTIME_DIR` unless you are intentionally trading away sandbox isolation. pi-box passes neither of them, which is deliberate.

## In action

Inside the sandbox, pointing pi at the local Strata server is the same as on the host: set the Strata URL, pick the model, and run. Host networking is what makes the local server reachable from the container.

![Setting the Strata URL inside the sandbox](sandbox-set-strata-url.png)

![Selecting a Strata model inside the sandbox](sandbox-select-strata-model.png)

![pi working inside the sandbox against a local Strata model](sandbox-strata-pi-working.png)

## Sources

The complete sources live in a companion repository: [running-pi-inside-a-rootless-podman-sandbox-on-fedora-45](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45). It holds the [Containerfile](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45/blob/main/Containerfile) for the pi-sandbox image, the [pi-box](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45/blob/main/pi-box) launcher script, and a README with the setup steps.