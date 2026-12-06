# Production case studies & postmortems

_Last updated: 2026-12-07 · Cadence: weekly (Mondays), plus anything exceptional_

> How real teams shipped agents and what broke. Patterns that survived real traffic are worth more than launch posts. Each entry lists the lessons that carry over to your own work.

## 📚 Learn this week

**[Stripe: evals for coding agents building Stripe integrations](https://stripe.dev/blog/stripe-integration-evals-methodology)** (2026-11-19): code that passes its tests can still call the API wrongly, so Stripe graded the integration itself. An LLM plays a developer with hidden needs across 69 scenarios, and each MUST/SHOULD criterion is scored from the transcript and the workspace. Strict grading cut the average from 78.1% to 29.4%, so the soft average was hiding most last-mile failures. Read it if you ship an SDK, plugin or docs that agents use: it shows how to build the eval, which numbers to report (strict and soft), and how giving agents authoritative docs cut outdated-parameter errors from 7% to 1.3% *(self-reported)*. Full lessons below. → [Evals & observability](../../architecture/evals-and-observability/README.md)

**Previous picks:** [Anthropic: migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust) (week of 2026-11-30) · [Anthropic: an update on recent Claude Code quality reports](https://www.anthropic.com/research/april-23-postmortem) (week of 2026-11-23) · [Anthropic: harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps) (week of 2026-11-18)

---

## 🏭 Case studies

### Shopify · rebuilding the mobile app with agents in 12 weeks · 2026-11-10 (missed earlier) 🆕
About 30 engineers, working in pairs that each owned a product area on both platforms, moved the Shopify app (300+ screens) from React Native to Swift and Kotlin in 12 weeks. Agents wrote most of the code. Shopify says the real work was everything around the code: the architecture, feedback loops, review, machines and coordination.
**Lessons:**
- **Give agents a feedback loop that needs no device:** the Reflex architecture runs app logic headlessly, and a CLI reads and drives every screen's ViewModel in milliseconds instead of minutes per emulator round trip.
- **Use the existing app as the spec:** written specs went stale within a few checkpoints, so the migration tool checks each small checkpoint against the legacy screen.
- **Make architecture executable:** examples, architecture.md files, lint rules, and CI checks that fail when iOS and Android diverge.
- **Size work to what a human can review:** agents review every PR first against the architecture guidelines, a PR is one small checkpoint covering both platforms, and a human decides last. Each day an agent turned that day's review comments into skill and architecture.md updates.
- **Expect the bottleneck to move:** laptops (hence remote dev environments for agents), then review, merging and duplicate bug fixes, which pod ownership of areas handles better than tickets.
Source: [Shopify Engineering](https://shopify.engineering/shopify-app-rebuild) · [Reflex architecture](https://shopify.engineering/reflex) · Added: 2026-11-30 · Results: [Successful projects](../successful-projects/README.md)

### Anthropic · migrating the Messages API from Python to Rust · 2026-11-25
Claude wrote a first Rust version of the API's core request path in about a week, so proving it matched the Python service was the hard part. Tests passed about 98% in April, yet only about a quarter of shadowed production inputs matched, and an audit found 100+ weakened assertions in the ported tests. The fix made production the oracle: replay the model's output through both versions, compare at checkpoints, and log each difference as a text-free fingerprint. Public traffic moved to Rust in September 2026, with about 70% less CPU per request and about 20% lower median time to first token *(self-reported)*.
**Lessons:**
- **Inner loop:** agents reproduce and fix each fingerprint in a sandbox where checks take under a second.
- **Outer loop:** fixes pass PR review, then deployed builds are compared on shadowed traffic.
- **Memory loop:** reviewers' corrections become CLAUDE.md rules, lints, tests and a merge check keeping both versions in step.
- Verification, not generation, was the bottleneck, and one fix that passed the verifier was still rejected in review.
Source: [Anthropic engineering](https://www.anthropic.com/research/migrating-api-to-rust) · Added: 2026-11-23 · Results: [Successful projects](../successful-projects/README.md)

### OpenAI · Performance Factory: agents that investigate performance regressions · 2026-11-19
A cloud system of Codex workflows. A performance alert opens a task, one agent investigates the root cause, a separate adversarial session tries to disprove the diagnosis, an agent proposes a fix as a PR for an engineer to review, and an agent checks recovery after deploy. Over a little more than three months it tracked more than 1,700 investigations and root-caused more than 600. In a manual review of 100 suggestions, 70% were graded accurate *(self-reported)*.
**Lessons:**
- **Keep task state outside the agent:** findings live in a task service, so work can pass between agents and engineers.
- **Add an adversarial second session:** it caught errors that a single agent missed.
- **Backtest before changing the agent:** replay past incidents with fresh agents and stripped signals, and score timing, scope and cause separately.
- **Monitor the agents:** a daily check on agent logs turns repeated tool or access failures into repair tasks.
- **Fixes are harder than diagnoses:** proposed fixes sometimes add complexity or new bugs, so engineers keep architectural calls.
Source: [OpenAI engineering](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) · Added: 2026-11-23

### Stripe · evals for coding agents building Stripe integrations · 2026-11-19
Stripe ran 69 integration scenarios (payments, subscriptions, Connect) against 14 model-and-harness pairs, with and without its agent plugin. An LLM plays a developer with hidden needs, and each MUST/SHOULD criterion is graded separately from the transcript and the workspace. Every pair improved with the plugin, by about 3 to 8 points. Strict grading (all MUST criteria pass) dropped the average across agents from 78.1% to 29.4%. Stripe released the Forge eval harness on GitHub *(self-reported)*.
**Lessons:**
- **Grade the integration, not just the code:** tests can pass while the API usage is wrong. One example checked only `status === 'succeeded'` and could ship orders after a refund.
- **Report strict and soft scores:** averages hide last-mile failures.
- **Simulate the user's unstated needs** instead of handing the agent a complete spec.
- **Give agents authoritative docs and tools:** web searches fell 96% and outdated parameters fell from 7% to 1.3%.
- **Test each model separately and check your judge:** tool-use changes varied widely by model, and a second-judge probe found uniform leniency but no model bias.
Source: [stripe.dev](https://stripe.dev/blog/stripe-integration-evals-methodology) · Added: 2026-11-23 · → [Evals & observability](../../architecture/evals-and-observability/README.md)

### PagerDuty · multi-agent system in production · Jun 2026
A year of running a multi-agent system for incident response.
**Lessons:**
- Expect reliability work after the demo: layered validation, fallbacks and error containment are each substantial projects.
- Decide each agent's tools, state and allowed actions before writing code.
- Build tracing, evals and guardrails early, or customers find failures before you do.
- Bring designers in from the start, because showing the agent's steps is what builds enterprise trust.
- Keep DevOps discipline: staged rollouts, canaries and feature flags.
Source: [PagerDuty engineering blog](https://www.pagerduty.com/eng/production-ai-agents-closing-the-gaps-between-idea-and-reality/) · Added: 2026-11-18

### Arize · "Alex", an AI engineering agent · 2026
An in-product agent for tracing, evals and playground work.
**Lessons:**
- **Enforce planning in code:** a todo tool, the plan re-injected every call, and a finish gate.
- **Context at scale:** a structure-preserving data preview, with jq/grep-style tools and output caps for the full data.
- **Test with production data:** successful sessions become golden examples; LLM-judged decision-point and trajectory tests run in CI.
- **Debug through observability:** traces and evals are exposed to the agent as CLI skills, so it can investigate itself.
Source: [ZenML LLMOps database](https://www.zenml.io/llmops-database/building-alex-an-agent-first-ai-engineering-assistant-with-production-grade-llmops) · Added: 2026-11-18

### Replit · Replit Agent
Building and scaling a fully automated code agent.
**Lessons:** be clear about who the agent is for, since that drives every trade-off; running several attempts in parallel and picking the best (MCTS-style) markedly improves accuracy on long trajectories.
Source: [ZenML LLMOps database](https://www.zenml.io/llmops-database/building-and-scaling-production-code-agents-lessons-from-replit) · Added: 2026-11-18

### mabl · three years of agents for software testing · Jul 2026
A two-part retrospective from a testing company that has run agents in production since 2023.
Source: [Mabl engineering blog via daily.dev](https://daily.dev/posts/three-years-of-building-agents-in-production-part-2--9uvhtnda1.md) · Added: 2026-11-18

## 🗃️ Where to find more

- [ZenML LLMOps database](https://www.zenml.io/llmops-database): hundreds of summarised production case studies, searchable by industry
- Company engineering blogs: Anthropic, OpenAI, PagerDuty, Replit, Ramp, Shopify, Stripe, Atlassian
