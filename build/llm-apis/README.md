# LLM APIs & structured output

_Last updated: 2026-12-14_

> The provider API features you write code against: structured outputs, tool calling, streaming, batch and files, and the breaking changes between versions. Model launches live in [LLM news](../../models/news/README.md); prices in [Inference & cost](../../models/cost-and-serving/README.md).

## 🧭 Feature map

| Feature | What to check before relying on it | Why it matters |
|---|---|---|
| **Structured outputs / JSON schema** | Is the schema *enforced* (constrained decoding) or only requested? Which schema keywords are supported? | Enforced schemas remove a whole class of parse failures and retries |
| **Tool / function calling** | Parallel calls, forced tool choice, strict argument schemas, max tools | Agents live or die on reliable tool calls; keep tool lists short |
| **Streaming** | Event format, partial JSON for tool arguments, how errors arrive mid-stream | Perceived latency and UX; error handling differs from non-streaming |
| **Batch** | Discount, turnaround window, size limits | Usually the cheapest way to run evals and backfills |
| **Files & citations** | Upload limits, retention, whether citations point at exact spans | Grounded answers without building your own RAG for small corpora |
| **Built-in tools** | Web search, code execution, computer use: pricing and data handling | Saves building infra, but check how they are billed and logged |

**Portability rule:** keep a thin internal interface (messages, tools, schema) and adapt per provider, or use a library that does it ([Libraries](../libraries/README.md)). Pin model IDs and re-run evals before switching.

**Validation libraries:** Pydantic (Python), Zod (TypeScript) and Jackson/records (JVM) define the schema once; libraries such as Instructor, Outlines and BAML add retries and constrained decoding where the provider doesn't.

---

## 🗞️ Latest

<!-- newest first: new API features, breaking changes, migration guides -->

### Anthropic: async tools on the Messages API, batch OTel spans, Managed Agents permission policies · 2026-12-09 → 12-10 🆕
**Async tools** (12-09): a `tool_result` with `status: "running"` answers a slow tool call right away, and you send the final result later. Declare the wait tool in `tools` and check `capabilities.async_tools.supported` in the Models API. Managed Agents has a matching beta: set `async_tools` to `{"type": "enabled"}` when creating a session. Custom tools in Managed Agents also accept permission policies `auto` or `always_ask`, and responses now show `always_allow` on custom tools with no policy, so update the `ant` CLI before the next `ant apply`. On 12-10 the API started emitting `anthropic.messages.create` spans for requests inside a Message Batch; send a `traceparent` header with the sampled flag off to opt a batch out.
**Why it matters:** async tools remove the need to hold a request open for long-running tool work. Batch spans can carry prompts and replies when full content is on, so check your trace backend's retention. Also on 12-09: Console API keys, including Admin keys, can now only view and test telemetry destinations; changing them needs the Console, `ant` signed in as an admin, or a service-account `org:admin` token.
Source: [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) · Added: 2026-12-14

### Anthropic: Terraform provider (beta) for Claude Platform resources · 2026-12-03 🆕
The provider manages organization resources (workspaces, service accounts, Workload Identity Federation issuers and rules) and Claude Managed Agents resources (agents, environments, vaults, skills). On Claude Models on Google Cloud and Claude Platform on AWS it covers many of these; on Claude Managed Agents on Amazon Bedrock (beta from 2026-12-01, AWS-operated and billed) it covers agents, memory stores and memories. Install with the registry source address `anthropics/anthropic`.
**Why it matters:** agent definitions and service accounts can now live in code review and CI rather than console clicks, which helps if several environments need identical agents. It is beta, so pin the provider version.
Source: [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) · [Terraform provider docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform) · Added: 2026-12-07

