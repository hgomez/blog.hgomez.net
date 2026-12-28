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

- **Toolchain pinning.** Python 3 stays available for agent operations, alongside a C/C++ toolchain for building native deps. Node (26.15.1), pi (1.12.0), gh (2.108.0), Go (1.27.5), and Plumber (0.7.40) are pinned through `ARG` values and installed via mise, so every rebuild is reproducible. Rust comes from the official rustup script, and the `PATH` puts cargo ahead of the mise shims explicitly.
- **Extension seeding.** The extensions in `PI_EXTENSIONS` (`npm:pi-requesty-provider`, `npm:pi-strata`, `npm:pi-token-speed`) are pre-seeded into `/opt/pi-seed` during the build, one by one, with `pi install --no-approve` and `PI_CODING_AGENT_DIR` pointed at the seed directory. That avoids runtime network installs on every cold start. The seed lives outside `/home/agent/.pi` so persistent volume mounts do not mask it. The `:src` suffix in `[Extensions]` reflects source/manifest-backed loading, not a broken symlink.
- **Build log hygiene.** `NPM_CONFIG_UPDATE_NOTIFIER=false` (and `npm_config_update_notifier=false`) silences npm upgrade notices during seeding. Upgrading global npm (11.21.3 to 12.2.3 for instance) is optional, do it only when a concrete resolver, npx, or security issue demands it.

```dockerfile
FROM registry.fedoraproject.org/fedora:45

ARG NODE_VERSION=26.15.1
ARG PI_VERSION=1.12.0
ARG GH_VERSION=2.108.0
ARG GO_VERSION=1.27.5
ARG PLUMBER_VERSION=0.7.40
ARG PI_EXTENSIONS="npm:pi-requesty-provider npm:pi-strata npm:pi-token-speed"

ENV HOME=/home/agent \
    CARGO_HOME=/home/agent/.cargo \
    RUSTUP_HOME=/home/agent/.rustup \
    MISE_DATA_DIR=/home/agent/.local/share/mise \
    MISE_CONFIG_DIR=/home/agent/.config/mise \
    MISE_CACHE_DIR=/home/agent/.cache/mise \
    PI_CODING_AGENT_DIR=/home/agent/.pi \
    PI_EXT_SEED_DIR=/opt/pi-seed

# System packages: core tools, Git/GH, jq, CA certs, and Python 3 for pi / qwen4
RUN dnf install -y --setopt=install_weak_deps=False \
    git \
    ripgrep \
    fd-find \
    jq \
    curl \
    ca-certificates \
    which \
    python3 \
    python3-pip \
    python3-devel \
    gcc \
    gcc-c++ \
    make \
    pkgconf-pkg-config \
    openssl-devel \
    && dnf clean all

# Seed directories outside /home/agent/.pi so persistent volume mounts do not mask them
RUN mkdir -p /opt/pi-seed /opt/pi-exts \
    && useradd -m -u 1000 -s /bin/bash agent \
    && chown -R agent:agent /opt/pi-seed /opt/pi-exts

USER agent
WORKDIR /workspace

# 1. Install mise (all non-Rust toolchains)
RUN curl -fsSL https://mise.run | sh

# 2. Install Rust via the official rustup-init.sh script
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --no-modify-path --default-toolchain stable

# 3. Install pinned toolchains via mise and regenerate shims
RUN /home/agent/.local/bin/mise use -g "node@${NODE_VERSION}" \
    && /home/agent/.local/bin/mise use -g "pi@${PI_VERSION}" \
    && /home/agent/.local/bin/mise use -g "gh@${GH_VERSION}" \
    && /home/agent/.local/bin/mise use -g "go@${GO_VERSION}" \
    && /home/agent/.local/bin/mise use -g "github:getplumber/plumber@${PLUMBER_VERSION}" \
    && /home/agent/.local/bin/mise reshim

# Explicit priority: rustup/cargo ahead of mise shims
ENV PATH="/home/agent/.cargo/bin:/home/agent/.local/share/mise/shims:/home/agent/.local/bin:${PATH}"

# 4. Pre-install/seed pi extensions one by one into /opt/pi-seed
RUN if [ -n "${PI_EXTENSIONS}" ]; then \
      for ext in ${PI_EXTENSIONS}; do \
        echo "Seeding ${ext}..."; \
        PI_CODING_AGENT_DIR="${PI_EXT_SEED_DIR}" pi install --no-approve "${ext}"; \
      done; \
    fi

ENTRYPOINT ["pi"]
```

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
  - normalizes `PATH` (cargo first, then mise shims) and verifies both required directories are present, failing loudly otherwise;
  - runs `gh auth setup-git` only when `GH_TOKEN` is set;
  - seeds `/opt/pi-seed/npm` into `~/.pi/npm` only if it does not exist yet, preserving local installs;
  - merges `settings.json` from the seed non-destructively with `jq`, unioning the `packages` lists instead of overwriting;
  - then either drops into an interactive shell (`pi-box --shell`) or resolves `pi` through a fallback chain (`command -v pi`, then the mise shim, then `mise exec -- pi`) and execs it with your arguments.

