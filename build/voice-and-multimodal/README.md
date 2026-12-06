# Voice & multimodal

_Last updated: 2026-12-07_

> Building beyond text chat: realtime voice agents, speech-to-text and text-to-speech, vision and document understanding, and agents that drive a screen or browser.

## 🧭 Voice agent architectures

| Approach | How it works | Trade-off |
|---|---|---|
| **Cascaded (STT → LLM → TTS)** | Three models chained, often with streaming between them | Most control (swap any part, inspect text, use any LLM); latency adds up across hops |
| **Speech-to-speech (realtime APIs)** | One model takes and returns audio | Lowest latency and keeps tone; less control and harder to debug or evaluate |
| **Hybrid** | Realtime model for conversation, text LLM for tool-heavy reasoning | Best of both, more moving parts |

**What breaks in production:** turn-taking and interruptions (barge-in), latency budgets per hop, telephony audio quality, and evaluating conversations rather than single replies. Frameworks such as Pipecat and LiveKit Agents handle transport, voice activity detection and turn-taking for you.

## 🧭 Vision, documents & computer use

- **Documents:** for PDFs with tables and charts, compare a vision model reading page images against a parser + text model; the right answer depends on layout complexity. → [RAG & retrieval](../../architecture/rag-and-retrieval/README.md)
- **Computer and browser use:** powerful but slow and costly per task; run it in a sandbox and with narrow permissions. → [Agent infrastructure](../../architecture/agent-infrastructure/README.md) · [AI security](../../architecture/security/README.md)

---

## ⏰ Action items