### Provider SDKs catch up with the 30 Nov shutdowns: Anthropic Python 2.15.0 / TS 1.15.0, OpenAI Python 3.61.0 / Node 7.66.0 · 2026-11-30
- **Anthropic** (`anthropic` 2.15.0, `@anthropic-ai/sdk` 1.15.0): the retired Claude Sonnet 4.5 model IDs are removed from the SDKs' model lists, and the docs now say which `speed` value needs the fast-mode beta header. The Python SDK also tightens argument checks in the structured-output helpers and fixes two credential bugs: a 401 now drops the cached token even with `max_retries=0`, and processes that share one login no longer keep refreshing each other's tokens. New Admin API error codes cover unconfirmed API-key requesters and cost-report size limits.
- **OpenAI** (`openai` 3.61.0 Python, 7.66.0 Node): Evals and saved prompt references are marked deprecated in the SDK types, matching the 2026-11-30 shutdown. The Python SDK now honours a changed module-level base URL for WebSocket connections.

**Why it matters:** after upgrading, type checks flag any code that still names a Sonnet 4.5 ID or calls the Evals or stored-prompt APIs, which is the clean-up list for the 30 Nov changes. Multi-process Python workers that share a Claude login should take 2.15.0 for the token-refresh fix.
Source: [anthropic-sdk-python CHANGELOG](https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/main/CHANGELOG.md) · [anthropic-sdk-typescript CHANGELOG](https://raw.githubusercontent.com/anthropics/anthropic-sdk-typescript/main/CHANGELOG.md) · [openai-python CHANGELOG](https://raw.githubusercontent.com/openai/openai-python/main/CHANGELOG.md) · [openai-node CHANGELOG](https://raw.githubusercontent.com/openai/openai-node/main/CHANGELOG.md) · Added: 2026-12-01

### Google: file slicing controls for Gemini 4 (missed earlier) · 2026-11-23
With file slicing, a request names the part of an uploaded file the model should load, and only those tokens are billed:
- **Documents and slides:** `start_page`/`end_page`, a `resolution` (`low`, `medium` or `high`), and `content_layers` (`page_text` or `page_image`).
- **Spreadsheets:** `sheet_index` and `visible_cells`.
- **Video and audio:** `start_offset`/`end_offset`.

It works with every Gemini 4 model and with Files API URIs. You can reuse the same URI across turns, and also inside a function result, so an agent can pick its own slices. Without options, documents load as layout-preserving page images. Partners report token savings: 14× for single-page text extraction (Vercel) and 67% on a PDF (LiteLLM) *(self-reported)*.
**Why it matters:** Skim a large PDF or workbook as text first, then load only the page you need as a high-resolution image, without splitting files yourself. Look up the exact request nesting in the docs before you code against it.
Source: [Google blog: file slicing controls](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) · Added: 2026-11-28

### Instructor 1.18.0: strict OpenAI batch schemas, failed batch items returned, unknown tool calls raise · 2026-11-26
Published to PyPI on 2026-11-26 (the changelog heading says 2026-09-26). Upgrade notes that change behaviour: completed batch retrieval now returns failed requests as `BatchError` records; OpenAI batch schemas use strict structured outputs, so every named field is required (use nullable fields) and arbitrary-key mappings are rejected; unknown parallel tool calls raise `ResponseParsingError` and go through your retry policy instead of being dropped; incomplete non-streaming OpenAI Responses raise `IncompleteOutputException` and aren't cached; streamed JSON over 1 MiB or 128 levels deep raises `ValueError`. Security: remote-media URLs that use IPv6 transition addresses (NAT64, 6to4, Teredo) to reach private IPv4 are rejected. New and opt-in: `Mode.DECISIONS` for typed choice, predicate and score questions, and optional custom IDs for batch requests.
**Why it matters:** batch jobs and parallel-tool code that relied on silent drops will now see errors. Check models with defaulted fields before you upgrade OpenAI batch pipelines.
Source: [Instructor CHANGELOG](https://raw.githubusercontent.com/567-labs/instructor/main/CHANGELOG.md) · [PyPI 1.18.0](https://pypi.org/project/instructor/1.18.0/) · Added: 2026-11-27

### Anthropic: Enterprise Frontier Safeguards (beta) and storage webhooks · 2026-11-23
Enterprise Frontier Safeguards (EFS) is now in beta on Claude Platform, Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed). Eligible organizations get Zero Data Retention while encrypted copies of prompts and responses ("Sealed Safety Data") are written to a bucket in their own cloud account; workspaces left on Anthropic-managed storage are not covered. Two new organization webhook events, `external_storage.failed` and `external_storage.recovered`, fire when that bucket fails or passes Anthropic's daily check.
**Why it matters:** It is the route to ZDR-style data handling for teams that need it. If you enable it, wire up the storage webhooks, because a misconfigured bucket is now something you have to monitor.
Source: [Claude release notes](https://platform.claude.com/docs/en/release-notes/overview) · [EFS setup guide](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console) · Added: 2026-11-24

### OpenAI: `/v1/prompts`, Evals API and Agent Builder shut down 2026-11-30
Announced on 2026-06-03, the shutdown took effect on 2026-11-30. Reusable prompt objects (`/v1/prompts`) and Agent Builder are marked deprecated, and the Evals dashboard, API and graders are listed as read-only. The deprecations page now gives these replacements:
- **Prompts:** move prompt content into your application code (there is a migration guide).
- **Evals:** Promptfoo. Fine-tuning graders follow the separate fine-tuning timeline.
- **Agent Builder:** the Agents SDK or ChatGPT Workspace Agents, with a migration guide. ChatKit remains available.

**Why it matters:** code that sends stored prompt IDs or calls the Evals API stopped working on 2026-11-30. Grep for stored prompt IDs and Evals API calls. Evals are already read-only, so move eval runs to another tool now. Model retirements on the same page are in [LLM news](../../models/news/README.md#-action-items).
Source: [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) (checked 2026-11-30) · Added: 2026-11-24 · Updated: 2026-11-30

### OpenAI: standby mode for GPT-Live WebRTC sessions · 2026-11-19
GPT-Live-1 and GPT-Live-1.1 WebRTC sessions can enter a standby mode that pauses inference while the session is inactive and resumes when someone speaks. The same changelog entry adds `gpt-live-1.1`, which you select in an existing Live session configuration (`v1/live/sessions`); see [LLM news](../../models/news/README.md).
**Why it matters:** Long-open voice sessions (call centres, assistants left running) stop doing inference work while nobody is talking.
Source: [OpenAI API changelog](https://developers.openai.com/api/docs/changelog) · Added: 2026-11-22

### Google: tool retrieval for the Gemini Interactions API (preview) · 2026-11-19
Mark function or `mcp_server` tools with `defer_loading: true` and add a `{"type": "tool_search"}` tool: the model sees only each deferred tool's name and description and loads the full schema when it needs it, within the same request (`execution: "client"` lets your app run the lookup). Works with Gemini 3.6 and later, including Gemini 4. No separate fee: enabling it adds a small fixed block of input tokens, and each loaded schema is billed as input for the rest of the conversation.
**Why it matters:** Agents with large tool or MCP catalogues stop paying for every schema on every turn; it's the same deferred-loading pattern Anthropic and OpenAI already offer.
Source: [Google blog: Gemini API tool retrieval](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) · Added: 2026-11-21

### Google: logprobs requests to Gemini 4 now fail with 400 (user-reported) · 2026-11-20
Developers report that since about 02:00 UTC on 2026-11-20, requests asking for logprobs on `gemini-4-hydrogen`, `-argon`, `-carbon` and `-neon` return 400. There is no changelog entry, and the forum reply saying logprobs are unsupported is not from a confirmed Google account.
**Why it matters:** Confidence scoring and judge pipelines that read Gemini logprobs will break; the [Decisions API](../../models/news/README.md#-new-techniques) is Google's probability-returning alternative.
Source: [Google AI Developers Forum thread](https://discuss.ai.google.dev/t/logprobs-turned-off-without-notice-for-gemini-4-hydrogen-argon-carbon-and-neon/203009) (not a vendor announcement) · Added: 2026-11-21

### OpenAI: GPT-6.2 Responses API changes + background completion windows · 2026-11-17
- **GPT-6.2 migration:** tool calling with `gpt-6.2-astra` / `gpt-6.2-sol` requires the Responses API, reasoning effort `none` is rejected, and the handling of top-level `instructions` and of reasoning after prefix edits changes (caching details → [Context engineering](../../architecture/context-and-memory/README.md#-latest-evidence)).
- **Background completion windows** (public beta): on `v1/responses`, set `background: true`, `background_options.completion_window` to `"2h"` or `"8h"` and `service_tier: "default"`, without streaming. Collect results from the `response.completed` webhook or by polling. Supported on `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra` and `gpt-6-luna`. The window is a target, not a guarantee. (Discounts → [Inference & cost](../../models/cost-and-serving/README.md).)

**Why it matters:** Chat Completions tool-calling code won't carry over to GPT-6.2, and background windows are a simpler alternative to the Batch API for evals and backfills.
Sources: [OpenAI API changelog](https://developers.openai.com/api/docs/changelog) · [Migration guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra#gpt-6.2-astra-migration-quickstart) · [Background mode guide](https://developers.openai.com/api/docs/guides/background#use-discounted-completion-windows) · Added: 2026-11-20

### Anthropic: linked billing (beta) · 2026-11-17
With beta header `user-profiles-billing-2026-10-01`, a `billing_policy` field on `/v1/messages` and `/v1/chat/completions` decides who pays for a request: your app, or the end customer's own Claude organization. Customers can cap or unlink your app's spend in the Console. Only customers whose organization pays Anthropic directly for API usage can be linked.
**Why it matters:** B2B apps can pass inference cost through to customers instead of re-billing it.
Source: [Claude release notes](https://platform.claude.com/docs/en/release-notes/overview) · Added: 2026-11-20

### DeepSeek: built-in web search, URL reading and file input · 2026-11-13
For `deepseek-flash`, in the Messages, Responses and Chat Completions formats: a built-in `deepseek_web_search` tool that answers with citations (also with thinking on), a `deepseek_read_url` tool for links in user messages, and file input that parses PDFs, Office files and images into context. Standalone Search/Fetch, OCR, ASR and TTS APIs shipped at the same time.
**Why it matters:** DeepSeek now runs search and document handling server-side, like Anthropic and OpenAI. Billing for these changed on 2026-11-18 → [Inference & cost](../../models/cost-and-serving/README.md).
Sources: [DeepSeek API updates](https://api-docs.deepseek.com/updates) · [Web tools guide](https://api-docs.deepseek.com/guides/web_tools) · Added: 2026-11-20

### Anthropic: thinking-block prefix check now enforced · 2026-11-09
If you edit `system`, `tools` or an earlier message and then send back a thinking block from a later turn, the request now returns **400** for all accounts. The `prefix_mismatch_behavior` parameter chooses between the error and having the API drop the failing blocks; the response's `input_transformations` lists what was dropped or let through.
**Why it matters:** Agent loops that trim or rewrite history while preserving thinking can start failing. Decide which behaviour you want and set it explicitly.
Source: [Claude docs: preserved thinking, enforcement](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#enforcement) · Added: 2026-11-20

### Anthropic: computer use moves to `computer_toolset_20260801` · 2026-11-09
Requests that declare the older `computer_20251124` tool now return 400 on every platform except Amazon Bedrock. The docs include a migration section.
**Why it matters:** Computer-use integrations stop working until migrated. → [Voice & multimodal](../voice-and-multimodal/README.md)
Source: [Claude docs: migrate from computer_20251124](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124) · Added: 2026-11-20

Library check (PyPI, 2026-12-01): Instructor 1.18.0 (above) is still the latest; Outlines (1.3.3) and BAML (`baml-py` 0.226.3) have no new releases. Changelog check (2026-12-01): Anthropic's only new release notes (2026-11-30) are the Sonnet 4.5 retirement and Opus 4.8 fast-mode removal (in [LLM news](../../models/news/README.md)) and Enterprise Analytics and Compliance API additions for the new projects experience. No new API-feature entries from OpenAI (newest 2026-11-24), Google (Gemini API changelog newest 2026-10-30; blog posts above are newer), DeepSeek (2026-11-13) or Mistral (2026-10-30); xAI's release notes could not be checked today.

## 📚 Reference

<!-- older or background entries -->