```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE="${PI_SANDBOX_IMAGE:-localhost/pi-sandbox:fedora}"
DATA_DIR="${PI_SANDBOX_DATA_DIR:-${HOME}/.local/share/pi-sandbox}"
PI_DIR="${DATA_DIR}/pi"
CARGO_DIR="${DATA_DIR}/cargo"
RUSTUP_DIR="${DATA_DIR}/rustup"
MISE_DIR="${DATA_DIR}/mise"
WORKSPACE_DIR="${PWD}"
HOST_NET="${PI_HOST_NET:-1}"

SHELL_MODE=0
if [ "${1:-}" = "--shell" ]; then
  SHELL_MODE=1
  shift
fi

mkdir -p "${PI_DIR}" "${CARGO_DIR}" "${RUSTUP_DIR}" "${MISE_DIR}"

PODMAN_ARGS=(
  run --rm -it
  --userns=keep-id
  --entrypoint bash
  -e "PI_SHELL=${SHELL_MODE}"
  -v "${WORKSPACE_DIR}:/workspace:Z"
  -v "${PI_DIR}:/home/agent/.pi:Z"
  -v "${CARGO_DIR}:/home/agent/.cargo:Z"
  -v "${RUSTUP_DIR}:/home/agent/.rustup:Z"
  -v "${MISE_DIR}:/home/agent/.local/share/mise:Z"
)

if [ "${HOST_NET}" = "1" ]; then
  PODMAN_ARGS+=(--network=host)
fi

PODMAN_ARGS+=(-e "TERM=${TERM:-xterm-256color}")
[ -n "${COLORTERM:-}" ] && PODMAN_ARGS+=(-e "COLORTERM=${COLORTERM}")

SECRET_VARS=(
  REQUESTY_API_KEY
  STRATA_API_KEY
  ANTHROPIC_API_KEY
  OPENAI_API_KEY
  GEMINI_API_KEY
  GH_TOKEN
  GITHUB_TOKEN
)

for var in "${SECRET_VARS[@]}"; do
  var_lower="$(printf '%s' "${var}" | tr '[:upper:]' '[:lower:]')"
  secret_name="pi_${var_lower}"
  if podman secret exists "${secret_name}" 2>/dev/null; then
    PODMAN_ARGS+=(--secret "${secret_name}")
  fi
  if [ -n "${!var:-}" ]; then
    PODMAN_ARGS+=(-e "${var}")
  fi
done

PI_ARGS_QUOTED="$(printf '%q ' "$@")"

BOOTSTRAP_CMD='
set -euo pipefail

seed_dir="/opt/pi-seed"
agent_dir="/home/agent/.pi"

mise_bin="/home/agent/.local/bin/mise"
mise_data="/home/agent/.local/share/mise"
mise_shims="${mise_data}/shims"
mise_seed="/opt/mise-seed"

mkdir -p "${agent_dir}" "${mise_data}"

load_secret_env() {
  local var_name="$1"
  local secret_path="/run/secrets/pi_$(printf '\''%s'\'' "${var_name}" | tr '\''[:upper:]'\'' '\''[:lower:]'\')"
  if [ -z "${!var_name:-}" ] && [ -r "${secret_path}" ]; then
    export "${var_name}=$(cat "${secret_path}")"
  fi
}

for var in REQUESTY_API_KEY STRATA_API_KEY ANTHROPIC_API_KEY OPENAI_API_KEY GEMINI_API_KEY GH_TOKEN GITHUB_TOKEN; do
  load_secret_env "${var}"
done

# 0. Bootstrap/verify mise if the persistent volume masks shims
if [ ! -d "${mise_shims}" ] || [ -z "$(ls -A "${mise_shims}" 2>/dev/null || true)" ]; then
  if [ -d "${mise_seed}" ] && [ -n "$(ls -A "${mise_seed}" 2>/dev/null || true)" ]; then
    cp -a "${mise_seed}/." "${mise_data}/"
  elif [ -x "${mise_bin}" ]; then
    echo "Bootstrapping mise in persistent volume..." >&2
    "${mise_bin}" install --yes
    "${mise_bin}" reshim
  fi
fi

# Normalize and explicitly verify PATH
export PATH="/home/agent/.cargo/bin:${mise_shims}:/home/agent/.local/bin:${PATH}"

for required_dir in "/home/agent/.local/bin" "${mise_shims}"; do
  case ":${PATH}:" in
    *":${required_dir}:"*) ;;
    *)
      echo "Error: ${required_dir} missing from PATH=${PATH}" >&2
      exit 1
      ;;
  esac
done

# Configure Git HTTPS via gh only when GH_TOKEN is set
if [ -n "${GH_TOKEN:-}" ] && command -v gh >/dev/null 2>&1; then
  gh auth setup-git >/dev/null 2>&1 || true
fi

# 1. Seed npm/ only if it does not exist yet (preserves local installs)
if [ -d "${seed_dir}/npm" ] && [ ! -e "${agent_dir}/npm" ] && [ ! -L "${agent_dir}/npm" ]; then
  cp -a "${seed_dir}/npm" "${agent_dir}/npm"
fi

# 2. settings.json: copy if absent; otherwise non-destructively merge packages
if [ -f "${seed_dir}/settings.json" ]; then
  if [ ! -f "${agent_dir}/settings.json" ]; then
    cp -a "${seed_dir}/settings.json" "${agent_dir}/settings.json"
  elif command -v jq >/dev/null 2>&1; then
    tmp_settings="$(mktemp)"
    if jq -e . "${agent_dir}/settings.json" >/dev/null 2>&1; then
      jq -s '\''
        (.[0] // {}) as $dst |
        (.[1] // {}) as $src |
        $dst * {
          packages: (($dst.packages // []) + ($src.packages // []) | unique)
        }
      '\'' "${agent_dir}/settings.json" "${seed_dir}/settings.json" > "${tmp_settings}" \
        && mv "${tmp_settings}" "${agent_dir}/settings.json"
    else
      rm -f "${tmp_settings}"
      cp -a "${seed_dir}/settings.json" "${agent_dir}/settings.json"
    fi
  fi
fi

# 3. Interactive shell mode or explicit pi resolution before exec
if [ "${PI_SHELL:-0}" = "1" ]; then
  exec bash -i
fi

if command -v pi >/dev/null 2>&1; then
  pi_exec="$(command -v pi)"
  exec "${pi_exec}" '"${PI_ARGS_QUOTED}"'
elif [ -x "${mise_shims}/pi" ]; then
  exec "${mise_shims}/pi" '"${PI_ARGS_QUOTED}"'
elif [ -x "${mise_bin}" ]; then
  exec "${mise_bin}" exec -- pi '"${PI_ARGS_QUOTED}"'
else
  echo "Error: pi not found (PATH=${PATH})" >&2
  ls -la /home/agent/.local/bin "${mise_data}" "${mise_shims}" >&2 || true
  exit 127
fi
'

exec podman "${PODMAN_ARGS[@]}" "${IMAGE}" -c "${BOOTSTRAP_CMD}"
```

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

The complete sources live in a companion repository: [running-pi-inside-a-rootless-podman-sandbox-on-fedora-45](https://github.com/hgomez/running-pi-inside-a-rootless-podman-sandbox-on-fedora-45). It holds the `Containerfile` for the pi-sandbox image and the `pi-box` launcher script, both reproduced above.