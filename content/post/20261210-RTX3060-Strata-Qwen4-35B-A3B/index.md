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

With an RTX 3060 (12 GB), there were two options.

* The "Compact" model was quite fast-around 50 tokens/s and fit within the VRAM, but it would start to lose coherence during a session, long before reaching 60% of its 128k context window.

* The "Balanced" mode offered better stability, even over long sessions, but at a speed of 25–35 tokens/s, a bit slow for standard, day-to-day use.

## GSQ-RCO-IQ3_XXS: the quantification that changes everything

The "GSQ-RCO-IQ3_XXS" version, introduced with Strata 0.2.29, addresses these issues, offering a better balance of stability, accuracy, and speed, 120 token/s average with peak up to 160 token/s.

### Why using GSQ-RCO-IQ3_XXS?

When it comes to coding and reasoning, the performance gap is minimal. 

The GSQ-RCO method, developed by ISTA-DASLab, preserves critical layers (such as attention mechanisms, MoE routers, and the output head) in high precision (4 to 8 bits), while applying heavy compression only to the least sensitive "expert" components. In coding benchmarks (like LiveCodeBench), the IQ3_XXS variant achieves 99.6% of the original model's score.

In short: for an RTX 3060 (12 GB), the GSQ-RCO IQ3_XXS, especially when combined with the fixes in version 0.2.29 and DFlash2, is clearly the best choice. You retain ~99% of the "intelligence" found in the Balanced mode, while running 3 to 4 times faster.

## Installation

On Linux Fedora, I just grabbed the AppImage from the releases page, which also gave me the graphical UI on top of the engine, no install script needed.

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

![Wall power measured with a Zigbee smart plug: bursts around 150 W extras during generation, idle in between](strata-qwen-power.png)

The request log tells the same story: sustained 108–153 tok/s across prompts of 1.5k to 12k tokens, with a ~95% VRAM hit rate.

![Strata recent requests: sustained 108-153 tok/s with ~95% VRAM hit rate](strata-chat.png)

A quick look at btop to check CPU and GPU activity, and GPU power draw, right in the middle of a generation run:

![btop on the test bench during generation: CPU busy, GPU near 100%, 23.9 GiB RAM in use](qwen-btop.jpg)

Nothing about this machine is exotic, it is an everyday desktop, not a workstation.

## Strata for your coding tools

Strata exposes OpenAI- and Anthropic-compatible APIs, so you can plug it into Claude Code, Codex CLI, OpenCode, or any other tool.

On my side, I drive Strata from [pi](https://pi.dev), my coding agent, with the [pi-strata plugin](https://pi.dev/packages/pi-strata?name=strata) installed. It wires pi straight to the local engine, no configuration needed. I mostly run Qwen4 in **High** reasoning mode, and it holds up well on coding tasks.

## Verdict

**Local LLM is real.** A 35B MoE model generating 120+ tokens per second on a GPU that cost a few hundred euros, fully offline, with no account and no per-token billing, this is exactly where local AI should be. The RTX 3060 is not the bottleneck you think it is.

---

*Note: this article was drafted with the help of a local LLM, Qwen4-35B-A3B running through Strata Engine on the exact configuration described above (Fedora 45, Intel i5 12th gen, 32 GB DDR4, RTX 3060).*
