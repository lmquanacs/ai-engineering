# AI system architecture (hub)

_Last updated: 2026-11-30 · Cadence: weekly (Mondays), plus anything exceptional_

> The end-to-end view: how models, gateways, orchestration, context, tools, sandboxes, guardrails, evals and observability fit together in a production AI system. This page **pulls together** material spread across other categories and links to them for detail. It adds reference architectures, a reliability checklist and decision records.

## 🧱 The layered stack

Production agent systems in 2026 tend to share the same layers. Start with the simplest system that works and add layers only when production needs justify them.

```mermaid
flowchart TB
    U["Users / triggers<br/>(UI, API, Slack, Jira, cron)"] --> APP["Application / API layer<br/>(Spring Boot, FastAPI, Next.js)"]
    APP --> ORCH["Orchestration<br/>agent loop · workflow · step caps"]
    ORCH --> CTX["Context & memory<br/>RAG · compaction · notes · cache"]
    ORCH --> TOOLS["Tools<br/>MCP servers · internal APIs"]
    ORCH --> SBX["Execution sandbox<br/>microVM / gVisor"]
    ORCH --> GW["LLM gateway<br/>routing · fallback · budgets · keys"]
    GW --> M1["Frontier model"]
    GW --> M2["Small / cheap model"]
    GW --> M3["Self-hosted open model"]
    GR["Guardrails & policy<br/>input · output · tool permissions"] -.-> ORCH
    GR -.-> GW
    OBS["Observability & evals<br/>OTel traces · offline + online evals"] -.-> ORCH
    OBS -.-> GW
    DUR["Durable execution<br/>(Temporal, AgentCore, LangGraph)"] -.-> ORCH
```

