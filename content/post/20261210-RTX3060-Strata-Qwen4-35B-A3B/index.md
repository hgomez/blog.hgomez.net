+++
title = 'RTX 3060, Strata, Qwen4-35B-A3B: Local LLM Is Real'
aliases = [ "/post/20261210-RTX3060-Strata-Qwen4-35B-A3B/" ]
date = 2026-12-10T10:00:00+01:00
draft = false
tags = [ 'AI', 'LLM', 'Homelab' ]
categories = [ 'Tech' ]
image = 'strata-qwen.png'
+++

Running a 35B-parameter MoE model on a 12 GB graphics card sounded impossible a couple of years ago. It is not, thanks to [Strata Engine](https://github.com/Niko1221/Strata) and its quantized pack of [Qwen4-35B-A3B](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata).

## What is Strata?

Strata is a free, open source inference engine that runs big AI models on consumer hardware, one-click install for Windows, Linux and Mac, supporting Intel, AMD, Nvidia and Apple hardware. No account needed, and everything stays on your machine.

The model I tested is Qwen4-35B-A3B, a Mixture-of-Experts model where only ~3B parameters are active per token. That makes it a great fit for modest GPUs: you get the quality of a 35B model at roughly the speed of a 3B one. More precisely, I ran the **GSQ-RCO-IQ3_XXS** quantization.

## Picking the right pack

Strata ships the model in three packs depending on your GPU:

| Pack | Size | Made for |
| --- | --- | --- |
| **Strata Compact** | 11.49 GB | 12 GiB graphics card |
| **Strata Balanced** | 22.64 GB | 24 GiB graphics card |
| **Strata Ultra** | 28.08 GB | 32 GiB graphics card |

With an RTX 3060 (12 GB), **Compact** is the one to use. I went with the GSQ-RCO-IQ3_XXS quantization of Qwen4-35B-A3B, which fits comfortably in that budget.

## Installation

On Linux, a single command does everything:

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Then:

```sh
strata launch
```

Follow the prompts to download the engine for your GPU and the model, and you are chatting locally.

In my case it was even simpler: I just grabbed the AppImage from the releases page, which also gave me the graphical UI on top of the engine, no install script needed.

## My experience on the RTX 3060

My test bench is modest by design:

- **OS:** Fedora 45
- **CPU:** Intel Core i5 (12th gen)
- **RAM:** 32 GB DDR4
- **GPU:** NVIDIA GeForce RTX 3060 (12 GB)
- Strata draws **around 150 W at the wall** during generation (Strata engine plus the RTX 3060 together), GPU at 46 °C.

On this bench, generation runs at **around 120 tokens/s, with peaks at 160 tokens/s**, far beyond the point where reading is the bottleneck. Prefill is measured at **~1,378 tokens/s**, so even a 10k-token prompt is digested in a few seconds. VRAM usage stays **between 9 and 10 GB** on the 12 GB card (Strata caches 4,544 experts and streams the rest over PCIe).

![Strata model state dashboard on the RTX 3060: 114.6 tok/s decode, 1,378 tok/s prefill, 10.0 GB VRAM used](strata-qwen.png)

The power draw tells the same story: measured at the wall with a Zigbee smart plug, the whole setup (Strata engine plus RTX 3060) consumes an extra 150 W during generation bursts, and drops back to idle in between.

![Wall power measured with a Zigbee smart plug: bursts around 150 W during generation, idle in between](strata-qwen-power.png)

The request log tells the same story: sustained 108–153 tok/s across prompts of 1.5k to 12k tokens, with a ~95% VRAM hit rate.

![Strata recent requests: sustained 108-153 tok/s with ~95% VRAM hit rate](strata-chat.png)

Nothing about this machine is exotic, it is an everyday desktop, not a workstation.

## Strata for your coding tools

Strata exposes OpenAI- and Anthropic-compatible APIs, so you can plug it into Claude Code, Codex CLI, OpenCode, or any other tool. Run:

```sh
strata connect
```

to get the setup instructions for your tool of choice.

On my side, I drive Strata from [pi](https://pi.dev), my coding agent, with the [pi-strata plugin](https://pi.dev/packages/pi-strata?name=strata) installed. It wires pi straight to the local engine, no configuration needed. I mostly run Qwen4 in **High** reasoning mode, and it holds up well on coding tasks.

## Verdict

**Local LLM is real.** A 35B MoE model generating 120+ tokens per second on a GPU that cost a few hundred euros, fully offline, with no account and no per-token billing, this is exactly where local AI should be. The RTX 3060 is not the bottleneck you think it is.

---

*Note: this article was drafted with the help of a local LLM, Qwen4-35B-A3B running through Strata Engine on the exact configuration described above (Fedora 45, Intel i5 12th gen, 32 GB DDR4, RTX 3060).*
