+++
title = 'Strata 0.2.32: verifying the announced performance on an RTX 3060'
aliases = [ "/post/20261216-Strata-0-2-32-Performance-Check/" ]
date = 2026-12-16T09:51:00+01:00
draft = false
tags = [ 'AI', 'LLM', 'Homelab' ]
categories = [ 'Tech' ]
image = 'strata-logs-20261216.png'
+++

Strata [0.2.32](https://github.com/Niko1221/Strata/releases/tag/v0.2.32) was released a few hours ago, and I wanted to verify the performance figures that were announced. This follows [my last post](/p/RTX3060-Strata-Qwen4-35B-A3B/), where I measured around 120 tokens per second on an RTX 3060 with the GSQ-RCO-IQ3_XXS quantization.

I did not observe the advertised gains; suspecting an issue with MTP, I used Gemini to verify whether MTP was indeed enabled, and then to confirm whether the performance improvements were real.

## Verifying MTP (Multi-Token Prediction) in Strata

When running MoE models like Qwen4-35B-A3B (GSQ-RCO-IQ3_XXS) with Strata (v0.2.32+), checking the UI or static config JSON isn't always enough, especially when `qwen4_mtp_mode` is set to `auto`, where the engine dynamically decides whether to load the MTP sidecar based on available VRAM.

Here is the reliable way to confirm that MTP is active and actually accelerating inference:

### 1. Inspect the engine startup logs

Look at the engine log file (typically under `~/.local/share/strata/install/*.log`) rather than cached UI state files:

* **CLI flags:** verify that the active `strata --serve` process was launched with `--mtp <path-to-mtp-sidecar>` (e.g. `mtp-rt-blk40`) alongside `--spec 3` and `--spec-min-p 0.5`, rather than falling back to lookup drafting (`--spec 2`).
* **VRAM allocation:** confirm that the draft weights actually loaded into GPU memory:

```
strata mtp: draft layer loaded (native Q4_K/Q4_K), 542 MiB of VRAM (experts 432, dense 61)
```

* **Expert cache budget:** check how much VRAM remains for the resident MoE expert cache after reserving space for the draft layer and draft head (+178 MiB for the draft head).

### 2. Check runtime acceptance rates and telemetry

Having the draft layer in VRAM doesn't guarantee high acceptance. After running a generation, inspect the `strata serve` log lines to verify speculative decoding efficiency:

* **Draft acceptance ratio:** look for `drafts accepted X of Y` (and suffix drafts if n-gram/suffix drafting is also contributing).
* **Effective throughput:** compare the resulting tok/s against non-MTP runs. On a 12 GB card, an active MTP pipeline with a healthy acceptance rate pushes generation well beyond the ~35–45 tok/s baseline.

## Real-world benchmark breakdown: RTX 3060 12 GB

Running Qwen4-35B-A3B (GSQ-RCO-IQ3_XXS) on Strata engine 0.1.79 (CUDA 13) with a 12 GB RTX 3060, 16k resident KV cells (int8), and 4,519 resident MoE expert slots (4.98 GiB VRAM) yields the following telemetry around 26k–27k context tokens:

| Request (context size) | Generated tokens | Drafts accepted / proposed | MTP acceptance rate | Effective throughput |
| --- | --- | --- | --- | --- |
| 1 (26,300 tokens) | 145 | 91 of 96 | 94.8% | 134.4 tok/s |
| 2 (26,514 tokens) | 249 | 143 of 191 | 74.9% | 118.6 tok/s |
| 3 (26,780 tokens) | 253 | 148 of 181 | 81.8% | 123.7 tok/s |
| 4 (27,154 tokens) | 470 | 245 of 340 | 72.1% | 113.1 tok/s |

### Key takeaways from the logs

* **High MTP efficiency (72%–95% acceptance):** with `--spec 3 --spec-min-p 0.5`, roughly 3 out of 4 speculative draft tokens (and up to 94.8% on structured outputs) are accepted, sustaining 113–134 tok/s even past 27,000 tokens of context. Suffix drafting also kicks in opportunistically (1 of 1 drafts accepted).
* **Smart expert caching (93.9% to 96.7% VRAM hit rate):** even though fewer than half of the 10,240 total experts fit into the RTX 3060's 12 GB VRAM (4,519 slots), the frequency-ranked `expert-profile-40x256.bin` ensures that up to 96.7% of routed expert lookups hit resident VRAM, leaving only 2.0%–4.4% to be streamed over PCIe from host RAM.
* **Near-zero KV streaming overhead (99.65%–99.70% VRAM hits):** keeping 16,384 KV cells resident in VRAM handles over 99.6% of block reads on-device at ~27k context, pulling only ~1.1–1.4 GiB from pinned system RAM per turn.
* **Instant prompt reuse:** checkpoint pooling (1 checkpoint ready from the pool, 0 fresh) reuses over 99% of the ~27k prompt tokens in ~150–300 ms.

## Optional system-level tuning notes

* **HugePages (`vm.nr_hugepages`):** if the engine logs `MAP_HUGETLB unavailable` for the ~11 GiB host expert arena, pre-allocating static 2 MiB HugePages (`vm.nr_hugepages=5800` via sysctl) avoids page-table translation overhead when streaming the remaining 2%–4% non-resident experts over PCIe.
* **VRAM reserve (`--vram-reserve-mib`):** lowering the default 2048 MiB reserve to 1024 MiB on a dedicated GPU frees ~1 GiB of VRAM, allowing Strata to cache roughly 900 additional MoE experts on-device.

## Gemini confirmed my intuitions

Gemini has confirmed that I am not reaching the figures announced in the release notes.

At 113 to 134.4 tok/s, you are below the 166 tok/s figure mentioned on the v0.2.32 release page.

That gap comes down to test conditions and hardware constraints rather than a broken setup:

* Long context (~26k to 27k tokens): Your throughput trends down slightly as context and KV streaming grow (134.4 tok/s at 26,300 tokens down to 113.1 tok/s at 27,154 tokens). A peak figure like 166 tok/s typically reflects a short context window with minimal KV cache overhead and a highly predictable sequence.

* RTX 3060 (12 GB) memory and bandwidth budget: With 16,384 resident KV cells (int8), vision enabled, and 4,519 out of 10,240 experts cached in VRAM, 2.0% to 4.4% of expert lookups still stream over PCIe, alongside ~1.1 to 1.4 GiB of KV blocks read from system RAM. Sustaining 113–134 tok/s past 26k context on a 35B MoE model on a 12 GB consumer card is already strong.

* Varying MTP acceptance rates: Your first request hits 94.8% MTP acceptance (134.4 tok/s), while the later ones sit between 72.1% and 81.8% (113.1 to 123.7 tok/s). Reaching maximum speed requires high acceptance across the whole generation on a short prompt.


## To conclude

Trust does not preclude verification; one should not hesitate to use frontier models to check one’s local configuration and explore avenues for optimization.

It is quite amusing to note that cloud-based LLMs are still very eager to offer advice on solutions that could, in the long run, replace them.

## Quick Glossary

* MTP (Multi-Token Prediction): A speculative decoding method where a small draft layer (mtp-rt-blk40) predicts up to 3 upcoming tokens at once (--spec 3), allowing the main model to verify them in a single pass.

* Drafts Accepted (91 of 96): How many predicted candidate tokens the main model kept out of the total proposed by the drafter. Higher acceptance directly increases tok/s.

* Suffix Drafts: A lightweight fallback mechanism that predicts tokens by matching repeated sequences from the recent prompt text rather than using neural weights.

* Quantization (IQ3_XXS, Q4_K, int8): Low-bit weight and cache compression formats that shrink memory footprint and bandwidth usage so a 35B model and its KV cache fit on a 12 GB GPU.

* Expert Cache Hit Rate: In a Mixture-of-Experts (MoE) model, the percentage of activated expert lookups already stored in fast GPU VRAM rather than streamed over PCIe from system RAM.

* KV Streaming: Keeping a hot window of Key-Value attention cells (16384) in VRAM while reading overflow blocks from host RAM as context grows past 26k tokens.

* Checkpoint Pool: Saved prompt states that let Strata reuse previously processed context tokens (reused) in milliseconds instead of recomputing them on each turn.