| Layer | Deep dive in this repo |
|---|---|
| Orchestration patterns | [Agentic workflows](agentic-workflows/README.md) |
| Retrieval (embeddings, search, reranking) | [RAG & retrieval](rag-and-retrieval/README.md) |
| Context, memory, caching | [Context engineering](context-and-memory/README.md) |
| Tools via MCP | [MCP servers](../build/mcp-servers/README.md) |
| Sandboxes, durable execution, hosting | [Agent infrastructure](agent-infrastructure/README.md) |
| Provider APIs, structured output, tool calling | [LLM APIs](../build/llm-apis/README.md) |
| Model choice, cost, self-hosting | [LLM news](../models/news/README.md) · [Inference & cost](../models/cost-and-serving/README.md) |
| Guardrails, permissions, injection | [AI security](security/README.md) |
| Tracing and evals | [Evals & observability](evals-and-observability/README.md) |
| Frameworks per language | [Libraries](../build/libraries/README.md) |
| AWS-managed equivalents | [AWS](../platforms/aws/README.md#-picking-an-aws-path) |

Sources: [Chip Huyen's AI Engineering architecture (summary)](https://agentic-ai.readthedocs.io/en/latest/ReferenceArchitecture/ai-engineering-architecture/) · [The 2026 AI agent stack](https://aiagentrank.io/blog/ai-agent-stack-2026) · [Agent platform architecture 2026](https://www.knowlee.ai/blog/ai-agent-platform-architecture-2026) · Added: 2026-11-18

---

## 🗺️ Reference architectures

### A · RAG assistant (knowledge Q&A with citations)

```mermaid
flowchart LR
    subgraph Ingest["Ingestion (async)"]
        SRC["Docs, wikis, tickets"] --> PARSE["Parse<br/>(PDF, tables, images)"] --> CHUNK["Chunk + metadata<br/>(ACLs, source, date)"] --> EMB["Embed"] --> VDB[("Vector + keyword index")]
    end
    Q["User question"] --> GIN["Input guardrail"] --> RET["Hybrid retrieve<br/>(vector + BM25, ACL filter)"]
    VDB --> RET
    RET --> RR["Rerank<br/>(span selection)"] --> GEN["Generate with citations"] --> GOUT["Grounding check"] --> A["Answer + sources"]
    GEN --- GW["LLM gateway"]
```

**Key decisions:** filter by user permissions *at retrieval time*, never after generation. A cheap embedding model plus a strong reranker usually beats one large embedding model. Run a grounding check before answering, such as Bedrock Guardrails contextual grounding or an LLM judge. Re-index incrementally on change events, not with nightly full rebuilds.
→ Models and patterns: [RAG & retrieval](rag-and-retrieval/README.md)

### B · Agentic backend service (tool-using agent behind an API)

```mermaid
flowchart LR
    C["Client"] --> API["API service<br/>auth · tenant · rate limit"]
    API --> WF["Durable workflow<br/>(one run per task)"]
    WF --> AG["Agent loop<br/>plan → act → verify<br/>step cap · budget cap"]
    AG --> GW["LLM gateway"]
    AG --> MCP["MCP tools<br/>(scoped OAuth tokens)"]
    AG --> SBX["Sandbox<br/>(code exec)"]
    AG --> MEM[("State + memory")]
    AG --> HITL{"Irreversible<br/>action?"}
    HITL -- yes --> APPROVE["Human approval"] --> AG
    HITL -- no --> AG
    AG --> OUT["Result + trace id"]
```

**Key decisions:** keep tool calls idempotent and give each one an idempotency key, because retries *will* happen. Cap steps and spend per run. Put irreversible actions behind approval. Apply the Rule of Two per session. Persist the plan outside the chat history and re-inject it every step.
→ [AI security](security/README.md#the-lethal-trifecta--agents-rule-of-two) · [Case studies (Arize, PagerDuty)](../learn/case-studies/README.md)

### C · Background coding-agent platform (the "Ramp Inspect / Spotify Honk" pattern)

```mermaid
flowchart LR
    T["Trigger<br/>Slack · Jira · PR comment · cron"] --> Q["Task queue"]
    Q --> S["One sandbox VM per session<br/>full dev env · repo · secrets scoped"]
    S --> H["Agent harness<br/>(Claude Agent SDK, OpenCode, Codex)"]
    H --> V["Verify like an engineer<br/>tests · lint · type check · preview deploy · screenshots"]
    V -- fail --> H
    V -- pass --> PR["Pull request<br/>+ automated first-pass review"]
    PR --> R["Human review<br/>(the new bottleneck)"]
```

**Key decisions:** the agent must be able to **verify its own work** with the same tools an engineer uses, including tests, previews and screenshots. That is what separates high-adoption platforms from ones developers ignore. Give each session its own isolated sandbox, and plan for code review becoming the constraint.
→ Proof points in [Successful AI projects](../learn/successful-projects/README.md) · infrastructure in [details](agent-infrastructure/README.md)

### D · Adding AI to an existing Spring Boot service

```mermaid
flowchart LR
    CTRL["@RestController"] --> SVC["Service layer"]
    SVC --> PORT["AiPort (interface)"]
    PORT --> ADP["Spring AI adapter<br/>ChatClient + advisors"]
    ADP --> TOOLS["@Tool beans<br/>(existing services)"]
    ADP --> VS[("VectorStore<br/>pgvector / OpenSearch")]
    ADP --> PROV["Model provider<br/>Bedrock · Anthropic · OpenAI · Ollama"]
    SVC --> MCPS["@McpTool endpoints<br/>(expose to other agents)"]
    ADP -.-> OTEL["Micrometer / OTel traces"]
```

**Key decisions:** hide the LLM behind a port interface so it can be tested and swapped. Use existing service methods as `@Tool`s rather than duplicating logic. Use Spring AI advisors for memory, RAG and guardrails. On AWS, deploy to AgentCore Runtime through the Spring AI AgentCore SDK if you need managed agent hosting.
→ [Libraries · JVM](../build/libraries/jvm.md) · [Starter skill](../build/agent-skills/starter-skills/spring-boot-kotlin/SKILL.md) · [AWS](../platforms/aws/README.md)

---

## 🚪 The LLM gateway layer

A gateway puts one endpoint in front of many providers and handles routing, fallback, retries, budgets, keys, caching and cost attribution in one place, so swapping models becomes a config change.

| Gateway | Shape | Pick when |
|---|---|---|
| **LiteLLM** | Python SDK + self-hosted proxy; retries then fallback across model groups | You want to self-host and control everything |
| **Portkey** | Gateway + observability + guardrails; OSS core + cloud; semantic cache | You want a full control plane with circuit breakers and caching |
| **OpenRouter** | Hosted marketplace, one key for many models | Fast access to many models without contracts |
| **Cloudflare / Vercel AI Gateway** | Managed edge gateways | You already run on that platform |
| **Kong AI Gateway / TrueFoundry** | Enterprise API-management style | Central platform teams with existing API governance |
| **Bedrock / AgentCore Gateway** | AWS-native routing with model fallback | AWS-first stacks |

**Caching caveat:** semantic response caching (returning a stored answer for a *similar* prompt) can cut costs on repetitive workloads but adds lookup latency. One vendor documents that matching ignores the system prompt, so namespace your caches. Provider prompt caching (exact prefix reuse) is a different mechanism and is always worth having.
Sources: [Arize: 6 LLM gateways for production](https://arize.com/resources/best-llm-gateways-comparison/) · [Requesty gateway comparison](https://www.requesty.ai/blog/litellm-vs-portkey-vs-openrouter-best-llm-gateway-2026) · Added: 2026-11-18

---

## 🛡️ Reliability checklist

- [ ] **Timeouts** on every model and tool call; **streaming** for user-facing latency.
- [ ] **Retries with backoff**, plus **fallback** to a second model or provider through the gateway.
- [ ] **Circuit breakers** per provider, so you degrade instead of piling on.
- [ ] **Idempotency keys** on tool calls that change state.
- [ ] **Step caps and budget caps** per run; loops are the most common production failure.
- [ ] **Durable execution** for anything longer than one request.
- [ ] **Graceful degradation**: smaller model, cached answer, or "a human will follow up".
- [ ] **Model cascade**: try a small model first and escalate on low confidence or failed validation.
- [ ] **Structured outputs validated** (JSON schema, Zod, Pydantic) before anything acts on them.

## 🎯 Where guardrails and evals sit

| Stage | Guardrail | Eval |
|---|---|---|
| Input | Injection and PII screening, auth and tenant checks | — |
| Retrieval | ACL filtering, freshness | Retrieval hit-rate on a golden set |
| Tool call | Allow-list, scoped tokens, approval for irreversible actions | Decision-point tests |
| Output | Schema validation, grounding check, policy filters | LLM-judge rubric scores |
| Deploy | — | **Offline eval gate in CI**: no merge if the score drops |
| Production | Tripwires on cost and unsafe branches | **Sampled online evals** on live traces, with alerts |

Eval-as-a-gate, policy-as-code at runtime and an immutable evidence store are the 2026 upgrades enterprises are adding. ([Enterprise AI reference architecture](https://enterprisedataairealities.substack.com/p/enterprise-ai-reference-architecture) · [Control-plane patterns](https://urandom.io/blog/2026-02-23-agentic-ai-control-plane-patterns-for-memory-routing-and-evals))

---

## 📝 Architecture decision records

| Decision | Default | Choose the alternative when |
|---|---|---|
| Framework vs hand-rolled loop | Hand-roll first, adopt a framework when it removes code you'd maintain | You need memory, durable runs, tracing or MCP plumbing out of the box |
| Single agent vs multi-agent | **Single agent** | Truly parallel, breadth-first work, or hard permission boundaries. Committees of reviewers mostly add cost ([details](agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle)) |
| Managed vs self-hosted models | Managed API | Data residency, very high steady volume, or offline needs ([details](../models/cost-and-serving/README.md#-self-hosting--serving)) |
| RAG vs fine-tuning | **RAG** for knowledge | Behaviour, format or domain-reasoning gaps ([details](../models/fine-tuning/README.md)) |
| Direct SDK vs gateway | SDK for one provider | More than one provider, or you need budgets, fallbacks and keys centrally |
| Container vs microVM sandbox | microVM or gVisor for agent-written code | Trusted, first-party code only |
| Build vs buy a coding-agent platform | Buy (Claude Code, Codex, Cursor, Devin, Kiro) | Unique internal tooling and verification needs, as Ramp, Spotify and Stripe had |

## 🗞️ Notable architecture write-ups

### Cognition and iFood: two ways to run a sandbox per coding-agent session 🆕
Two write-ups from the past fortnight show two versions of [reference architecture C](#c--background-coding-agent-platform-the-ramp-inspect--spotify-honk-pattern):
- **Cognition (Devin for macOS)** runs a fresh macOS VM per session on EC2 Mac Dedicated Hosts, two VMs per host because of Apple's licence limit. Session lifetime is kept separate from host lifetime, because a host can't be released for 24 hours. About 90% of sessions give up their VM when idle and resume from a snapshot in seconds. Each VM has its own user-space network gateway that checks source addresses and enforces the session's egress rules. The agent works through the accessibility tree and checks results with screenshots *(self-reported)*.
- **iFood** runs a REST-driven remote-agent platform across about 15,000 repositories. Deterministic steps (clone, import skills, create the branch, then open the merge request) wrap one agentic step in an isolated Ubuntu sandbox, and the result is forced into a Structured Outputs contract so success and failure are both machine-readable. It reports more than 25,000 runs at about US$0.04 each *(self-reported)*.

**Why it matters:** if the agent needs scarce or slow-to-provision machines (Mac hosts, GPUs), pool and reuse the hosts and snapshot the sessions. If you run agents at fleet scale, keep repository setup and PR creation deterministic and put the model only in the middle. iFood's post doesn't describe a test gate, so add one yourself.
Sources: [AWS Architecture Blog: Cognition on EC2 Mac (2026-11-19)](https://aws.amazon.com/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/) · [OpenAI: iFood customer story (2026-11-24)](https://openai.com/business/customer-stories/ifood) · Added: 2026-11-30 · → [Agent infrastructure](agent-infrastructure/README.md)

### OpenAI: inside the Codex sandbox · native OS sandboxing instead of containers 🆕
Michael Bolin explains how Codex constrains the commands it runs on a developer's own machine. Every command goes through one `spawn_command_under_sandbox()` call that takes a permission profile and an optional network proxy, and the restrictions carry over to child processes. Enforcement uses Seatbelt on macOS, bubblewrap plus seccomp-bpf on Linux, and is moving to Microsoft's MXC library on Windows. Network access is off by default, or allowed through a proxy with domain allow and deny rules, and a hostname is resolved only after the request is allowed.
**Why it matters:** It is a detailed alternative to the "microVM per session" default in the decision records below, for agents that must use the host's own toolchain (the post's example is the iOS simulator). It also names the gaps to plan for: broad read access can still reach key files elsewhere on disk, files created after a deny glob is expanded aren't covered, MCP servers aren't sandboxed by default, and writes to directories like `node_modules` can run later outside the sandbox.
Source: [OpenAI engineering (2026-11-18)](https://openai.com/index/inside-the-codex-sandbox/) · Added: 2026-11-23 · → [Agent infrastructure](agent-infrastructure/README.md) · [AI security](security/README.md)

### Runway and OpenAI: agent pipelines with an independent checker 🆕
Two production write-ups from the same week share one shape: a durable task record outside any single agent's context, a dispatcher that assigns work to agents, a separate agent that checks or tries to refute the first one's result, and people kept at risk-tiered gates. Runway applies this to delivery (code, review, risk-rated approval, QA, rollback on alerts), and OpenAI applies it to finding performance regressions.
**Why it matters:** It extends [reference architecture C](#c--background-coding-agent-platform-the-ramp-inspect--spotify-honk-pattern) past "agent opens a PR" to review, approval and operations. Two of its safety rails are worth copying: re-check gates against the exact commit being merged, and make every external action safe to repeat.
Sources: [Runway: building a software factory (2026-11-20)](https://runway.com/news/engineering/building-a-software-factory) · [OpenAI: Performance Factory (2026-11-19)](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) · Added: 2026-11-23 · Results: [Successful projects](../learn/successful-projects/README.md) · Lessons: [Case studies](../learn/case-studies/README.md)

## 📚 Further reading
- [AWS Architecture Blog: inside an enterprise AI agent, a governed, observable loop (2026-11-12)](https://aws.amazon.com/blogs/architecture/inside-an-enterprise-ai-agent-a-governed-observable-loop-architecture/): a five-layer AWS reference with one tool gateway, four output gates (guardrails, evals, confidence, human approval) and step-level tracing
- [LLM eval stack: a reference architecture for 2026](https://futureagi.com/blog/llm-eval-stack-reference-architecture-2026/)
- [How to productionize agentic applications (9 steps)](https://futureagi.com/blog/how-to-productionize-agentic-applications/)