| Date | What | Do |
|---|---|---|
| 2026-12-13 | Vertex AI support for `gemini-live-2.5-flash-native-audio` retires | Migrate to Gemini 3.8 Live ([model page](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash-live-api)) |
| 2026-12-15 | ElevenLabs agents on `gpt-4.1`, `gpt-4.1-mini`, `gpt-4o` or `gpt-4o-mini` start sending 10% of requests to `gpt-6-luna` (all from 2027-01-09; shutdown 2027-01-14) | Pick and test a replacement LLM now |
| 2027-02-26 | OpenAI shuts down `/v1/audio/translations` (deprecated, notice dated 2026-08-26) | Move speech translation to `/v1/realtime/translations` ([OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |

## 🗞️ Latest

<!-- newest first: realtime/STT/TTS releases and prices, voice frameworks, vision and computer-use changes -->

### Gemini 4 Live and Gemini 4 Live Translate in preview for developers · 2026-12-02 🆕
Google released two voice models on 2026-12-02. Gemini 4 Live is a speech-to-speech model, and Gemini 4 Live Translate does live translation across 70+ languages. Developers get preview access in Google AI Studio and the Gemini Live API (WebSocket), and the models are also in Antigravity. Use through Gemini for business via API is listed as "coming soon", and Vertex isn't mentioned. Google says Live cuts first-audio latency to 0.39 s and lifts Tau Voice V2 accuracy from 65.1% to 79.6%, and that Translate cuts start offset from 3.20 s to 1.83 s *(self-reported)*. Custom voice replication is limited to Tier 3 projects, and streams carry a SynthID watermark. VentureBeat reports model IDs `gemini-4-live` and `gemini-4-live-translate` and paid-tier prices of $3.00 input / $12.00 output per 1M audio tokens for Live and $3.50 / $21.00 for Translate; Google's launch post gives neither, so confirm both in the Gemini API docs before you budget. The Live Translate docs page I could read still showed the older `gemini-3.5-live-translate-preview`: audio input only, no tools, function calling or system instructions, `translationConfig.targetLanguageCode` to pick the target.
**Why it matters:** it is the first big-vendor realtime refresh since GPT-Live, and the translate model is translation-only (no tools), so it fits an interpreter feature, not an agent. Test it against your current realtime model on your own audio before you switch.
Source: [Google: Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) · [Live translation docs](https://ai.google.dev/gemini-api/docs/live-api/live-translate) · [VentureBeat (prices, model IDs)](https://venturebeat.com/ai/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x) · Model launch: [Models](../../models/news/README.md) · Added: 2026-12-07

### Deepgram: US-only endpoint GA, 26 more Nova-3 language updates · 2026-11-23 → 11-24 🆕
`api.us.deepgram.com` is now generally available. Like the EU, Australia and India endpoints, it keeps storage and inference in the region. With zero data retention on (`mip_opt_out=true`), all processing stays there, and if the region is down, requests fail rather than fall back to another region. On 11-24 Nova-3 added Odia, Santali, Southern Ndebele and Western Frisian, and improved monolingual models for 22 existing languages, for batch and streaming.
**Why it matters:** US data-residency requirements can now be met by changing the base URL. Because the endpoint fails closed, you need your own retry and failover plan.
Source: [Deepgram changelog](https://developers.deepgram.com/changelog) · Added: 2026-11-30

### ElevenLabs: agents as code, 100,000-character Eleven v4 requests, stricter branch merges · 2026-11-23 🆕
**New:**
- The Python and JavaScript SDKs from v2.80.0 have an `Agent` builder. One definition holds an agent's settings, tools and workflow. `agents.push()` creates or updates the agent and every webhook and client tool it uses, and `validate()` checks an agent in CI without an API key.
- Eleven v4 and v4 Turbo text-to-speech accept up to 100,000 characters per request, up from 10,000.
- Realtime STT takes up to 50 keyterms (1,000 characters in total). Single-use `realtime_scribe` tokens can set `max_session_duration_seconds`.
- Agent LLMs add `gpt-6.2-sol`, `gpt-6.2-astra`, `gemini-4-hydrogen` and `gemini-4-neon`. The GPT-6.2 models and Neon default to low reasoning effort.
- Swift SDK v4.0.0 is the first stable release of the redesigned conversation client.

**Behaviour changes:**
- Merging or rebasing an agent branch with conflicts now returns `409 merge_conflicts_unresolved` unless `conflict_resolutions` settles every conflict, instead of picking a side.
- Changing agent environments or environment variables needs the `agents_environment_variables_write` permission. Agents write access alone is no longer enough.

**Why it matters:** voice agents can now live in your repo and deploy from CI. Before you upgrade, check any scripts that merge branches or edit environments through the API, and the API keys they use.
Source: [ElevenLabs changelog, 2026-11-23](https://elevenlabs.io/docs/changelog) · [PyPI: elevenlabs 2.80.0](https://pypi.org/project/elevenlabs/2.80.0/) · Added: 2026-11-30

### Pipecat 1.17.0: native SIP transport, Rime Prism speech-to-speech, new realtime traces · 2026-11-22 🆕
**New:**
- A native `SIPTransport` (`pipecat-ai[sip]`, built on baresip-python) registers a SIP account or dials through a trunk. It handles dial-in, dial-out, DTMF, hold and resume, and REFER-based and attended transfers, without a Daily room in the path. Its receive jitter buffer now defaults to a fixed 40–60 ms, about 60 ms less turn latency than the stack's 100–200 ms *(self-reported)*.
- `RimeRealtimeLLMService` adds Rime Prism speech-to-speech. AWS Transcribe STT gets automatic language identification. Deepgram Flux gets `vad_force_turn_endpoint`, so your own turn strategy decides when a user's turn ends.

**Breaking (⚠️ in the changelog):**
- Realtime speech-to-speech services (Gemini Live, OpenAI Realtime, Azure, Nova Sonic, Grok, Inworld, Ultravox) emit new tracing spans. `llm_response` now covers a whole reply, `llm_tool_call` uses `gen_ai.*` attributes, and the `stt` and `llm_request` spans are gone.
- In realtime mode, processors between the aggregators see `LLMMessagesAppendFrame` instead of `LLMContextFrame`.
- Without aggregators, Gemini Live needs an opening `LLMContextFrame`.
- `pipecat eval` requires a `SegmentedSTTService` for the bot's speech.
- `HumeTTSService` is removed. The changelog says Hume shut down its TTS API.

**Other changes:**
- `AssemblyAISTTService` defaults to `assemblyai-stt-3-7-realtime-agent`.
- `InceptionLLMService` is deprecated because Inception stops serving the Mercury API after 2026-12-28.

**LiveKit Agents 1.9.0** reached PyPI on 2026-11-25. It adds multi-turn answering-machine detection that follows a call through screeners, voicemail, IVR menus and hold queues, a decision-model fallback within LiveKit Inference or across providers, and `commit_user_turn()` returning a handle so you can wait for the reply to finish playing. New providers include ElevenLabs Scribe v3 Live STT, SILMA AI TTS, Gnani and Zoom Voice Agent. Two breaking changes: answering-machine detection now uses opening instructions instead of `say()` or `generate_reply()`, and Tavus `DEFAULT_FACE_ID` is removed (release notes read 2026-12-07).
**Why it matters:** voice-agent dashboards built on the old realtime spans will break after you upgrade. Stay on 1.16 until your tracing queries are updated, and move off Hume and Inception now.
```bash
pip install "pipecat-ai[sip]==1.17.0"
```
Sources: [Pipecat CHANGELOG](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/CHANGELOG.md) · [PyPI: pipecat-ai](https://pypi.org/project/pipecat-ai/) · [PyPI: livekit-agents](https://pypi.org/project/livekit-agents/) · Added: 2026-11-30

### Gemini 3.5 Transcribe: voice editing of dictated text (missed earlier) · 2026-11-17 🆕
`gemini-3.5-transcribe` and `gemini-3.5-transcribe-live` can now edit, rewrite and format dictated speech by voice, or edit existing text passed as `source_text`.
**Why it matters:** a dictation feature that says "make that a bulleted list" no longer needs a separate LLM call after transcription.
Source: [Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog) · [Audio transcription: voice editing](https://ai.google.dev/gemini-api/docs/transcribe#voice-editing) · Added: 2026-11-30

### Deepgram: pay per request through AWS Marketplace with x402 · 2026-11-20
Agents can now buy Deepgram Nova-3 speech-to-text, Flux TTS and Aura-2 text-to-speech per request through AWS Marketplace, paying over x402 with no Deepgram API key; charges land on the AWS account. In the same week Nova-3 gained 36 new monolingual languages (2026-11-16) and improved models for German and Hindi (2026-11-17), and improved models for 15 more languages on 2026-11-12.
**Why it matters:** An agent can use speech services without you issuing and storing another vendor key, which suits AgentCore's new agentic payments ([AWS](../../platforms/aws/README.md)). Set spending limits first. If you use the Deepgram CLI's MCP server, note that `dg mcp` dropped the SSE transport in CLI 0.4.1.
Source: [Deepgram changelog](https://developers.deepgram.com/changelog) · Added: 2026-11-23

### browser-use 1.0: rewritten engine, cloud browser by default · 1.0.7 on 2026-11-21
The open-source browser-agent library reached 1.0 on 2026-11-10 and has shipped point releases since (1.0.7 on 2026-11-21). Per the PyPI docs, `Browser()` now starts a Browser Use **Cloud** browser by default and the default model is `bu-4.0` on the Browser Use gateway, both using one `BROWSER_USE_API_KEY`. A local browser is `Browser('chromium')`. Requires Python 3.11+.
**Why it matters:** An unpinned `pip install browser-use` now moves you from 0.x to 1.0, and with default settings, pages and prompts go to Browser Use's cloud. Pin the version, pass an explicit local browser and LLM if data must stay with you, and read the project's MIGRATING.md before upgrading.
```bash
pip install 'browser-use==1.0.7'
```
Source: [PyPI: browser-use](https://pypi.org/project/browser-use/) · 1.0.0 released 2026-11-10; 1.0.9 is the latest on PyPI (2026-11-26, notes not reviewed; checked 2026-11-30) · Added: 2026-11-23

### ElevenLabs: cheaper Scribe pricing, agent timeouts and LLM fallbacks · 2026-11-16/17
Speech to Text now costs $0.20 per hour of audio for batch and $0.22 per hour for realtime, for every Scribe model on self-serve and Business plans (Enterprise unchanged). That includes Scribe v3 (`scribe_v3`) and Scribe v3 Live (`scribe_v3_live`), released 2026-11-09. Also: the ElevenAgents API enforces request timeouts from 2026-11-26, the GPT-4.1/4o agent LLMs move to `gpt-6-luna` on a schedule, and stream-input WebSockets now close with 1008 `model_not_found` for an unknown `model_id` (previously 1011).
**Why it matters:** Re-run your STT cost comparison. Agents must handle 504s, and any client that checks WebSocket close codes needs updating. Dates are in the action items above.
Source: [ElevenLabs changelog, 2026-11-17](https://elevenlabs.io/docs/changelog/2026/11/17) · [Changelog](https://elevenlabs.io/docs/changelog) · Added: 2026-11-23

### Pipecat 1.16.0 and LiveKit Agents 1.8.13: framework upgrades · 2026-11-12 / 2026-11-18
**Pipecat 1.16.0** (2026-11-12) has several breaking changes. A function call that returns `""`, `{}` or `False` now triggers an LLM reply (return `None` to finish silently). Diarization moves from `user_id` to `frame.speaker`. `resampy`, `soxr` and `audioop-lts` are no longer core dependencies. `SonioxSTTService` defaults to `stt-rt-v6`. New: Zoom AI realtime speech-to-speech, HeyGen TTS, Rime STT, and `EvalRubric` for judging conversations. **LiveKit Agents** reached 1.8.13 on 2026-11-18, alongside a 2.0.0b2 pre-release; its docs cover OpenAI GPT-Live with backend delegation through the OpenAI plugin or LiveKit Inference.
**Why it matters:** Check tool handlers that return empty values before upgrading Pipecat, because they will now make the bot speak. Treat LiveKit 2.0 as a beta to test, not to deploy. GPT-Live API changes: [LLM APIs](../llm-apis/README.md).
```bash
uv add "livekit-agents[openai]~=1.8"
```
Sources: [PyPI: pipecat-ai](https://pypi.org/project/pipecat-ai/) · [Pipecat releases](https://github.com/pipecat-ai/pipecat/releases) · [PyPI: livekit-agents](https://pypi.org/project/livekit-agents/) · [LiveKit docs: GPT-Live](https://docs.livekit.io/agents/models/realtime/gpt-live) · Added: 2026-11-23

**Elsewhere, week of 2026-11-23:** Amazon Textract Insights for schema-driven document extraction is on the [AWS](../../platforms/aws/README.md) page. The Anthropic computer-use tool migration to `computer_toolset_20260801` is on the [LLM APIs](../llm-apis/README.md) page.

## 📚 Reference

<!-- older or background entries -->
