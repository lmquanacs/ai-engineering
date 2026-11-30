# Inference, cost & serving

_Last updated: 2026-12-01_

> What models cost, how to pay less, and how to serve open models yourself. Prices are list prices in USD per 1M tokens unless stated, and they change often, so check the provider's page before you budget.

## ⚡ Price changes coming up

| Date | Change | Source |
|---|---|---|
| **2026-12-01** (today) | **Gemini 4 Carbon and Gemini 4 Argon double** (introductory pricing ends): $2/$10 → **$4/$20** (cached $0.10 → $0.20; Batch/Flex $1/$5 → $2/$10). Vertex pricing, re-read 2026-12-01, still shows $2/$10 "through November 30, 2026"; at run time it was still 11-30 in US time and OpenRouter still listed $2/$10, so check your first December invoice line | [Google pricing](https://aistudio.google.com/docs/pricing) · [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| **2027-01-01** | **Gemini 3.8, 3.7 and 3.6 Flash double**: $0.75/$3.75 → **$1.50/$7.50** (Gemini 3.8 Flash; Vertex lists introductory pricing for all three "through December 31, 2026"); context-cache storage $0.50 → $1.00 per MTok-hour | [Google pricing](https://aistudio.google.com/docs/pricing) · [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| **2027-01-11** | OpenAI ends fast/priority `service_tier` for **GPT-5.2, GPT-5.4, GPT-5.4 mini** with EU data residency (Standard only) | [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) |
| **2027-01-12** | **Gemini 4 Hydrogen and Neon** start charging for cache writes: $1.875 (Hydrogen) and $3.75 (Neon) per 1M tokens (global, Vertex) | [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| **2027-03-01** | **GPT-6.2 Astra / Sol Ultrafast** goes from 3× to **6× Standard** (Standard rates unchanged) | [OpenAI pricing](https://developers.openai.com/api/docs/pricing) |

## 💲 Price snapshot (list, standard tier, as of 2026-11-15; main rows re-checked 2026-11-30; Gemini 4 Carbon/Argon updated 2026-12-01)

| Model | Input | Cached input | Output | Discounts |
|---|---|---|---|---|
| Claude Fable 5.2 | $8 | $0.20 | $40 | Batch −50% |
| Claude Opus 5.5 | $4 | $0.20 | $20 | Batch −50% |
| Claude Sonnet 5.5 | $2 | $0.10 | $10 | Batch −50% |
| Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | Batch −50%; >100K-token prompts cost more |
| GPT-6.2 Astra | $8 | $0.40 | $40 | Background 2h −30% / 8h −40% (beta); Ultrafast option costs 3× |
| GPT-6 Astra | $10 | $1.00 | $50 | Lower tier at 50% |
| GPT-6.2 Sol | $2 | $0.10 | $10 | Background 2h −30% / 8h −40% (beta); Ultrafast option costs 3× |
| GPT-6.1 Sol | $2 | $0.10 | $10 | Lower tier at 50% |
| GPT-6 Luna | $0.10 | $0.01 | $0.50 | — |
| Gemini 4 Carbon | $4 | $0.20 | $20 | Batch/Flex −50% · from 2026-12-01 (was $2/$10 introductory) |
| Gemini 4 Argon | $4 | $0.20 | $20 | Batch/Flex −50% · from 2026-12-01 (was $2/$10 introductory); Vertex Provisioned Throughput 50% credits for Argon ended 2026-11-30 |
| Gemini 4 Neon | $3 | $0.15 | $15 | Batch −50% · cache writes billed from 2027-01-12 · Google says 32% cheaper per task than Carbon *(self-reported)* |
| Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | Batch/Flex −50% · cache writes billed from 2027-01-12 |
| Gemini 3.8 Flash | $0.75 | $0.075 | $3.75 | Batch/Flex −50% · ⚠️ rises Jan 1 |
| Grok 4.7 | $2 | $0.50 | $6 | Batch −20%; 200K+ prompts double |
| DeepSeek-V4.1-Flash (`deepseek-flash`) | $0.30 / $0.15 off-peak | $0.006 / $0.003 off-peak | $1.20 / $0.60 off-peak | Off-peak (by UTC hour) −50% |
| DeepSeek-V4-Pro (`deepseek-v4-pro`) | $1.32 / $0.66 off-peak | $0.044 / $0.022 | $3.96 / $1.98 off-peak | Off-peak −50% |
| Qwen4-Max (`qwen4-max`, international) | $1.50 | $0.075 (cache hit) | $4.50 | Explicit cache writes cost extra |
| Mistral Large 4 | $0.70 | $0.07 | $2.10 | Batch −50% (the pricing page also shows $0.50/$1.50, so confirm for your ID) |

Source: [nhimg LLM pricing tracker](https://nhimg.org/llm-pricing-tracker), read from provider pages on 2026-11-15; GPT-6.2 rows from [OpenAI pricing](https://developers.openai.com/api/docs/pricing) on 2026-11-19; DeepSeek-V4-Pro from [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing) and Qwen4-Max from [Model Studio pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing) on 2026-11-20. Gemini 4 Carbon and Hydrogen rows from [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) (global endpoint) on 2026-11-23. Gemini 4 Neon from the [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) on 2026-11-26. GPT-6 Sol is not yet in the table. **Re-checked 2026-11-30** against [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing) (Claude rows), [OpenAI pricing](https://developers.openai.com/api/docs/pricing) (GPT-6.2, GPT-6 Astra, GPT-6.1 Sol), [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) (all Gemini 4 rows; Neon is now listed there), [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing) and [xAI release notes](https://docs.x.ai/developers/release-notes) (Grok 4.7): no changes. Qwen4-Max and Mistral Large 4 were not re-checked. **2026-12-01:** Gemini 4 Carbon and Argon rows moved to the $4/$20 rate that [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) lists from December 1, 2026.

**More trackers:** [getdeploying.com/llms](https://getdeploying.com/llms) (199 models, hand-checked) · [benchlm.ai cost ledger](https://benchlm.ai/llm-pricing) (217 models, with value-for-money scores)

## 🪙 Cost levers, in order of effort

1. **Prompt caching:** cached input is 1/10 to 1/40 of list price. Keep prefixes stable (see [Context engineering](../../architecture/context-and-memory/README.md)).
2. **Batch / Flex / lower tiers:** −50% at most providers for work that isn't latency-sensitive (evals, backfills, nightly jobs). OpenAI now also offers 2-hour (−30%) and 8-hour (−40%) background completion windows.
3. **Right-size the model per step:** route classification and extraction to Haiku/Luna/Flash-class models, and keep frontier models for planning and hard reasoning.
4. **Off-peak pricing:** DeepSeek halves its rates by UTC hour, so schedule batch work then.
5. **Trim the harness:** heavyweight harnesses cost 3–5× more for under 2% accuracy. → [Agentic workflows](../../architecture/agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle)

### OpenAI background completion windows · −30% / −40% · 2026-11-17
In the Responses API (public beta), a background request can choose a two-hour or eight-hour completion window, and token rates drop 30% or 40% below Standard. It covers `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra` and `gpt-6-luna`.
**Why it matters:** It is a middle ground between real-time and the Batch API. Agent sub-tasks, evals and enrichment jobs that can wait a few hours get a discount without restructuring into batch files.
Source: [OpenAI API changelog](https://developers.openai.com/api/docs/changelog) · [Background mode guide](https://developers.openai.com/api/docs/guides/background#use-discounted-completion-windows) · Added: 2026-11-19

---

### DeepSeek: built-in search and fetch now billed as tokens · 2026-11-18
From 2026-11-18 12:00 Beijing time, server-side search and web-fetch calls made during a model call are no longer billed as separate tool calls; their results go into the context and are billed as input tokens. The standalone Search and Fetch APIs still cost $0.75 per 1,000 successful requests. Peak hours (full price) are 01:00–04:00 and 06:00–10:00 UTC on weekdays.
**Why it matters:** Agents that lean on DeepSeek's built-in search now pay per token of fetched content, so long pages cost more. Re-estimate cost for tool-heavy runs.
Source: [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing) · Added: 2026-11-20

### Gemini 4: long completions are billed even if the request times out · 2026-11-13
Since 2026-11-13, any Gemini 4 completion over 32K tokens is billed for the tokens it generated even when the request then fails on a client or server timeout. Carbon and Argon also double in price on 2026-12-01 (see the table above).
**Why it matters:** Retrying long generations after a timeout now costs you twice. Raise client timeouts, stream long outputs, or use background/batch modes for long jobs, and re-estimate Gemini 4 budgets for December.
Source: [Vertex pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) · Added: 2026-11-23

## 🖥️ Self-hosting & serving

### Ollama v0.40.18 drops JetPack 5; v0.40.19 speeds up Inkling 2 · 2026-11-24 → 11-26 (missed earlier) 🆕
v0.40.18 moves the bundled llama.cpp to b12651 and removes JetPack 5 support. It also speeds up Inkling 2 decode, prefill and draft rounds on Metal. v0.40.19 makes short Inkling 2 histories, draft proposals and conversation snapshots faster, and bumps the bundled llama-server again (the target build isn't stated).
**Why it matters:** Jetson devices still on JetPack 5 lose support from 0.40.18, so pin `<0.40.18` or move to JetPack 6 first. The llama.cpp b12651 that 0.40.18 bundles is older than b12658, which fixes the llama.cpp RPC server bug (see [AI security](../../architecture/security/README.md)). That matters only if you expose an RPC server yourself.
Source: [Ollama v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18) · [Ollama v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19) · Added: 2026-11-29

### Inkling 2 Mini on one RTX PRO 6000: vLLM nightly + DSpark speculative decoding · 2026-11-25 (missed earlier) 🆕
Hugging Face had a coding agent tune serving of Inkling 2 Mini on a single 96 GB RTX PRO 6000 (sm120, a card the published recipes don't target). Single-user decode rose from about 136 to 190.6 tok/s and 8-user throughput from about 570 to 716 tok/s, using vLLM nightly with the bundled DSpark drafter (7 draft tokens, probabilistic draft sampling). Greedy outputs matched the non-speculative run byte for byte *(self-reported)*. vLLM beat SGLang on this card and varied much less between runs. The drafter needs exactly 7 speculative tokens, and greedy draft sampling was 11% slower at temperature 1.0.
**Why it matters:** It is a working config for a 26B looped MoE on one workstation GPU. Cap the context, because the default 1M-token KV cache plus the drafter does not fit in 96 GB. Lower `--gpu-memory-utilization`, because vLLM v0.34.0 raised its default from 0.92 to 1.0, which leaves no room for the drafter. Pin the image digest, since the setup relies on a nightly build.
```bash
vllm serve thinkingmachines/Inkling-2-Mini \
 --tool-call-parser inkling \
 --enable-auto-tool-choice \
 --reasoning-parser inkling \
 --max-model-len 262144 \
 --gpu-memory-utilization 0.85 \
 --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
```
Source: [Hugging Face blog](https://huggingface.co/blog/inkling-2-mini-inference-hillclimb) · Added: 2026-11-28

### vLLM v0.34.0 · 2026-11-16
PyPI shows v0.34.0 uploaded on 2026-11-16. A copy of the release notes lists breaking changes, including removal of Model Runner V1, a larger default KV block size and a new `gpu_memory_utilization` default. Hugging Face's Inkling 2 Mini serving write-up (above) confirms one of them: the default `--gpu-memory-utilization` went from 0.92 to 1.0, so the KV cache now takes all free VRAM. We still could not open the GitHub release to confirm the other changes.
**Why it matters:** This upgrade changes memory behaviour. If you run a drafter, a second process or anything else on the same GPU, set `--gpu-memory-utilization` explicitly before you upgrade. Read the GitHub release notes and test on staging before rolling it out.
Source: [vLLM on PyPI](https://pypi.org/project/vllm/) · [GitHub release v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) · [Hugging Face blog (default change)](https://huggingface.co/blog/inkling-2-mini-inference-hillclimb) · Added: 2026-11-20 · Updated: 2026-11-28

### vLLM v0.33.0 · 2026-11-01
Faster speculative decoding on NVIDIA and AMD, a ROCm decode path, new model support, and a `/v1/decisions` endpoint. **Breaking changes:** official builds are now **CUDA 13.0 only** (no more 12.9 wheels or images) and move to PyTorch 2.14. The LM Format Enforcer structured-output backend is deprecated: opt-in in v0.34, removed in v0.35.
**Why it matters:** Check GPU drivers before upgrading, and plan a move off LM Format Enforcer if you use it.
```bash
pip install -U vllm   # or image vllm/vllm-openai:v0.33.0
```
Source: [AI/TLDR release summary](https://ai-tldr.dev/releases/vllm-v0-33-0/) · Added: 2026-11-18

### vLLM tiered KV-cache offloading
vLLM can now offload KV cache to CPU memory and disk tiers, which helps agentic workloads with long, shared prefixes.
Source: [vLLM blog](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) · Added: 2026-11-18

### Run local models inside Claude Code / Codex · Unsloth
`unsloth start claude` (or another supported agent) connects coding agents to a local model served by Unsloth Studio.
**Why it matters:** It is the easiest route to offline or private coding-agent runs with open models.
Source: [Unsloth on PyPI](https://pypi.org/project/unsloth/2026.8.1/) · Added: 2026-11-18

### inferd · Incept5 · 2026-11-05
An Apache-2.0 inference engine for Macs, built to serve many concurrent agents (128 in their demo).
Source: [GitHub](https://github.com/Incept5-AI/inferd) · Added: 2026-11-18

## 🧩 Open-weight models worth serving
See [LLM news](../news/README.md): Kimi K3.1 Pro (2.8T MoE), Mistral Large 4, Ripple-65B (Apache 2.0), Meta Muse Spark Open, and Thinking Machines' Inkling 2 Small (594B MoE) and Inkling 2 Mini (26.4B looped MoE, 1M context; both Apache 2.0). The lab lists Inkling 2 Mini support in vLLM, SGLang, Ollama and llama.cpp GGUF builds. Two more large MoEs landed in late November: **GigaChat 4** (708B / 41B active, MIT, 1M context), whose card pins a specific SGLang commit and also ships FP8 and GGUF repos, and **ERNIE 5.5 Flash Preview** (280B / 14B active, Apache 2.0 for the preview weights), which runs on SGLang or on vLLM (its card pins `vllm==0.32.0` plus Baidu's vLLM-ERNIE plugin, so test before using it with vLLM 0.34). Check each licence before commercial use.
