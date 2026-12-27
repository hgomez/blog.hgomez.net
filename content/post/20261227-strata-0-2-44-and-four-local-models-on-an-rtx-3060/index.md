+++
title = 'Strata 0.2.44 and four local models on an RTX 3060'
aliases = [ "/post/20261227-strata-0-2-44-and-four-local-models-on-an-rtx-3060/" ]
date = 2026-12-27T13:48:00+01:00
draft = false
tags = [ 'AI', 'LLM', 'Homelab' ]
categories = [ 'Tech' ]
image = 'strata-qwen4-q3-k-run.png'
+++

Strata [0.2.44](https://github.com/Niko1221/Strata/releases/tag/v0.2.44) came out on December 25, and the release is built around one model family: NemoChonk-Nano (Mistral 5 Nano) GSQ-RCO GGUFs. The headline is lossless sampled drafting (DMTP-5) on by default across NVIDIA, AMD, Intel Arc, and Apple Silicon, plus automatic drafter unlocking on 12 GB cards like the RTX 3060 and RTX 5070. All other model families, Qwen4 and Muse-Glimmer included, are untouched.

I ran 0.2.44 on my RTX 3060 12 GB and gave four local models the same job: analyze seven GitHub projects, first with a project analysis prompt, then with a security analysis prompt. The bench is in `/home/henri/Documents/analysis-benchs/20261227`, and the four runs completed with zero errors.

## The machine and the four models

Same machine as the earlier posts: Fedora 45, Intel i5 12th gen, 32 GB DDR4, RTX 3060 12 GB. All four configs run at 131K context, one parallel slot, and drafting off.

| Model | Quantization | Weights on disk | Memory plan |
| --- | --- | --- | --- |
| Qwen4-35B-A3B | GSQ-RCO Q3_K_XS | 13.97 GB trunk, plus PLE dense layer | experts cached in VRAM, int8 KV |
| Qwen4-35B-A3B | GSQ-RCO IQ3_XXS | 15.05 GB trunk | experts cached in VRAM, int8 KV |
| Muse-Glimmer-1.5-30B | GSQ-RCO IQ3_XXS | 12.63 GB | 10.04 GiB on device |
| NemoChonk-Nano-95B-A7B | GSQ-RCO IQ3_XXS | 37.0 GB | 10.68 GiB VRAM, 23.83 GiB RAM, 4.19 GiB on SSD |

The NemoChonk IQ3_XXS pack is the tight one: 30.5 GiB of experts do not fit in VRAM and in RAM together, so Strata keeps 4.19 GiB of them on the NVMe drive and streams them during prefill. The other three fit without SSD spillover.

## The bench

Seven repositories from my GitHub folder: blog.hgomez.net, BuzzTUI, pi-strata-engine, RustyTrade, RustyTrade-TUI, Teddy, and ycast-go. Each model got two prompts in sequence:

1. a project analysis of the whole folder (stack, purpose, structure, per project),
2. a security analysis of the same folder (auth, secrets, supply chain, CI/CD, network surface).

The CSV logs the wall time of each prompt, model load included.

## Results

| Model | Project analysis | Security analysis | Total |
| --- | --: | --: | --: |
| Qwen4-35B-A3B GSQ-RCO Q3_K_XS | 49.8 s | 93.8 s | **2 min 24 s** |
| Qwen4-35B-A3B GSQ-RCO IQ3_XXS | 102.1 s | 140.4 s | **4 min 02 s** |
| Muse-Glimmer-1.5-30B GSQ-RCO IQ3_XXS | 350.8 s | 486.5 s | **13 min 57 s** |
| NemoChonk-Nano-95B-A7B GSQ-RCO IQ3_XXS | 547.9 s | 1622.6 s | **36 min 11 s** |

For reference, the same two Qwen4 packs ran the same bench on December 24 under Strata 0.2.40: Q3_K_XS took 208.6 s and IQ3_XXS 220.9 s. The Qwen4 family is untouched by 0.2.44, so I read the day-to-day spread as run conditions (checkpoint reuse, SSD state) rather than a release gain. The ordering, though, is stable: Q3_K_XS is the fastest pack of the two, and the gap to Glimmer and NemoChonk is large.

Throughput in the engine logs matches the wall times. The Qwen4 Q3_K_XS run generated at 121 to 141 tok/s with a 97.4% expert cache hit rate and 98.9% to 99.4% of KV block reads served from VRAM, and prompt reuse handled most of the 25K+ token context in a few hundred milliseconds. The NemoChonk run decoded at roughly 30 to 34 tok/s, and its prefill streamed expert slabs over PCIe at about 2.3 GiB/s while borrowing hot expert slots from the cache, which is where most of its 36 minutes went.

## What each model produced

Speed and depth trade off cleanly here, and the four reports differ in exactly the way the wall times suggest.

**Qwen4 Q3_K_XS** was the fastest and the most compact: one report of about 7.5 KB and one security report of about 13 KB, covering all seven projects with per-project tables. It stayed a static review, no builds or tests, but it was accurate and it flagged the real soft spots: `goldmark.renderer.unsafe: true` on the blog, plaintext HTTP if a remote `baseUrl` is configured in pi-strata-engine, and the committed sample `stats.json` in BuzzTUI.

![Strata screen during the execution with the Qwen4-35B-A3B GSQ-RCO Q3_K_XS model](strata-qwen4-q3-k-run.png)

**Qwen4 IQ3_XXS** produced reports of the same shape, slightly larger and a bit more detailed per project, at about double the time of Q3_K_XS.

![Strata screen during the execution with the Qwen4-35B-A3B GSQ-RCO IQ3_XXS model](strata-qwen4-iq3-run.png)

**Muse-Glimmer** ran two timed passes, an inventory pass and a verification pass, and reported LOC counts, commit counts, and branch state per project. Its security report rated Teddy "Critical (by design)" and confirmed the same baseline hardening across the folder: SHA-pinned actions, least-privilege tokens, Plumber overlays.

![Strata screen during the execution with the Muse-Glimmer-1.5-30B GSQ-RCO IQ3_XXS model](strata-glimmer-run.png)

**NemoChonk** was the slowest and the deepest. It actually ran the test suites: 23 tests in pi-strata-engine, 176 in RustyTrade, 48 in RustyTrade-TUI, 13 in Teddy, and the Go packages under the race detector with golangci-lint clean. That extra work surfaced findings the static reviews missed, such as the manual `version` input interpolated into shell scripts in the RustyTrade Docker workflows and the unauthenticated upstream fetch surfaces in ycast-go. Its security report rated Teddy High and gave the folder a full priority list.

![Strata screen during the execution with the NemoChonk-Nano-95B-A7B GSQ-RCO IQ3_XXS model](strata-nemochonk-run.png)

## The finding everyone agrees on

All four models flagged the same issue, unprompted: Teddy ships default credentials (`teddy`/`rocks`) and binds to `0.0.0.0:3000` when its config file is missing, which exposes remote command execution on the network. Qwen4 called it medium-high risk, Glimmer called it critical by design, NemoChonk rated it High with a fail-closed recommendation. A local 35B MoE and a 95B MoE agreeing on the same default-credential trap is a decent signal that the finding is real, and it is the kind of thing I would want a second model to confirm before acting on it.

## Takeaway

On a 12 GB card, the Qwen4 Q3_K_XS pack does a full seven-project, two-pass review in under two and a half minutes, and the output is good enough for a first pass. Glimmer sits in the middle with a more methodical report. NemoChonk costs about fifteen times longer but verifies with real test runs and catches more, which makes it worth the wait for a deep audit, less so for a quick sweep. The 0.2.44 drafting gains are aimed at the NemoChonk family, and my configs ran with drafting off, so the numbers above are plain decoding; with the DMTP-5 drafter unlocked on this card, the slow end of this bench is the part with the most room to improve.

The full reports and timing CSVs live in my analysis-benchs folder, and the Teddy recommendations from the NemoChonk report are the ones I plan to act on next.