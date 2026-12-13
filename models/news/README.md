# LLM news: models, trends, techniques

_Last updated: 2026-12-14 · This page keeps about 30 days; older items move to [archive/](archive/)_

> Only what changes a builder's decision. Every model row carries its **API ID** and a primary source. Benchmark numbers are vendor claims unless marked otherwise.

## ⚡ Action items

| Deadline | What | Do this |
|---|---|---|
| **2026-12-15** | OpenAI: no organization can create new self-serve fine-tuning jobs. The cutoff was moved up from 2027-01-06 | Start any last OpenAI fine-tuning runs before this date, or move training to open models ([Fine-tuning](../fine-tuning/README.md)). Inference on existing fine-tunes continues until the base model is retired. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations#update-to-openais-self-serve-fine-tuning)) |
| **2027-01-06** | OpenAI shuts down `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts*` | Move speech to `gpt-realtime-2.1-mini`. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| **2027-01-11** | OpenAI EU data residency: fast and priority tiers end for GPT-5.2, GPT-5.4 and GPT-5.4 mini | Switch to the default `service_tier` or move to GPT-6.2. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| **2027-01-14** | OpenAI shuts down the `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14` and `gpt-4.1-mini-2025-04-14` snapshots | Move to `gpt-6-luna` and re-run evals. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| **2027-01-20** | OpenAI shuts down `gpt-realtime`, `gpt-realtime-mini`, `gpt-audio`, `gpt-audio-mini` and the `gpt-4o` realtime/audio variants | `gpt-realtime-2.1`, `gpt-realtime-2.1-mini` or `gpt-audio-1.5`. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| **2027-01-22** | Claude Opus 4.5 retirement (deprecated 2026-11-23) on the Claude API, Claude Platform on AWS, Google Cloud (Anthropic managed) and Microsoft Foundry; Bedrock and Google-managed Vertex set their own dates | Move `claude-opus-4-5` / `claude-opus-4-5-20251101` to `claude-opus-5-5` using the [migration guide](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45). ([model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)) |
| **2027-02-10** | OpenAI shuts down `gpt-image-2` and `gpt-image-2-2026-04-21` (announced 2026-11-10) | Move image generation to `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` and re-check output quality and cost. ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| when you switch | GPT-6.2 Astra / Sol migration | `gpt-6.2-astra` and `gpt-6.2-sol` reject reasoning effort `none`, need the Responses API for tool calling, and change how reasoning is preserved when you edit a conversation prefix and how top-level `instructions` are handled. Read the migration quickstart before swapping IDs. ([changelog](https://developers.openai.com/api/docs/changelog) · [migration guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra#gpt-6.2-astra-migration-quickstart)) |
| ongoing | Short model lifetimes | DeepSeek-V4-Flash went from beta (Jul 31) to retired (Sep 10), and Gemini 3.7 Flash was deprecated eight weeks after release. Pin dated IDs and watch deprecation trackers. ([source](https://nhimg.org/llm-release-tracker)) |

---

## 🆕 New models (Nov–Dec 2026)

Newest first. Status is as of release.

| Date | Provider | Model | API ID | Status | Source |
|---|---|---|---|---|---|
| 2026-12-11 | OpenAI | **GPT-6.3 Astra**: $8/$40 per 1M in/out (cached input $0.40); above 272K input tokens $16/$60. 1.05M context (922K max input), 128K max output, knowledge cutoff 2026-05-18. OpenAI says API serving is 25% faster and the Responses API now takes audio input and has a video-understanding tool (self-reported). Also listed on AI Gateway and OpenRouter | `gpt-6.3-astra` | Released | [Model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [Announcement](https://openai.com/index/introducing-gpt-6-3-astra/) |
| 2026-11-24 | OpenAI | Healthcare configurations: select models paired with a clinical-question harness; web search uses a dedicated index of medical sources. Pricing is in the healthcare section of OpenAI's pricing page | `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare`, `gpt-6-astra-healthcare`, `gpt-6.1-sol-healthcare` | Released (Responses API only) | [Changelog](https://developers.openai.com/api/docs/changelog.md) |
| 2026-11-23 (HF upload; missed earlier) | Baidu | ERNIE 5.5 Flash Preview, **open weights** (Apache 2.0 for these weights; the Base model has its own licence): 280B total / 14B active MoE, 1M context, FP4 expert weights with a DSpark draft head. An intermediate post-training checkpoint, not the final release. Serve with SGLang, or vLLM 0.32.0 plus Baidu's vLLM-ERNIE plugin | OpenRouter `baidu/ernie-5.5-flash-preview:free` | Open weights (preview); API via Qianfan | [Hugging Face](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) |
| 2026-11-20 (HF upload; missed earlier) | Sber (ai-sage) | GigaChat 4, **open weights** (MIT): 708B total / 41B active hybrid MoE (DeepSeek Sparse Attention + Gated DeltaNet), 1M context, instant and reasoning modes in one model. FP8, BF16 and GGUF repos, plus a 37B-A4B sibling. Native SGLang support (pinned commit on the card) | — | Open weights | [Hugging Face](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) |
| 2026-11-20 (missed earlier) | Thinking Machines | Inkling 2 Mini, **open weights** (Apache 2.0): 26.4B total / 3.4B active (looped MoE), 1M context, text + image input. Supported in vLLM, SGLang, Ollama, llama.cpp (GGUF) and Unsloth per the lab; on AI Gateway since 11-24 | — (HF `thinkingmachines/Inkling-2-Mini`) | Open weights; API via Tinker | [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini/) · [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) |
| 2026-11-18 (missed earlier) | Google | **Gemini 4 Neon**: mid tier between Hydrogen and Carbon, 1M context; $3/$15 per 1M in/out (cached $0.15); Google says 32% cheaper per task than Carbon at default effort (self-reported) | `gemini-4-neon` | Gemini API paid tier (AI Studio), Antigravity, Gemini app | [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) · [AI Gateway](https://vercel.com/changelog/gemini-4-neon-now-available-on-ai-gateway) |
| 2026-11-19 | OpenAI | GPT-Live-1.1: realtime voice model with better pronunciation, accent consistency and transcription in multilingual conversations | `gpt-live-1.1` | Released (Live API) | [Changelog](https://developers.openai.com/api/docs/changelog) |
| 2026-11-17 | OpenAI | **GPT-6.2 Astra** (hardest reasoning and coding); $8/$40 per 1M in/out, cheaper than GPT-6 Astra's $10/$50; 1.05M context, 128K max output | `gpt-6.2-astra` | Released (Responses + Chat Completions) | [Changelog](https://developers.openai.com/api/docs/changelog) · [Model page](https://developers.openai.com/api/docs/models/gpt-6.2-astra) |
| 2026-11-17 | OpenAI | **GPT-6.2 Sol** (everyday coding and agents); $2/$10 per 1M in/out, same as GPT-6.1 Sol; 1.05M context, 128K max output | `gpt-6.2-sol` | Released (Responses + Chat Completions) | [Changelog](https://developers.openai.com/api/docs/changelog) · [Model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| 2026-11-16 | Alibaba | Qwen4-Max: 2.4T total / ~71B active, 1M context; ~35% fewer tokens than Qwen3.8-Max on Alibaba's Work360 benchmark (self-reported). Not open weights; smaller open Qwen4 models promised | `qwen4-max` | API (Model Studio); $1.50/$4.50 per 1M in/out (international), cache hit $0.075 | [Alibaba Cloud](https://www.alibabacloud.com/press-room/alibaba-unveils-qwen4-max) · [Model Studio pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |

Older rows: [archive/](archive/). Trackers used: [nhimg LLM release tracker](https://nhimg.org/llm-release-tracker) · [nocode.mba November tracker](https://www.nocode.mba/ai-release-tracker/2026/11) · [ThursdAI November releases](https://thursdai.news/releases/2026-11)

---

## 📰 Launch notes

### Gemini 4 Neon · Google · 2026-11-18 (missed earlier)
Google's new mid-tier Gemini 4 model sits between Hydrogen ($1.50/$7.50) and Carbon. It costs $3/$15 per 1M tokens with cached input at $0.15, has a 1M-token window, and is on the Gemini API paid tier through AI Studio. Google reports it costs 32% less per task than Carbon at default effort *(self-reported)*. It is already the default model in Antigravity and GA in GitHub Copilot.
**Why it matters:** Carbon doubles to $4/$20 on 2026-12-01, so Neon is the obvious model to evaluate for agentic coding before that date. The blog post doesn't say whether Neon is preview or GA, or give a Vertex date, so check before you pin it in production.
Source: [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) · [AI Gateway changelog](https://vercel.com/changelog/gemini-4-neon-now-available-on-ai-gateway) (`google/gemini-4-neon`) · Added: 2026-11-26

### GPT-6.3 Astra · OpenAI · 2026-12-11
A point release of the top OpenAI tier, at the same list price as GPT-6.2 Astra. OpenAI claims it beats Claude Fable 5.2 on Terminal-Bench 4.1 at about a tenth of the cost per task (self-reported, via Simon Willison; we did not read the announcement).
**Why it matters:** the price and context are unchanged, so the cost case is about tokens per task, not list price. Re-run your own evals before moving `gpt-6.2-astra` traffic, and check the 2x input price above 272K tokens for long-context jobs. Don't assume the GPT-6.2 migration notes (no `none` effort, Responses API for tools) are relaxed: the model page doesn't say.
Source: [Model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [Simon Willison](https://simonwillison.net/tags/llm-release/) · [AI Gateway](https://vercel.com/changelog) · Added: 2026-12-14

### GPT-6.2 Astra & Sol · OpenAI · 2026-11-17
OpenAI's next point release: `gpt-6.2-astra` for demanding reasoning and coding, and `gpt-6.2-sol` for everyday coding and agent workflows. Astra drops to $8/$40 per 1M tokens (cached input $0.40), and Sol stays at $2/$10. Both have a 1.05M-token window (922K max input) and 128K max output.
**Why it matters:** Astra-class work gets 20% cheaper. It is not a drop-in swap, though: reasoning effort `none` is rejected, tool calling needs the Responses API, and reasoning-preservation and `instructions` behaviour change. Re-run your evals and follow the migration quickstart. Also on Bedrock → [AWS](../../platforms/aws/README.md).
Source: [OpenAI API changelog](https://developers.openai.com/api/docs/changelog) · [Astra model page](https://developers.openai.com/api/docs/models/gpt-6.2-astra) · [Sol model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol) · Added: 2026-11-19

## 📈 Trends

### The harness matters as much as the model
Builders increasingly frame it as *Agent = Model + Harness*. Several 2026 reports show the same model moving dozens of leaderboard places when only the harness changes. Spending on your harness (tools, context management, verification) often beats switching models. → [Agentic workflows](../../architecture/agentic-workflows/README.md)
_Added: 2026-11-18_

### Frontier-scale open weights keep arriving
Kimi K3.1 Pro (2.8T MoE), Mistral Large 4 and Meta's Muse Spark Open all shipped weights between mid-October and early November. Self-hosting near-frontier models is now realistic for well-resourced teams, but read the licences: Kimi's and Meta's carry commercial conditions.
_Added: 2026-11-18_

### Capability-gated models
Labs now ship dual-use variants behind approval: GPT-6 Cyber (Daybreak), GPT-6 Rosalind (approved orgs) and Claude Mythos 5.2 (verified orgs). Plan for capability tiers that depend on your organisation's verification status.
_Added: 2026-11-18_

## 🧪 New techniques

### Probability-returning "decision" APIs · Google Gemini Decisions API
A non-text API for yes/no, multiple-choice and rubric scoring that returns probabilities: up to 1,000 questions per call at $0.10 per 1M input tokens.
**Why it matters:** It is a better fit than free-text generation for classification, routing and LLM-as-judge evals, because you get calibrated scores instead of parsing prose.
Source: [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api) · Added: 2026-11-18

### Weight-space programming · MIT CSAIL
GPT-6 Astra edited a small model's weights directly, with no training run, and raised MATH-500 from 7.9% to 48.1% by changing 0.016% of the weights (as reported).
**Why it matters:** This is early research, but it hints at a "model surgery" alternative to fine-tuning. → [Research to watch](../../learn/research/README.md)
Source: [Blog](https://rikiyat.github.io/blog/weight-space-programming/) · Added: 2026-11-18
