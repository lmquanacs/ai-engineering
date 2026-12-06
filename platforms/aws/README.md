# AWS for AI engineering

_Last updated: 2026-12-07_

> Everything on AWS that matters to AI engineers: Bedrock models, AgentCore (the agent runtime platform), Strands Agents, Kiro, AWS MCP servers, and how they connect to Spring, Python and TypeScript apps. **re:Invent 2026 ran 30 Nov – 4 Dec**; the launches that matter to developers are folded in below.

## ⚡ Action items & dates

| When | What | Do this |
|---|---|---|
| now (since 2026-12-01) | **re:Invent 2026 is over.** Gated or preview launches to request this quarter if you would use them: **Bedrock Gateway + smart routing** (gated), **IAM for agents / agent and workload identity** (preview), **AWS Greenlight** (preview), **Strands Box on AgentCore Runtime** (preview), **Claude Managed Agents on Bedrock** (preview, 14 Regions), **Kiro reviewer** (preview) | Request access only for what you would act on. Keynote replays and the full list: [AWS News Blog: re:Invent](https://aws.amazon.com/blogs/aws/category/events/reinvent/) · [Bedrock Gateway What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/) · [Managed Agents What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) |
| from 2026-12-01 (previews) | Earlier previews: **Bedrock stateful guardrails** (gated, us-east-1/us-west-2), **Kiro in AWS Quick + shared Kiro/Quick credit pool** (us-east-1, eu-central-1) | Request access only if you'd act on it this quarter: [guardrails (form linked from What's New)](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/) · [Kiro in Quick registration](https://pages.awscloud.com/Kiro-in-AWS-Quick-Preview.html) |
| now | Amazon Q Developer is being replaced by **Kiro**: new sign-ups blocked since 2026-05-15, end of support for plugins and subscriptions on **2027-04-30** | Plan the migration of IDE plugins and team subscriptions to Kiro. ([Enterprise DNA](https://enterprisedna.co/resources/news/aws-kiro-replaces-amazon-q-developer-spec-driven-2026)) |
| now | **AgentCore Runtime on x86:** set `cpuConfigurations` in `CreateAgentRuntime` (V2 only, 14 Regions). It defaults to ARM64 and cannot be changed with `UpdateAgentRuntime`, so decide before you create the runtime | Build images for the architecture you pick; images and code packages must match. ([release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)) |
| now (since 2026-11-12) | New **AgentCore runtimes default to the next-generation runtime (V2)** in 19 Regions; existing runtimes stay on V1 until you move them | Set `platformVersion` explicitly in your IaC: `V2` to migrate an existing runtime on update, `V1` to keep a new one on the old platform. ([What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/)) |
| **2027-05-23** | **Claude Opus 4.5 on Bedrock** (`anthropic.claude-opus-4-5-20251101-v1:0`, all commercial Regions) reaches end of life. It has been Legacy since 2026-11-23, with public extended access from 2027-02-23. Anthropic's own API retires it earlier, on 2027-01-22 | Move to Opus 5.5. Bedrock users get four months more than the Anthropic API. ([legacy models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html)) |
| **2027-04-08** | **Claude Sonnet 4.5 on Bedrock** (`anthropic.claude-sonnet-4-5-20250929-v1:0` and its `us.`/`eu.`/`au.`/`jp.`/`global.` profiles) reaches end of life; Legacy since 2026-10-08, public extended access from 2027-01-08 (GovCloud: 2027-04-27). Anthropic's own API retires it on 2026-11-30, but Bedrock calls keep working until then | Move to Sonnet 5.5 at your own pace; after end of life calls fail with `ResourceNotFoundException`. ([legacy models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html)) |
| Ergo Turbo mode: limited preview, pricing to be announced | **Amazon Ergo Turbo** (about 2,200 output tokens/s, AWS-reported) | Ask your account team only if latency is your bottleneck. ([AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)) |
| if adopting the managed AWS MCP Server | Overlapping tools with `aws-api-mcp-server` and `aws-knowledge-mcp-server` | Remove those two from your MCP config, because duplicate tool names confuse agents. ([dev.to guide](https://dev.to/jangwook_kim_e31e7291ad98/aws-mcp-server-ga-secure-aws-api-access-for-ai-agents-2bia)) |

---

## 🧠 Amazon Bedrock: models

### Amazon Ergo (open weights) on Bedrock · 2026-12-01 🆕
Amazon's own open-weight model for software engineering and agentic work, generally available on Bedrock through `bedrock-runtime` only (no in-Region). IDs: `amazon.ergo-1.0`, `us.amazon.ergo-1.0`, `global.amazon.ergo-1.0`. It has a 1M context, 128K max output, text in and out, and a May 2026 knowledge cutoff. Per 1M tokens, Global is $1 input, $3 output, $0.03 cache read and $1.25 cache write; the US profile is $1.10 / $3.30; Flex and Batch cost the same as Standard. It supports Responses, Chat Completions, Converse and InvokeModel, tool use, structured outputs, caching, Guardrails and batch, but not Knowledge Bases or intelligent prompt routing. AWS says it runs at over 400 output tokens/s on Trainium 3 (self-reported). The weights can be fine-tuned and hosted on SageMaker. Kiro and the AgentCore harness also offer it. A Turbo mode is in limited preview.
**Why it matters:** a cheap agentic-coding model inside your Bedrock IAM and billing, and a router or sub-agent candidate. I could not confirm the weights' license; read it before you ship a derivative.
Sources: [Model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) · [What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) · [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) · Added: 2026-12-07

### Claude Managed Agents for Amazon Bedrock (preview) · 2026-12-01 🆕
Anthropic's managed agent service, run by AWS inside your account: agents plan, write and run code and call tools over long tasks. You use the Bedrock console or the Anthropic SDK. Agent tools and code run in your AWS account, access follows IAM, and CloudTrail and CloudWatch audit it. No extra charge beyond Claude model and AWS resource usage. It is in 14 Regions (the What's New page does not list them).
**Why it matters:** an alternative to hosting your own Claude agent loop on AgentCore. Preview, so wait for the docs' Region list before you plan around it.
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) · Added: 2026-12-07

### Bedrock Gateway and smart routing (gated preview) · 2026-12-01 🆕
A governance layer in front of model calls: sign-in through IAM or an IdP such as Okta or Microsoft Entra ID, budgets per user or group, and cost views by model, provider, token type and identity. Smart routing picks a model per request within supported Anthropic or OpenAI families and can run in shadow mode first. The keynote post also lists **AWS Greenlight** (preview), which enforces deterministic automated-reasoning rules on agent actions, and **AWS IAM for agents**, which gives each agent its own identity. Regions, prices and access steps were not published in the posts I could read.
**Why it matters:** per-team spend caps for LLM traffic without running LiteLLM yourself. Try shadow mode before you let the router change production models.
Source: [AWS News Blog: AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) · [What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/) · Added: 2026-12-07

### GLM 5.4 and OpenAI Daybreak security models on Bedrock · 2026-12-01 → 12-04 🆕
**GLM 5.4** (Z.ai) became generally available on 2026-12-04 through US and Global cross-Region profiles, with 1M context and 128K output. **Daybreak Red** (GPT-6 Cyber) and **Daybreak Blue** (GPT-6 Sol and Luna) arrived on 2026-12-01 for authorized security work; you need OpenAI's Daybreak approval and then access through your AWS account team. Model IDs and prices were not on either page, so read the Bedrock model cards.
**Why it matters:** GLM 5.4 is another open-weight option behind Bedrock IAM; Daybreak is for vetted vulnerability-research and patch-validation teams only.
Sources: [GLM 5.4](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/) · [Daybreak](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/) · Added: 2026-12-07

### Bedrock Guardrails stateful guardrails (gated preview) · 2026-11-29 🆕
Guardrail checks that see the conversation, not just the last message: your app passes the system prompt and earlier turns to the `InvokeGuardrailChecks` API, and the service picks the context that matters. Two checks are in the preview. A **stateful prompt-attack** check catches attacks split across turns or hidden in tool results, and should flag fewer benign instructions that only look like attacks. A **security threat** check reviews prompts and agent tool calls for known-malicious domains and IPs, commands that expose credentials or escalate privileges, and tool calls that conflict with a security principle given the session so far. Call it before a tool runs, then block, ask the user or log. Allow-listed customers only, in us-east-1 and us-west-2. No pricing was announced.
**Why it matters:** single-message guardrails miss multi-turn and tool-result prompt injection, which is the main way coding and browsing agents get hijacked. This is a pre-tool-call policy hook you don't have to build. Patterns: [AI security](../../architecture/security/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/) · Added: 2026-12-01

### Bedrock Trusted Access API (GA) + Anthropic Enterprise Frontier Safeguards / Enterprise Data Controls (preview) · 2026-11-23
A new API lists the model-provider programs your account can join and their status (`aws bedrock list-trusted-access-programs`); "eligible" means you can enroll, "requestable" means you need approval first. The first two programs are in public preview for customers already on Anthropic's EFS zero data retention. **Enterprise Frontier Safeguards** keeps retained prompts and responses in your own S3 bucket, encrypted with your KMS key. **Enterprise Data Controls** keeps them in Amazon-managed storage instead. Both turn ZDR off for the accounts or projects you enroll, set the retention mode to `aws_review`, and raise flagged content as review cases. Under EFS, these arrive as files in `review-cases/`, and you must answer within 7 days. Covered models are Claude Fable 5–5.2 and Mythos 5–5.2, plus Opus 5.5 and Sonnet 5.5 used through the Cyber Verification Program, called through `bedrock-runtime` on US, EU or Global CRIS profiles. You need a key and bucket in every Region you call from. AWS and Anthropic charge nothing extra beyond S3 and KMS.
**Why it matters:** This is how Fable and Mythos stay usable for teams that can't let a vendor keep their data. It is also a new outage path: Bedrock stops serving covered models 24 hours after it loses access to your key or bucket, so monitor both. Preview only: no console yet, no condition keys to enforce it with SCPs, and test traffic only. The Claude API side is covered in [LLM APIs](../../build/llm-apis/README.md).
Sources: [AWS ML blog](https://aws.amazon.com/blogs/machine-learning/introducing-the-amazon-bedrock-trusted-access-api-with-anthropics-enterprise-frontier-safeguards-and-enterprise-data-controls/) · [Bedrock user guide: EFS and EDC](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html) · Added: 2026-11-25

### OpenAI GPT-6.2 Astra and GPT-6.2 Sol on Bedrock · 2026-11-17
AWS made both models generally available on Bedrock. Astra is the frontier reasoning model and has an Ultrafast mode for latency-sensitive calls. Sol targets recurring coding and agentic work where speed and cost per task matter. The model cards give the details:

| | Astra | Sol |
|---|---|---|
| `bedrock-mantle` (in-Region, us-east-1 only) | `openai.gpt-6.2-astra` | `openai.gpt-6.2-sol` |
| `bedrock-runtime` Geo profile | `us.openai.gpt-6.2-astra` | `us.openai.gpt-6.2-sol` |
| `bedrock-runtime` Global profile | `global.openai.gpt-6.2-astra` | `global.openai.gpt-6.2-sol` |
| Global price ≤272K context (in / cached / out per 1M) | $8 / $0.40 / $40 | $2 / $0.10 / $10 |
| Geo / in-Region price ≤272K context | $8.80 / $0.44 / $44 | $2.20 / $0.11 / $11 |
| Service tiers | Standard, Ultrafast (`service_tier: "ultrafast"`) | Standard |

Both have a 1.05M context and 128K output. `bedrock-runtime` has no in-Region option; Geo sources are us-east-1/2, us-west-1/2, ca-central-1 and ca-west-1. Converse on `bedrock-runtime` rejects `document` blocks, so use `input_file` with the Responses API. Output tokens count 10× against quota.
**Why it matters:** You can run OpenAI's newest models behind your existing Bedrock IAM, logging and billing. Re-run your evals before you switch any GPT-6 workloads.
Sources: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/openai-gpt-6-2-astra-sol-amazon-bedrock/) · [Model card: GPT-6.2 Astra](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-astra.html) · [Model card: GPT-6.2 Sol](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-sol.html) · Added: 2026-11-19 · Updated: 2026-11-20

---

## 🤖 Amazon Bedrock AgentCore: the agent platform

A managed platform for running agents in production: **Runtime** (serverless agent hosting), **Gateway** (tools, MCP and model routing), **Memory**, **Identity**, **Policy**, **Evaluations**, **Observability** and the **Agent Registry**. It is framework-agnostic and runs Strands, LangGraph, CrewAI, Spring AI and others.

| Date | What shipped | Why it matters |
|---|---|---|
| 2026-11-29 | **Harness connections (public preview):** a console flow where an admin sets up an external tool once and approves which actions agents may take; developers then attach it to an AgentCore harness with no credentials or Gateway resources to manage. Covers an AWS-maintained connector catalog (GitHub, Atlassian, Stripe, PagerDuty, Linear, Zapier and others) and any compatible public MCP endpoint. AgentCore enforces the approved tool set on every call. Private VPC targets still need Gateway | Fastest way to give harness agents SaaS tools with admin-approved scopes ([What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/)) |
| 2026-12-01 → 12-04 | **Identity and governance:** **agent and workload identity** (preview) gives a Runtime or Gateway its own identity on AWS calls (condition keys `aws:OriginIdentity/Subject` and `/Issuer`; CloudTrail `userIdentity.onBehalfOf`; Gateway can use a JWT-SVID for targets). **Policy** adds third-party guardrails (Check Point, Netskope, Prompt Security, Rubrik, Zscaler; fail closed) and stream effects `interruptOutput`, `redactOutput`, `redactInput` (GA), plus matching on agent identity in Cedar (preview). **Agent Registry:** `QuarantineRegisteredWorkload` stops a runtime's sessions, account-scoped auto-detection, EKS Deployments (label `agent-registry.amazonaws.com/workload-type`), entitlement-based discovery and fleet cost view (previews) | Per-agent least privilege and a kill switch for rogue agents ([release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)) |
| 2026-12-01 | **Runtime: Strands Box (preview):** runs a Strands agent in a sandbox inside its session that denies outbound requests you have not allowed; create with the CLI template `agent-python-strands-box-container`, add `--containment private-vpc` for no internet path. Also: **AgentCore SDK for Rust** (GA, crate `bedrock-agentcore`); **harness supports Amazon Ergo** (`us.amazon.ergo-1.0` or `global.amazon.ergo-1.0`) | Egress-controlled agents without your own proxy; Rust agents on Runtime ([Strands Box What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/) · [Ergo harness](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)) |
| 2026-11 (confirmed 2026-12-07) | **Runtime x86:** `cpuConfigurations` in `CreateAgentRuntime` selects x86_64 on V2 in 14 Regions; ARM64 stays the default, the choice is fixed after creation, and images must match. **Payments agentic commerce:** accept payments through Amazon Pay, Stripe or PayPal into your own provider account; a payment intent tracks each purchase; buyers approve merchant, items and total in a hosted widget (`@aws/buyer-approval-sdk-agentcore-payments`); modes `INSTANT`, `FUTURE`, and `SETUP` (Stripe only); USD and EUR; sandboxes per provider. **Gateway:** default tool-call limit raised from 200 to 2,000 TPS per gateway and account | The two items the 12-01 digest flagged are now documented. The old "keep arm64" advice no longer applies if you need x86 dependencies ([release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)) |
| Nov 2026 (in the window) | **Agent Registry search types:** `searchType` takes `KEYWORD`, `SEMANTIC` or `HYBRID` (default); keyword search pages up to 1,000 results with `nextToken`. The Runtime identity service-linked policy now scopes the `GetWorkloadAccessToken*` actions to all resources | Use `KEYWORD` for exact tool or agent names, where semantic search can miss ([release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)) |
| 2026-11-23 | **Runtime Instances in AWS GovCloud (US-West):** instances, volumes and session data stay in GovCloud | Agents on EC2-backed sessions for regulated US workloads |
| 2026-11-20 | **Gateway streaming response interceptors:** set `responseInterceptionMode: STREAM` and your interceptor Lambda gets each batch of SSE or event-stream events (batch size via `responseStreamingConfiguration.maxEventsPerInvocation`) to redact, change or drop | PII filtering on model output without losing streaming |
| 2026-11-20 | **Runtime Instances on EC2 G7** (`g7.2xlarge`–`g7.48xlarge`, NVIDIA RTX PRO 4500 Blackwell): add them to the capacity provider's allowed types; drivers are installed, sessions up to 14 days; 8 Regions incl. ap-southeast-2 | A GPU per agent session for vision models or rendering |
| 2026-11-20 | **Agent Registry:** verify a domain and publish agents and tools for discovery by any AWS-authenticated user (no extra charge for now); new WebBotAuth record type that works with WAF Bot Control | Check who owns an agent before yours connects to it |
| 2026-11-21 | **Web Search:** Spanish, French, German, Italian, Japanese and non-US English, plus an optional `country` field (ISO 3166-1 alpha-2) to bias sources; AgentCore in 6 Regions incl. Sydney, Bedrock in US Regions | Local sources for non-US users with no code change |
| 2026-11-19 | **Runtime Instances:** nested virtualization (KVM) lets agents run their own VMs, such as an Android emulator, inside a session; a separate opt-in lets agents on Instances run with elevated privileges (off by default; read the security considerations first) | Mobile-app testing and VM-based sandboxes inside managed agent sessions |
| 2026-11-19 | **Agentic payments:** agents can find and buy selected AWS Marketplace products and pay per request in USD over x402 through AgentCore payments, billed to the AWS account; discovery via the Gateway Marketplace connector (`connectorId: "aws-marketplace"`) | Agents can buy paid tools and data under spending limits; set limits and approved sellers before enabling |
| Nov 2026 | **Governance:** Organizations resource control policies cover AgentCore; Gateway `bedrock-agentcore:InboundJwtClaim/*` condition keys filter `InvokeGateway` by `iss`, `sub`, `aud`, `scope`, `client_id`. **Runtime V2:** `s3BucketMount` mounts your S3 bucket (use `{runtimeSessionId}` in the prefix for per-session folders). **Agent Registry:** stores skill packages (`.zip` with `SKILL.md`), synced from S3 or GitHub, with keyword, semantic or hybrid search | Org-wide limits, per-caller JWT rules and versioned shared skills |
| 2026-11-17 | **Memory:** automatic **full session summaries** for every memory using the summary strategy (existing sessions included), stored as long-term records you can filter by type; short-term event retention up to **10 years** (was 1 year) | Long-lived assistants keep history without your own archive store |
| Nov 2026 | **Evaluations:** managed dataset-evaluation batch jobs and Insights via the `Builtin.FailureAnalysis` evaluator (enable the Insight Store first). **Gateway:** `domainOverride` for JWT gateways behind a proxy. **Identity:** OAuth 2.0 discovery URLs for non-OIDC authorization servers (2026-11-13) | Batch regression evals and failure clustering without your own pipeline |
| Nov 2026 | **Web search:** the first 5,000 queries per month are free for each account, shared across an organization (not GovCloud). A new `InvokeWebSearch` API lets apps search without a gateway, in six Regions | Cheap grounding for agents with no third-party search key |
| Nov 2026 | **Harness:** IAM authentication to remote MCP servers. Managed defaults now run on the Strands Harness (recommended model: Claude Opus 5 in commercial Regions, plus summarization, prompt caching and built-in tools) | Call IAM-protected MCP servers without separate credentials. Explicit settings still override the defaults |
| Nov 2026 | **Runtime:** MCP protocol version 2026-07-28, with HTTP status codes aligned to the spec. V2 also gets 10 GB container images (up from 2 GB), a build warmup hook (`hooksConfiguration`) and more Regions | Implement `GET /ping` on MCP servers for reliable health checks |
| 2026-11-12 | **Runtime V2 becomes the default for new runtimes** (existing ones stay on V1 until you set `platformVersion` to V2). Sessions scale to 8 vCPU/32 GB; AWS reports P75 starts under 2 s on a 2 GB image, versus 29.7 s before *(self-reported)*. Also adds committed-baseline billing and dynamic filesystem mounts | Faster cold starts and predictable cost for long-running agents, but check IaC that assumed V1 |
| Nov 2026 | **Gateway Web Answer connector** (GA in us-east-1): cited web answers as a built-in tool | Web search without bringing your own search API |
| Nov 2026 | Runtime: higher concurrent-connection limit for V2; new `OverheadLatency` CloudWatch metric | Separates platform latency from your agent's latency |
| Oct 2026 | **AgentCore CLI 1.0 GA**: faster start-up, consistent commands | Scriptable deploys and CI |
| Oct 2026 | **Gateway model fallback** + Bedrock `InvokeModel` wire format on `/inference` | Agents keep working when a model is throttled |
| 2026-09-18 | **Runtime V2:** snapshot-based starts, memory reclamation | Faster cold starts |
| Sep 2026 | Evaluations support **TypeScript** frameworks as well as Python | Eval TS agents natively |
| Aug 2026 | **Amazon Agent Registry GA** (auto-detection, CMK encryption) | A catalogue of every agent in the organisation |

Sources: [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html) · [What's New: Instances in GovCloud](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-instances-govcloud) · [What's New: Marketplace agentic payments](https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/) · [What's New: Memory full session summaries](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-bedrock-agentcore-memory-full-session-summaries/) · [What's New: 10-year retention](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-bedrock-agentcore-memory-10-year-retention/) · [What's New: OAuth 2.0 discovery](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-agentcore-oauth2-discovery/) · [What's New: next-generation runtime is the default](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/) · [AWS blog: AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) · [Unite.AI on Runtime V2 expansion](https://www.unite.ai/?p=516062) · [AWS ML blog, October recap](https://aws.amazon.com/blogs/machine-learning/icymi-what-landed-for-ai-builders-in-october-2026/) · Added: 2026-11-18

**JVM note:** Spring AI has an **AgentCore SDK** for deploying Spring AI agents to AgentCore Runtime (1.0 in April 2026). ([This Week in Spring, 28 Apr 2026](https://spring.io/blog/2026/04/28/this-week-in-spring-april-28-2026))

---

## 🧵 Strands Agents (AWS's open-source agent SDK)

### Strands Decider v2 + Box CLI · 2026-11-23
**Decider v2** is a family of five open "decision models" (Apache-2.0, fine-tuned from Gemma 4 E2B, E4B, 12B, 26B-A4B and 31B) that pick one of a fixed set of answers in a single forward pass and return calibrated confidence: which model or tool to use, whether tool arguments look right, whether an answer is grounded, which team owns a ticket. They are not for free-text generation. Strands reports the 31B averaging 82.1 on six text benchmarks (v1 26B-A4B: 70.0), and a Haiku 5.5 → Sonnet 5.5 router solving 94% as many tasks as Sonnet alone at 44% of the cost *(self-reported)*. Weights are under `StrandsAgents` on Hugging Face (e.g. `StrandsAgents/strands-decider-E4B-gemma4-v2-2611`); the Harness SDK exposes them as decision models. Also launched: the **Strands Box CLI**, which sandboxes Claude Code, Codex or Kiro CLI under Dogwood policies (see [Agent infrastructure](../../architecture/agent-infrastructure/README.md)).
```bash
pip install strands-decider
strands-decider serve StrandsAgents/strands-decider-E4B-gemma4-v2-2611 --port 8000   # POST /v1/systemone
```
**Why it matters:** Cheap, self-hostable routing and guard checks inside an agent loop, instead of asking a frontier model to choose. Validate the router's cost/quality trade-off on your own traffic.
Sources: [Strands blog: Decider v2](https://strandsagents.com/blog/introducing-strands-decider-v2/) · [SiliconANGLE](https://siliconangle.com/2026/11/23/aws-is-making-ai-agents-more-decisive-and-secure-with-its-latest-strands-updates/) · Added: 2026-11-24

### Strands Harness SDK + Strands harness
A model-driven agent SDK for **Python and TypeScript** (Apache-2.0), now described as an "agent harness" with behavioural middleware and sandboxed execution. **Strands harness** (released 2026-09-21) is a ready-made, general-purpose agent built on the SDK. Latest versions checked on PyPI and npm on 2026-12-07: `strands-agents` 1.69.0 (2026-12-03), `@strands-agents/sdk` 1.28.0 (2026-12-03), `strands-harness` 0.7.0 (2026-12-03) and `strands-decider` 0.4.0 (2026-11-20). I did not read release notes for these; the previous harness release (0.6.0) required `strands-agents[otel]>=1.67.0`. **Strands Box** now also runs on AgentCore Runtime (preview, see the table above).
```bash
pip install strands-agents strands-agents-tools   # SDK
pip install strands-harness                       # assembled agent
npm install @strands-agents/sdk                   # TypeScript
```
**Why it matters:** It is the shortest path to agents on Bedrock and AgentCore, but it is model-agnostic and runs anywhere.
Sources: [Developers Digest (verified install commands)](https://www.developersdigest.tech/agent-frameworks/strands-agents) · [Carly: what is Strands](https://www.usecarly.com/blog/strands-agents/) · [PyPI](https://pypi.org/project/strands-agents/) · Added: 2026-11-18

---

## 🛠️ Kiro (AWS's agentic IDE, replacing Q Developer)

### Kiro reviewer (preview), Amazon Ergo, memory sync and MCP install hardening · 2026-12-01 → 12-04 🆕
**Kiro reviewer** (IDE 1.6.8, extension setting `kiroExtension.codeReview.enabled`, CLI 3.8.1 via `/review` after enabling it under `/settings features`) reviews changes before a pull request, in modes "only when asked", "all pull requests" or "fix until clean". Limits: 50 files, 8,000 changed lines, 200 KB diff, 10 new reviews a day; configure with `REVIEW.md` and `REVIEW_RULES.yaml`. It uses Claude Sonnet 5.5 in preview. **Amazon Ergo** is in preview for paid and Enterprise users at a 1.2x credit multiplier, 1M context, US-only inference. IDE 1.6.2 (2026-11-30) syncs memories across devices, which admins on IAM Identity Center profiles must allow first. IDE 1.6.32 (12-02) and 1.6.42 (12-04) harden Workspace Trust, cloud sessions (Kiro HTTPS addresses only) and MCP install links.
**Why it matters:** update the IDE for the MCP install-link and Workspace Trust fixes. Check the reviewer's daily cap before you rely on it in team workflows.
Sources: [Kiro changelog](https://kiro.dev/changelog/) · Added: 2026-12-07

### Kiro inside AWS Quick, with one shared credit pool (preview) · 2026-11-30 🆕
You can plan work in the Quick desktop app and start Kiro sessions on your own computer from there, with the context carried over. Quick can turn research into a task brief, run several Kiro sessions in parallel and let you steer each one. When Kiro asks a question, Quick drafts an answer, but Kiro still asks for approval before any action its permission settings don't allow. Kiro credit pooling now covers Quick too: each $20-a-month Kiro seat adds 500 credits a month to a pool shared across an AWS account and Region. Admins set limits in the Kiro console, and a Quick dashboard shows usage for both products. The preview is in us-east-1 and eu-central-1, for new Quick customers on IAM Identity Center and existing Kiro credit-pooling customers.
**Why it matters:** non-developers can now spend the same pool as your engineers. Set per-user `credit_pool.usage_limit` values (see the 11-25 entry below) before you enable it.
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/) · Added: 2026-12-01

### Kiro Enterprise: GPT 6.2 Astra preview and credit-pool limits · 2026-11-25
GPT 6.2 Astra is starting to roll out in preview to Kiro Enterprise organisations, with limited access. It has a 1M context window, runs inference in the US only, and costs a 7.2× credit multiplier, rising to 14.4× for requests over 272K tokens. Admins enable it through model governance. Separately, admins can now cap pooled credits per user per billing cycle with `credit_pool.usage_limit` in Controls, set on the profile (default), a group or a user. A user's own limit wins, then the highest group limit, then the profile's. An account-wide overage switch sits in the same Controls. Enterprise Management is in preview in `us-east-1` and `eu-central-1`. Kiro is also now in scope for AWS SOC reports.
**Why it matters:** one long Astra session can burn a large share of a team's pool, so set limits before you turn the model on.
Sources: [GPT 6.2 Astra for Enterprise](https://kiro.dev/changelog/models/gpt-6-2-astra-for-enterprise/) · [Credit pooling limits and overages](https://kiro.dev/changelog/general/enterprise-management-credit-pooling-controls/) · [SOC scope](https://kiro.dev/changelog/general/kiro-is-now-in-scope-for-aws-soc-reports/) · Added: 2026-11-27

### Kiro CLI 3.6.0: SubagentStop hook and guided compaction · 2026-11-24
In V3 sessions, a new **SubagentStop** hook runs when a dispatched subagent finishes and can send it one more instruction before its result goes back. Hook output over 3,000 characters is saved to a file, and the agent gets the start of the output plus the file path. `/compact <instructions>` shapes a single compaction, for example telling it to keep migration decisions. The release also adds conversation recaps, notification controls, managed V2 controls and an all-users Windows installer.
**Why it matters:** A SubagentStop hook can make each subagent run its checks (tests, lint) before it reports back, instead of relying on the parent agent to remember.
Sources: [Kiro CLI 3.6 changelog](https://kiro.dev/changelog/cli/3-6/) · [Hook types](https://kiro.dev/docs/hooks/types/#subagent-stop-cli-v3-only) · Added: 2026-11-25

### Kiro cloud sessions can reach your VPC; Kiro for VS Code · 2026-11-19 → 11-20
Admins can connect Kiro cloud sessions to private resources in an Amazon VPC (Enterprise plan with IAM Identity Center profiles in `us-east-1`; the profile must use Controls). Also new: IDE 1.5.11 with Remote SSH and Dev Containers, and Kiro for VS Code 1.5.0 (details in [Coding agents](../../build/coding-agents/README.md)).
**Why it matters:** Cloud agents can work against private databases and services without exposing them publicly.
**Update 2026-11-29:** GPT 6 Luna is now rolling out to Kiro Enterprise in preview. It has a 1M-token context window and a 0.2× credit multiplier, rising to 0.4× for requests over 272K tokens. Inference runs in the US only, and access is limited. It is the cheaper option to point credit-pool users at ([Kiro changelog](https://kiro.dev/changelog/models/gpt-6-luna-for-enterprise/), 2026-11-27).
Source: [Kiro changelog](https://kiro.dev/changelog/) · Added: 2026-11-21

## 🖥️ Self-hosted models on AWS

### SageMaker AI optimizer: an agent that evaluates, tunes and monitors models against your criteria · 2026-11-29 🆕
An agent turns your use case into evaluation criteria, then ranks candidate models (including the one you run now) on a leaderboard by quality, latency and cost. If one passes, you deploy it, and SageMaker scores a sample of live traffic and alerts you when quality drops. If none passes, the agent lists optimization options and identifies the cheapest: prompt optimization, hyperparameter tuning, SFT, RFT or DPO. It then runs the ones you pick until a model meets the bar. It works in SageMaker Studio or from a coding agent such as Claude, Codex or Kiro. Available in us-east-1 and us-west-2. The announcement doesn't say whether it's preview or GA, and gives no pricing.
**Why it matters:** this links the "is a smaller or fine-tuned model good enough?" loop end to end, with production drift alerts included. Check the cost of the training runs it proposes before you approve them. Methods: [Fine-tuning](../../models/fine-tuning/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-ai-optimizer-agent-guided/) · [Walkthrough](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-ai-optimizer-walkthrough.html) · Added: 2026-12-01

### OpenSearch Service: trillion-scale vector search in one domain · 2026-11-29 🆕
OpenSearch 3.9+ on OI2 instances combines tiered storage (hot data stays hot, the rest stays searchable and writable on cheaper storage), `half_float` vectors at half the size of fp32, writable warm nodes that address 5× their local cache, 1-bit codes with rescoring, memory-optimized search and GPU-accelerated index builds. AWS claims P90 under 25 ms on hot data with recall above 90%, and over 40× lower cost per vector than default settings *(self-reported)*. 12 Regions, including Sydney. No absolute prices were given.
**Why it matters:** very large RAG corpora no longer force a dedicated vector database or all-in-RAM indexes. Benchmark recall on your own data before you turn on 1-bit codes. Compare with S3 Vectors below and [RAG & retrieval](../../architecture/rag-and-retrieval/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/) · [Multi-tier storage docs](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/multi-tier-storage.html) · Added: 2026-12-01

### S3 Files and EFS mounts from agents outside your VPC · 2026-11-29 🆕
Agents on AgentCore Runtime or Lambda MicroVMs can now mount S3 Files (and EFS) file systems without VPC configuration, so they work with S3 data as ordinary files. Off-VPC access is off by default; you enable it for specific IAM roles and users, and only those can mount. The agent must run in the file system's Region. All Regions with S3 Files and EFS, at no extra charge.
**Why it matters:** this removes the VPC plumbing that made a shared workspace for serverless agents awkward. Limit it to the agent's role, not broad principals. Sandboxes: [Agent infrastructure](../../architecture/agent-infrastructure/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/) · Added: 2026-12-01

### AWS IAM Credential Broker (public preview): third-party tokens for agents off AgentCore · 2026-11-29 🆕
A broker that fetches, refreshes and stores the OAuth tokens and API keys an agent or workload needs for systems outside AWS. The caller authenticates with its IAM role over SigV4 and gets back the third-party credential, so it never holds the client secret. `GetApiKey` returns static keys. `GetOAuthToken` supports client-credentials (M2M), authorization-code (3LO, user consent) and token-exchange (on-behalf-of) grants, with provider templates for common vendors. User-delegated flows need the user's identity on the IAM session through trusted identity propagation. AWS says AgentCore agents should keep using AgentCore Identity; this is for Lambda, ECS, EKS and EC2. Regions and pricing aren't in the docs yet.
**Why it matters:** it replaces home-grown token vaults and refresh code for agents and MCP clients you run on plain AWS compute. Patterns: [AI security](../../architecture/security/README.md).
Source: [IAM user guide: Credential Broker](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html) · [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/) · Added: 2026-12-01

### Amazon Neptune Graph Sessions GA: a small graph per agent or conversation that scales to zero · 2026-11-27
Graph Sessions is a new compute mode for Neptune Analytics. Each agent, user or task can get its own graph without the 16 m-NCU minimum of a provisioned graph. Graphs start at 4 or 8 s-NCU, can use up to twice that in memory, and are billed for the memory they use. After 15 minutes idle a graph scales to zero, then resumes in seconds with its data. You query it with openCypher and create it from the console, CLI or SDKs.
**Why it matters:** per-session GraphRAG or graph-shaped agent memory becomes cheap enough to keep between conversations, with no reload. The announcement gives no prices or Regions, so check the pricing page before you design around it. See also [RAG & retrieval](../../architecture/rag-and-retrieval/README.md) and [Context & memory](../../architecture/context-and-memory/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available) · Added: 2026-11-29

### Lambda durable functions can drive Lambda MicroVMs (developer preview) · 2026-11-25
A new extension to the AWS Durable Execution SDK (TypeScript and Python) adds durable operations that run tasks in Lambda MicroVMs, one per task or as a session where tasks share files and memory. The durable function owns the MicroVM lifecycle: it checkpoints each task, retries failures, refreshes MicroVM tokens and can run several MicroVMs in parallel, triggered from SQS or EventBridge. An optional worker library inside your MicroVM image receives tasks and reports results. AWS says not to use the preview in production.
**Why it matters:** it is a serverless way to run agent-generated or untrusted code in VM-isolated sandboxes, with workflows that can last up to a year. Compare it with the sandboxes in [Agent infrastructure](../../architecture/agent-infrastructure/README.md) before you build your own orchestration.
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-microvm/) · Added: 2026-11-27

### Amazon Transcribe Turbo (preview): semantic turn-taking and per-turn hints for voice agents · 2026-11-25
A new speech-to-text model. Streaming is in preview in us-east-2 for English, Portuguese, French, Italian, German and Spanish; English batch is GA in most Regions. For voice agents, `EndOfTurnDetection` decides a caller has finished from their words and prosody rather than silence alone, and a `ConfigureEvent` can send hints before each turn (menu options, expected names, the entity type you expect). Both are English-only at launch and cost nothing extra. AWS reports about 14% lower word error rate in English, about 615 ms end-of-turn response with a 5% interruption rate, and menu routing up from 87% to 97% with hints *(self-reported)*.
**Why it matters:** cutting callers off mid-sentence is the most common voice-agent complaint, and this fixes it at the speech-to-text layer without changing your agent. More voice tooling: [Voice & multimodal](../../build/voice-and-multimodal/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/) · Added: 2026-11-27

---

## 🔌 AWS MCP servers

| Option | What it is | Use when |
|---|---|---|
| **AWS MCP Server (managed)**, GA 2026-05-06 | A remote MCP server giving agents authenticated access to AWS APIs through a few tools. Auth is IAM + SigV4 through a local proxy (`pip install awslabs-mcp-proxy`). IAM condition keys tell MCP-initiated calls apart from human ones. | The default for general AWS work from Claude Code, Codex, Cursor or Kiro |
| **[awslabs/mcp](https://github.com/awslabs/mcp)** (open source, 45–60+ servers) | Focused servers for CloudWatch, IAM, EKS, CDK, Bedrock Knowledge Bases, Cost Explorer and more | You need a specialised capability, such as CloudWatch anomaly analysis |
| **Agent Toolkit for AWS** | AWS skills and plugins for coding agents | Teaching agents AWS best practices |

```bash
uvx awslabs.cloudwatch-mcp-server@latest
uvx awslabs.iam-mcp-server@latest
```
**Guardrail:** give the MCP role read-only IAM permissions first, and use the MCP condition keys to block mutating calls that an agent starts.
Sources: [MCP Directory: AWS MCP Server guide](https://mcp.directory/blog/aws-mcp-server-complete-guide-2026) · [dev.to: CloudWatch + IAM via MCP](https://dev.to/jangwook_kim_e31e7291ad98/aws-mcp-server-ga-practical-guide-connecting-cloudwatch-iam-to-your-ai-coding-agent-3d79) · [Developers Digest](https://www.developersdigest.tech/mcp-servers/aws-mcp-server) · Added: 2026-11-18

### AWS WAF AI Security: find and guard LLM, MCP and A2A endpoints · 2026-11-23
Two pieces (missed earlier). The API Gateway **API Portal** finds AI endpoints across your AWS Organization from traffic logs and service configuration, including undocumented public MCP servers, with no agents or log forwarding; it covers endpoints behind API Gateway, Application Load Balancers and CloudFront. The new **AWS WAF AI Security** managed rule group blocks malformed MCP and A2A messages. With content inspection turned on, it calls the Bedrock Guardrails `InvokeGuardrailsCheck` API to check requests for prompt injection, jailbreaks and harmful content, and responses for sensitive data. AI Security runs in us-east-1, us-east-2, us-west-2, London, Stockholm, Tokyo and Sydney; the API Portal is in 32 Regions. WAF fees apply, and Bedrock bills the inspection calls separately.
**Why it matters:** A quick way to find shadow MCP servers your teams exposed and put a protocol-aware filter in front of them without writing rules. Guardrails calls on every request add cost and latency, so measure both before you turn on content inspection everywhere. Patterns: [AI security](../../architecture/security/README.md).
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/) · Added: 2026-11-26

**Security:** `awslabs.document-loader-mcp-server` 1.0.10–1.0.20 has a path traversal when `DOCUMENT_BASE_DIR` is unset (CVE-2026-130901); upgrade to 1.0.21 or later. ([AWS bulletin 2026-195](https://aws.amazon.com/security/security-bulletins/2026-195-aws/))

---

## 📦 Reference (older entries)

### Bedrock Guardrails: contextual grounding checks, Standard tier · Oct 2026
Checks that answers stay faithful to their retrieved sources. The new Standard tier costs the same as Classic.
Source: [AWS ML blog: what landed in October 2026](https://aws.amazon.com/blogs/machine-learning/icymi-what-landed-for-ai-builders-in-october-2026/) · Added: 2026-11-18

### Claude Fable 5.2 on Bedrock · 2026-11-09
Available through **US Geo and Global cross-region inference profiles**; the Global profile ID is `global.anthropic.claude-fable-5-2`. The `bedrock-runtime` endpoint supports server-side compaction (betas `compact-2026-09-04`, `compact-2026-01-12`). Classmethod reports Global pricing 20% below Fable 5.1. The AWS ML blog (as summarised) says zero data retention is offered through 2027-06-30. Earliest EOL is 2027-11-09.
**Why it matters:** You can use the top Anthropic model inside your AWS account boundary and IAM. Call it with the Converse API or the Anthropic Messages API on Bedrock.
Sources: [Bedrock model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-fable-5-2.html) · [Classmethod hands-on](https://dev.classmethod.jp/en/articles/bedrock-claude-fable-5-2/) · [TechBytes summary of AWS ML blog](https://techbytes.app/posts/introducing-claude-fable-52-on-aws/) · Added: 2026-11-18

### Strands Labs
Experimental projects: **AI Functions**, which generate code at runtime from natural-language specs, and **Strands Robots**, which connects LLMs to hardware through vision-language-action models.
Source: [The New Stack](https://thenewstack.io/aws-strands-labs-launch/) · Added: 2026-11-18

### Kiro bots, GA in Kiro Crew · 2026-11-05
Named, long-running agents, each with its own memory, chat and sessions. They can run sessions in parallel, follow schedules and work within per-bot permissions.
Source: [Let's Data Science](https://letsdatascience.com/news/aws-launches-kiro-bots-for-coordinating-parallel-ai-coding-a-e78ec0ae) · Added: 2026-11-18

### Kiro CLI 3.0 + October changes
November brought Kiro CLI 3.0.0–3.1.0. October added a **local command sandbox** (off by default; it blocks network access and stops the agent reading `~/.aws/credentials`), Memory, Workflows, Workspace trust and Markdown Review. Claude Opus 5.5 and Sonnet 5.5 (1M context) are now in Kiro, including GovCloud, and **Claude Sonnet 4 reached end of life in Kiro on 2026-10-14**.
**Why it matters:** Turn on the sandbox for any repo you don't fully trust.
Sources: [Kiro changelog](https://kiro.dev/changelog/dev-server-and-spec-workflows/) · [AWS Japan SA deck, Oct](https://speakerdeck.com/inariku/kiro-update-2026-10-en) · [Nov deck](https://speakerdeck.com/inariku/kiro-update-2026-11-en) · Added: 2026-11-18

### Kiro CLI 3.4–3.5: permission hooks and org sign-in for MCP · 2026-11-17
**CLI 3.4.0** (2026-11-16): in V3 sessions, a `PreToolUse` hook can return `updatedInput` to rewrite a tool call's inputs. A new `PermissionRequest` hook can answer `allow` or `deny` to permission prompts, and a deny from any hook overrides an allow. **CLI 3.5.0** (2026-11-17): MCP servers set to use organization sign-in share one IdP login (`kiro-cli mcp idp setup`, then sign in once from `/mcp`). Admins can set the portal that `kiro-cli login` opens with `auth.portalUrl`, or with the `AuthPortalUrl` policy. Also on 2026-11-16: IDE 1.4.215 adds conversation forking and cloud sessions in Frankfurt, and Kiro Web gains a terminal.
**Why it matters:** You can now enforce team policy on tool calls in scripts, for example denying writes outside the repo, and stop separate browser logins for every internal MCP server.
Sources: [Kiro CLI 3.4 changelog](https://kiro.dev/changelog/cli/3-4/) · [Kiro CLI 3.5 changelog](https://kiro.dev/changelog/cli/3-5/) · [Kiro changelog](https://kiro.dev/changelog/index) · Added: 2026-11-19

### Kiro IDE 1.4.236: permission hook and GitLab installs · 2026-11-18
The IDE gets the CLI's Permission Request hook (answer approval prompts from a script), shows final arguments after Pre Tool Use hooks rewrite them, and supports one organization IdP sign-in across HTTP MCP servers. Powers and skills can be installed from public GitLab URLs; self-hosted GitLab hosts must be listed in `kiroAgent.powers.trustedGitLabHosts`.
**Why it matters:** IDE and CLI users can now share one hook-based policy and one MCP sign-in.
Source: [Kiro IDE 1.4.236 changelog](https://kiro.dev/changelog/ide/1-4-236/) · Added: 2026-11-20

### SageMaker AI inference routers: cross-Region failover for your own endpoints · 2026-11-18
An inference router is a Regional resource you call instead of an endpoint; it sends each request to a healthy endpoint or inference component for the same model, in another Region or account, preferring local destinations and shifting traffic when they throttle or return 5xx. The response header `X-Amzn-SageMaker-Invoked-Routing-Reason` says where it went. Limits: no response streaming, 60 s per real-time request (use `InvokeInferenceRouterAsync` for longer), 5 routers per account per Region; calls use the `sagemaker-inference-router-runtime` client. No extra charge.
**Why it matters:** Bedrock-style cross-Region failover for self-hosted LLMs; only add destinations where your data may go.
Source: [SageMaker docs: inference router](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-router.html) · Added: 2026-11-21

### Amazon Textract Insights GA: schema-driven extraction with page grounding · 2026-11-20
A new asynchronous Textract API (`StartDocumentInsights`): you describe fields in a JSON Schema "blueprint" (AWS ships public ones for W-2, 1040, passports and others), submit a single document or a mixed packet of up to 3,000 pages from S3, and it splits the packet, matches each part to a blueprint and returns every value with a confidence score plus page and bounding box. Priced per page; PDF, PNG, JPEG, TIFF; English, French, German, Italian, Portuguese and Spanish. It uses cross-Region inference within your geography. Textract Core also gets better tables and handwriting and 40 languages, with no API change.
**Why it matters:** Grounded, auditable extraction for document pipelines and RAG ingestion without building OCR, splitting and LLM prompting yourself. Set your auto-accept threshold on a sample of your own documents. More on parsers: [RAG & retrieval](../../architecture/rag-and-retrieval/README.md).
Source: [AWS ML blog](https://aws.amazon.com/blogs/machine-learning/announcing-amazon-textract-insights-verifiable-generative-ai-for-documents/) · Added: 2026-11-23

### Amazon OpenSearch Memory GA: managed cross-session memory for agents · 2026-11-18
A serverless memory store on OpenSearch Serverless: you write conversation turns as events (`CreateEvent`), it derives facts, preferences and summaries, and you recall them with hybrid keyword + semantic `SearchMemories` (or search raw turns with `SearchEvents`). Data lives in a *space*, scoped by actor and optional session ID. Boto3 client `opensearchmemory` (boto3 1.44.4 or later); extraction and embedding are included in the price. Regions: us-east-1, us-west-2, ap-northeast-1, eu-central-1. An AWS MCP server and skills for Kiro, Claude Code and Codex are offered.
**Why it matters:** An alternative to AgentCore Memory if your retrieval already runs on OpenSearch. Not yet in Sydney. Patterns: [Context engineering & memory](../../architecture/context-and-memory/README.md).
Source: [AWS Big Data blog](https://aws.amazon.com/blogs/big-data/introducing-amazon-opensearch-memory-persistent-memory-for-ai-agents/) · Added: 2026-11-23

### Vector filters: S3 Vectors 40 KB metadata, DynamoDB `SearchVectors` filters · 2026-11-20
S3 Vectors raises filterable metadata per vector from 2 KB to 40 KB (default for new vector buckets; existing indexes need `UpdateIndexMode` to switch to enhanced index mode; no extra cost). DynamoDB `SearchVectors` filters now accept range comparisons and `BETWEEN` on numbers, `IN`, `attribute_exists`/`attribute_not_exists` and `AND`/`OR`/`NOT`, applied during the search so every result matches.
**Why it matters:** Permission, tenant and date filters can live in the vector store instead of post-filtering, which also fixes short result pages. Patterns: [RAG & retrieval](../../architecture/rag-and-retrieval/README.md).
Source: [S3 Vectors 40 KB metadata](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-vectors-raises-filterable-metadata-40kb-per-vector/) · [DynamoDB vector filters](https://aws.amazon.com/about-aws/whats-new/2026/11/dynamodb-vector-filters/) · Added: 2026-11-22

### SageMaker HyperPod Global Inference Gateway: one endpoint across clusters and Regions · 2026-11-20
A SageMaker-managed gateway that routes requests across every HyperPod cluster you register (same or other Regions), choosing by KV-cache headroom, queue depth, proximity and error rate, and failing over automatically; a failed request is retried once on another cluster unless it has started streaming. You enable `spec.globalRouting` in each cluster's `InferenceGatewayConfig`, then call `CreateGlobalInferenceGateway`. Calls are SigV4/IAM-signed (`sagemaker:InvokeGlobalInferenceGateway`, plus `...WithResponseStream` for streaming) and reach clusters only over PrivateLink. 13 Regions, including Sydney.
**Why it matters:** Cross-Region overflow and failover for self-hosted LLMs on HyperPod without your own load balancers or DNS. Note that each published cluster's Network Load Balancer is billed even when no gateway uses it.
Source: [AWS ML blog](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-sagemaker-hyperpod-global-inference-gateway-one-endpoint-across-regions-and-clusters/) · Added: 2026-11-23

### ElastiCache distributed KV caching for vLLM/SGLang + an agent skill to set it up · 2026-11-18 → 11-21
ElastiCache for Valkey can now act as a shared KV-cache tier beside your GPU fleet (GA 2026-11-18): engines such as vLLM, SGLang and TensorRT-LLM connect through the open-source LMCache connector with a config change, so any server can reuse prefill state across sessions, re-routes and server failures. AWS claims up to 40% lower inference cost and up to 80% lower time to first token *(self-reported)*. On 2026-11-21 AWS added a **distributed KV caching skill** to the Agent Toolkit for AWS: it checks fit first (EFA-capable GPUs such as p5, LMCache 0.5.8rc1+, vLLM 0.11.1+ or SGLang 0.5.13+, Valkey 9.1+ on `cache.i8ge.48xlarge`), estimates savings from your own traffic with the free KVTrace tool, then configures the connector.
**Why it matters:** Long-context agents that come back after a break stop paying for full prefill on whichever GPU picks them up. Check the multi-tenant guidance first: a shared cache can leak via timing, so isolate tenants or add a tenant ID to the KV hash.
Sources: [AWS Database blog: announcement](https://aws.amazon.com/blogs/database/announcing-distributed-kv-caching-for-self-hosted-llms-with-amazon-elasticache/) · [AWS ML blog: the agent skill](https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/) · [Skill on GitHub](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/database-skills/distributed-kv-caching) · Added: 2026-11-23

### Amazon Cognito: client ID metadata documents (CIMD) for MCP clients · 2026-11-19
A client can use an HTTPS URL as its client ID and publish a JSON metadata document there; Cognito validates it at sign-in, and CIMD policies map URL patterns to your app clients, limiting scopes and grant types to what both allow. Needs the Essentials or Plus plan.
**Why it matters:** An MCP server behind Cognito can accept AI assistants by allow-listing their metadata URL instead of registering an app client per assistant.
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-client-id-metadata-documents/) · Added: 2026-11-21


### CloudWatch Container Insights: built-in vLLM, SGLang, KServe and Ray dashboards on EKS · 2026-11-20
Turning on OTel Container Insights for EKS (add-on/Helm chart 8.0.0 or later) now also monitors vLLM, SGLang, KServe, Ray, Karpenter, KEDA and Knative Serving with no Prometheus or Grafana to run. For model servers you get queued requests, time to first token and KV-cache usage, tagged by pod, workload and node. Metrics are billed at the EKS OpenTelemetry ingestion rate ($0.08 per GB).
**Why it matters:** Quick TTFT and KV-cache visibility for self-hosted LLMs on EKS, useful alongside the ElastiCache KV tier below. Estimate ingestion volume first on busy clusters.
Source: [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudwatch-eks-kubernetes-tools/) · Added: 2026-11-24

---

## 🗺️ Picking an AWS path

```
"I want Claude/frontier models inside my AWS account"   → Bedrock (Converse / Messages API, CRIS profiles)
"I want to host agents without running servers"         → AgentCore Runtime (+ Gateway for tools, Memory, Policy)
"I'm writing the agent code"                            → Strands (Py/TS) · Spring AI + AgentCore SDK (JVM) · LangGraph
"My coding agent should operate my AWS account"         → AWS MCP Server (managed) + awslabs servers, read-only IAM first
"Team AI IDE with AWS SSO and billing"                   → Kiro (replacing Q Developer)
```

## 🔗 Bookmarks
[What's New: AI/ML](https://aws.amazon.com/about-aws/whats-new/) · [AWS ML blog monthly "ICYMI"](https://aws.amazon.com/blogs/machine-learning/) · [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html) · [Kiro changelog](https://kiro.dev/changelog/) · [Strands](https://strandsagents.com)
