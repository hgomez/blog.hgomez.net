+++
title = 'Stata 0.2.36 and Mistral5-Nano-NemoChonk-Nano-95B-A7B'
aliases = [ "/post/20261221-stata-0-2-36-and-mistral5-nano-nemochonk-nano-95b-a7b/" ]
date = 2026-12-21T08:36:49+01:00
draft = false
tags = [ 'AI', 'LLM', 'Homelab' ]
categories = [ 'Tech' ]
image = 'stata-nemochonk.png'
+++

Strata [0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) came out on December 20, and the whole release is built around one new model: [NemoChonk-Nano-95B-A7B](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), Mistral's new "Mistral 5 Nano". After [my last post](/p/strata-0.2.32-verifying-the-announced-performance-on-an-rtx-3060/), where I checked Strata's announced numbers on an RTX 3060, I wanted to see what this model means on a 12 GB card.

## Mistral 5 Nano: a frontier MoE in a small package

NemoChonk-Nano is a Mixture-of-Experts model with 95.2B total parameters and only 6.7B active for each token. It is the first model Mistral jointly pretrained with NVIDIA through the Nemotron Coalition, and it ships under the Mistral 5 Ecosystem Open-Weight License.

| Specification | Value |
| --- | --- |
| Total parameters | 95.2B |
| Active parameters | 6.7B |
| Context window | 1M tokens |
| Native precision | MXFP4 |
| Input | text and images |
| Reasoning effort | low / high / max |
| Languages | about 50 |

On the Artificial Analysis Intelligence Index v5.0.2, NemoChonk Nano scores 35.7 at max reasoning effort, against 24.7 for Qwen4-35B-A3B, the pack I ran in [my first post](/p/rtx-3060-strata-qwen4-35b-a3b-local-llm-is-real/), and 30.7 for Inkling 2 Small, a 594B model. A model with roughly twice the active parameters of Qwen4 lands well above it.

## What is new in Strata 0.2.36

The release adds a dedicated engine, `strata-nemochonk` (version 0.1.87, bumped to 0.1.88 in the 0.2.36.1 hotfix). All other engines (Qwen4, Flash-Next, Qwen3.6, Hy4-Flash, Inkling-2-Mini, Ling-3.2-Air) are untouched.

Strata ships the model in two packs on [Hugging Face](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata), plus two optional companions:

| File | Size | What it adds |
| --- | --- | --- |
| **Compact** | 35.53 GiB | the model, routed experts at 2.92 bits per weight |
| **Ultra** | 47.22 GiB | the model, routed experts at 4.02 bits per weight |
| **DMTP5 drafter** (optional) | 1.00 GiB | draft tokens for 5-step speculative decoding |
| **Vision** (optional) | 1.62 GiB | image input |

The main new pieces:

* **4-tier dynamic expert engine.** The hottest experts stay in VRAM, misses are computed on the CPU while hot experts are promoted from RAM, and a pageable RAM overflow tier absorbs what pinned RAM cannot hold. No SSD thrashing cliffs.
* **DMTP-5 speculative drafting.** The 3-token MTP head is extended to 5 steps, and greedy output stays bit-exact with drafting on or off.
* **Long context.** 1M tokens verified on 30 GB+ cards, 512K on 12–24 GB cards. On 12–16 GB cards, Strata picks a smaller default context (32K to 65K) automatically.
* **Vision auto-routing.** Below 22 GB of VRAM, the vision encoder runs on the CPU and uses 0 GB of VRAM, which protects the expert pool on tight cards.
* **The 0.2.36.1 hotfix** repairs `[pp-pool]` expert slot restoration after cancelled or reset requests (#10519), guards non-finite logits during sampling, and ships the full 10-architecture Windows AMD HIP bundle.

## Will it fit on an RTX 3060?

My machine is the one from the earlier posts: Fedora 45, Intel i5 12th gen, 32 GB DDR4, RTX 3060 12 GB. Compact asks for 10 GB of VRAM and 32 GB of system RAM as a minimum, with 12 GB VRAM and 32 GB RAM recommended. That is exactly my machine, so Compact is the pack for me. Ultra would need 48 GB of system RAM, which I do not have.

The 35.53 GiB pack cannot live in VRAM. Strata keeps the experts in use on the graphics card and the rest in system RAM or on the drive, and the long-context runs on 12–24 GB cards were verified with zero OOMs and zero SSD reads during generation.

The official figures for the RTX 3060 12 GB (Linux, CUDA 12.8, 128K context, greedy decoding):

| Pack | Reading 4K / 32K (tok/s) | Plain writing (tok/s) | DMTP-5 writing (tok/s) |
| --- | --: | --: | --: |
| Compact | 1,380.5 / 1,623.3 | 45.1 | 54.8 |
| Ultra | 1,080.3 / 1,433.9 | 31.8 | 34.4 |

For comparison, the Qwen4-35B-A3B GSQ-RCO-IQ3_XXS pack from my first post averaged around 120 tok/s, with peaks near 160. NemoChonk Compact is therefore roughly 2.5 times slower in generation on the same card, in exchange for a much stronger model and image input.

## My run on the RTX 3060

The test was simple: ask NemoChonk-Nano to analyze the [BuzzTUI](https://github.com/hgomez/BuzzTUI) project and write the result to [analysis/Mistral5-Nano-NemoChonk-Nano-95B-A7B-Compact.md](https://github.com/hgomez/BuzzTUI/blob/main/analysis/Mistral5-Nano-NemoChonk-Nano-95B-A7B-Compact.md).

![Strata serving the NemoChonk-Nano Compact pack during the BuzzTUI analysis on the RTX 3060](stata-nemochonk-run.png)

The analysis came out clear and relevant: it covers the architecture, the checks performed, and the project state accurately. On my side, however, the run was tight on both fronts. Generation stayed under 30 tokens per second with the Compact pack, well below the 45 tok/s the release notes advertise for this card, and the CPU-side memory consumption was extremely high: only 3.5 GB remained out of the 32 GB of system RAM. That speed and that footprint are a brake on immediate use. I hope other quantizations will give the model back its speed on the RTX 3060.

## Follow-up: pairing a fast model with a deep one

The story did not stop at the analysis. I then asked GLM 5.3 Flash to analyze the BuzzTUI project itself and fix the weak points it found, which produced [PR #9](https://github.com/hgomez/BuzzTUI/pull/9). Next, I asked it to study the NemoChonk analysis written above: it surfaced things its own review had missed, and then addressed them in [PR #10](https://github.com/hgomez/BuzzTUI/pull/10).

This suggests an interesting usage pattern: let a fast local model like Qwen4 handle the quick work, and use NemoChonk for the slower but deeper analysis passes, then cross-check one against the other. The combination caught issues that either model alone would have left on the table.