+++
title = "Running local LLMs on a 64GB M1 Max"
description = "Sharing my experience of what works when running local LLMs on an M1 Max with 64GB of unified memory"
date = 2026-12-12
[taxonomies]
tags = ["macos", "llm", "ollama"]
+++

I have a MacBook Pro M1 Max with 64GB of unified memory. Though it's relatively
old these days, it can still run LLMs up to ~50B parameters with decent results.
If you're on similar hardware, the model picks, speeds, and settings below
should apply to your machine too.

My interest in local LLMs goes back to 2023–2024. I tried Llama 2 7B, if I
remember correctly. It was slow, and the results were weak. The model would
always get stuck in a loop after a couple of turns. So I set the idea of using
local LLMs aside until recently.

In autumn 2026, inspired by many people online who seemed to be using
local LLMs successfully, I decided to try them myself — installing
[Ollama](https://ollama.com) and pulling a couple of models that were recent at
the time. One was MiMo-v2.6 9B and the other was Qwen 3.8 27B. MiMo
gave me hope that local inference could be relatively fast, and Qwen proved that
my old assumptions about the capabilities of local LLMs were wrong.

Shortly after, I found drawbacks with both models. MiMo sometimes got stuck in
reasoning loops, and Qwen was very slow, heavy on thinking. Along the way, I've
tried smaller quantizations of these models, plus other models such as Gemma 4
26B, Flint, and Nemotron 3.5 Lightning 30B. But eventually I stuck with Qwen 3.8
27B for my local coding tasks. The rest were simply no match for Qwen.

While I waited for Qwen 4, Inkling 2 Mini came out. The model is impressive: it
has a new looped transformers architecture, runs faster than Qwen 3.8, and is
presumably just as capable. It also has a 1M-token context window (all the previous
models I've tried have a 256K context window). I had been running Inkling almost
exclusively until Alibaba released its new Qwen 4 35B MoE model. It is my new
favorite. It runs around 40–45 tok/s; its thinking traces seem shorter than with
my old Qwen 3.8 27B setup.

Here's a speed comparison of these models on my machine (Ollama 0.40.21):

{% set speed_points = [
    { "label": "qwen3.8:27b-mxfp8", "min": 20, "max": 25, "color": "#8B94F4" },
    { "label": "inkling-2-mini:26b-a5b-nvfp4", "min": 30, "max": 35, "color": "#aaaaaa" },
    { "label": "qwen4:35b-a3b-nvfp4", "min": 40, "max": 45, "color": "#3d4ded" },
] %}
{{<charts.simple_horizontal_bar_chart points={speed_points} unit="tok/s" note="These are my own numbers, not a comprehensive benchmark. Speed may degrade with more context." />}}

> Seems like there were some optimizations in Ollama and the internal MLX
runner, because when I had been running Qwen 3.8 27B on older versions of
Ollama, the speeds were around 9–15 tok/s.

> If you're not yet familiar with model naming conventions, here is how to read
them: `qwen3.8:27b-mxfp8` — a 27B-parameter dense model, quantized to 8-bit.
`qwen4:35b-a3b-nvfp4` — a 35B-parameter model with 3B parameters active per
token (MoE), quantized to 4-bit.

Two things worth mentioning at the end: coding harnesses need longer timeouts,
otherwise they will fail on long API calls to Ollama (for example during
compaction). Ollama itself needs tweaking of `OLLAMA_KEEP_ALIVE`. By default, it
unloads a model and its KV cache after 5 minutes of inactivity, so every pause
in a long session costs a full reload. Here's how I run it now.

```bash
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_KEEP_ALIVE=3h0s         # keep the model loaded for 3h
export OLLAMA_MAX_LOADED_MODELS=1     # one model at a time
export OLLAMA_NUM_PARALLEL=2          # max 2 requests in parallel
export OLLAMA_DEBUG=1
ollama serve
```

> Life hack: I run `ollama serve` via the built-in `caffeinate(8)`, which
prevents the Mac from sleeping when idle — `caffeinate -i ollama serve` (the Mac
still sleeps when the lid closes).

I'm glad I bought a MacBook with a top-tier configuration back in 2021, and it's
still relevant today. The fact that many companies release such capable models
in open source for free also makes me very happy, big respect for them.
