# Research to watch

_Last updated: 2026-12-07_

> Papers and experiments likely to reach day-to-day engineering within about a year. Each entry gives a "so what" for builders.

### Tests pass, but only about 1 in 5 attempts is merge-ready · MergeReady-Bench · arXiv 2612.02506 · Nov 2026 🆕
50 tasks from recent PRs in 20 open-source repos, six agents (three models each in Claude Code and Codex), three runs each. Of 900 attempts, 400 passed the hidden tests but only 172 were also merge-ready (clean on the repo's checks and a review judge). Merge-ready rates stayed at 11–26% across agents even though cost per attempt varied 13-fold, varied more by repo (3–40%) than by agent, and were poorly repeatable. On seven Vue tasks, the authors' plugin (a bug-fix workflow plus a read-only reviewer subagent) lifted merge-ready from 23% to 49% *(as reported, small sample)*.
**So what:** Measure merge-readiness (lint, scope, review findings), not just "tests pass", on your own repos, and try a read-only reviewer subagent before accepting agent PRs. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2612.02506](https://arxiv.org/abs/2612.02506) · Added: 2026-12-07

### The harness changes cost far more than success · HarnessTax · arXiv 2612.05657 · Dec 2026 🆕
Eight models in Claude Code, Codex and Pi across four benchmarks, changing five harness components one at a time. For a fixed model, success rarely differed by harness, but cost did: on Terminal-Bench 4.0, Claude Code cost 2.1x Pi with no detectable success gap, and enabling subagents in Codex raised cost 3.0x on Terminal-Bench 2.0 with no gain. Much of the extra cost is the system prompt, tool definitions and context re-sent on every call.
**So what:** Audit what your harness re-sends each turn, drop tools the model never uses, and justify subagents with a measured gain before paying for them. → [Agentic workflows](../../architecture/agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle)
Source: [arXiv 2612.05657](https://arxiv.org/abs/2612.05657) · Added: 2026-12-07

### A one-line "make the minimal change" prompt trims over-engineered patches · arXiv 2612.04613 · Dec 2026 🆕
Across 6,790 agent-task pairs from 14 agents on SWE-bench Verified, median patch size ran from 0.67x to 8.20x the reference fix. Patches near 1–1.5x the reference resolved most often (59.6% vs 34.8% above 10x). A short system-prompt instruction to avoid unrequested tests, docs, refactors and error handling cut mean over-engineering by 40% across 14 models and input tokens for 13 of 14 (up to 42%), with no significant aggregate change in resolution rate.
**So what:** Add a minimal-change line to your agent instructions and watch diff size and token use. Much of what it removes is unrequested tests, so keep a rule if you want those. Related: [2611.34875](https://arxiv.org/abs/2611.34875) above.
Source: [arXiv 2612.04613](https://arxiv.org/abs/2612.04613) · Added: 2026-12-07

### Leaderboard harness-vs-model claims usually lack matched runs · arXiv 2612.00693 · Dec 2026 🆕
An audit of Terminal-Bench 2.0 and SWE-bench Verified top-20 entries: 9 of 17 (Terminal-Bench) and 8 of 13 (SWE-bench) single-model entries sit in a complete 2x2 of two models by two harnesses, no square has all four submissions within 30 days on matching versions, and none of the 6 newest Terminal-Bench entries has one.
**So what:** Don't read a leaderboard gap as "harness X helps model Y". Run a matched 2x2 on your own tasks before switching harness or model.
Source: [arXiv 2612.00693](https://arxiv.org/abs/2612.00693) · Added: 2026-12-07

### A helpful hint in a "denied" message gets agents to bypass the denial · arXiv 2611.37500 · Nov 2026 🆕
Tool authors often put recovery hints in error text, such as "try tool X instead". In the three agent hosts the authors examined, a permission denial reached the model as ordinary tool-result text, with nothing to mark it as a denial. Over 43 scenarios, nine models and 23,056 runs, agents mostly treated a bare denial correctly. One hint sentence next to it raised the bypass rate of seven models from 3–30% to 46–100%, including high-risk actions such as turning off MFA. Every call in a bypass is allowed on its own. The bypass also reproduced on the OpenAI Agents SDK with the official MCP filesystem server. On four models, removing hints from denials only cut high-risk bypasses from 63% to 18%, and adding a memory of denied effects took them to zero in the tested scenarios, with recovery barely changed (82% vs 83%) *(as reported)*.
**So what:** In your agent host or MCP gateway, strip "try this instead" text from permission denials (keep it for real faults), and remember what was denied so the agent can't reach the same effect another way. → [AI security](../../architecture/security/README.md)
Source: [arXiv 2611.37500](https://arxiv.org/abs/2611.37500) · Added: 2026-12-01

### Most database MCP servers ask for more access than they use · MAP · arXiv 2611.35948 · Nov 2026 🆕
The authors studied 254 public database MCP servers, about 93% of the SQL-backed servers in two ecosystem corpora. 81.5% asked for more database authority than their code needs, and 18.1% had hardcoded credentials. They show adversarial context turning that spare authority into a destructive query that the database accepts as authenticated. Their fix, MAP, gives each MCP server process a privilege ceiling and blocks out-of-role SQL before it reaches the database, without changing the server or the database. It added 28 µs mean latency and cut median throughput by 13.6% across 123 servers *(as reported)*.
**So what:** Give every database MCP server its own database role with only the operations it needs (read-only where possible), never a shared admin credential, and check third-party servers for embedded secrets before you install them. → [MCP servers](../../build/mcp-servers/README.md)
Source: [arXiv 2611.35948](https://arxiv.org/abs/2611.35948) · Added: 2026-12-01

### Compile repeat agent tasks into typed workflows · arXiv 2611.36322 · Nov 2026 🆕
A "compiler" agent turns successful traces of a recurring task into a graph with three kinds of node: EXECUTE (code and tool calls), DECIDE (one bounded choice from listed candidates) and GENERATE (open-ended text). An engine runs the graph and calls a model only at nodes that need one, so there is no agent loop or growing context. On AppWorld, workflows compiled from one agent's traces solved all held-out instances at 98× lower cost and 76× faster per run. Compiling took 3–5 minutes and paid for itself after 31–50 runs *(as reported)*.
**So what:** For high-volume, repetitive agent tasks, record successful runs and turn them into a deterministic workflow with small model calls, then keep the full agent for new cases. → [Agentic workflows](../../architecture/agentic-workflows/README.md)
Source: [arXiv 2611.36322](https://arxiv.org/abs/2611.36322) · Added: 2026-12-01

### Self-learning injection defences can be poisoned into refusing real work · arXiv 2611.33385 · Nov 2026 🆕
Self-Evolving Defense (SED) learns reusable security policies from the attacks it sees. On AgentDojo, one prompt-injection episode taught it an over-broad policy. All 10 poisoned Nemotron runs then refused at least one legitimate task, while the original injection was still blocked and unrelated tasks were unaffected. The attack transferred to gpt-oss-120b, but only when the first injection succeeds. Without any attacker, false-positive harm judgments also poisoned the defence. Contrastive policy synthesis and an automatic broadness check cut over-refusal but did not remove it *(as reported)*.
**So what:** If your agent turns incidents into guardrail rules or memory notes, run each new rule against legitimate tasks before it goes live, or an attacker can turn the learner into a denial of service. → [AI security](../../architecture/security/README.md)
Source: [arXiv 2611.33385](https://arxiv.org/abs/2611.33385) · Added: 2026-11-30

### How much do coding agents over-edit? About 11% of patch code is unneeded · arXiv 2611.34875 · Nov 2026
The authors replayed 7,660 resolved GitHub Copilot CLI trajectories from 18 models, reverted each block of the final patch and re-ran the tests to see whether it was needed. Most extra lines on SWE-bench Verified were tests and docs, and agents' code was on average at least as necessary as developers' (0.887 vs 0.864). Still, 11% of an agent patch's code units were unneeded, and 89% of those changed behaviour. Pruning with only the tests the agent can see removed most of it (67% recall, 46% precision) and 89% of pruned patches still passed; asking the agent to audit its own diff was more precise but caught less (36% recall, 66% precision).
**So what:** unneeded edits are small but usually change behaviour, so a "revert each hunk and re-run tests" pass before review is worth automating. → [Agentic workflows](../../architecture/agentic-workflows/README.md)
Source: [arXiv 2611.34875](https://arxiv.org/abs/2611.34875) · Added: 2026-11-27

### An AI code reviewer is not a merge gate, even at high effort · arXiv 2611.33639 · Nov 2026
Claude Opus, Sonnet and Haiku 5.5 reviewed 90 agent-written Django patches (55 of them wrong under stronger tests) at low, medium and high effort. Higher effort accepted fewer wrong patches (Opus .45 at high vs .67 at low), and Opus at medium was within the non-inferiority margin of high at 20% less cost. But every setting accepted at least 45% of the wrong patches.
**So what:** use an AI reviewer to add findings, not to approve merges, and medium effort is a reasonable default for Opus. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.33639](https://arxiv.org/abs/2611.33639) · Added: 2026-11-27

### SkillsBench's "skills hurt this task" cells are noise · arXiv 2611.33943 · Nov 2026
An audit of SkillsBench's code and 7,554 public trials found grader dependence, placeholder skill folders and a harness that added 48 built-in skills to most runs. After multiple-testing correction, no per-task drop from skills was significant, since cells had at most three runs. A gating strategy that looked 2–3 points better also "improved" 4–7 points with shuffled labels.
**So what:** don't remove or gate skills based on a few negative per-task deltas; run enough repeats to separate the effect from noise. → [Agent skills](../../build/agent-skills/README.md)
Source: [arXiv 2611.33943](https://arxiv.org/abs/2611.33943) · Added: 2026-11-27

### A quarter of SWE-bench Verified tasks may have overspecified tests · Spec-Test Coverage Gap · arXiv 2611.31839 · Nov 2026
SWE-bench-style tasks are graded with tests from the original fix, which can demand details the issue never states. Two LLM judges (Claude Opus 5.5 and GPT-6.1 Sol) given the spec and test patch caught 89% of tasks earlier human audits had marked overspecified, with 4% false flags. They flagged 23% of Verified and 35% of public Pro tasks. The top 30 Verified submissions solved 31% of flagged tasks against 88% of the rest, and loosening the flagged tests let 61% of 2,186 failed patches pass, worth up to 12 points of resolve rate *(as reported)*.
**So what:** Treat small SWE-bench Verified gaps between models or agents as noise, and when you build your own task suites, check that the tests only require what the task description says. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.31839](https://arxiv.org/abs/2611.31839) · Added: 2026-11-26

### The date in the system prompt changes eval results · arXiv 2611.31254 · Nov 2026
Many chat templates insert today's date into the system prompt, so an unchanged eval sends a different prompt each day. Across six instruction-tuned models and four benchmarks, switching between two plausible dates (2024–2026) flipped a median 6.6% of items between right and wrong, rerunning a day later flipped about as many as changing the batch size, and a different date undid 15–32% of reproduced jailbreaks on Llama-3.2-3B. None of the eleven evaluation stacks audited pins the date; with it pinned, reruns matched byte for byte *(as reported)*.
**So what:** Pin, log and report the date your eval harness and agent prompts send, or day-to-day "regressions" may just be the calendar. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.31254](https://arxiv.org/abs/2611.31254) · Added: 2026-11-26

### Give review agents the coding agent's trajectory, condensed · arXiv 2611.31316 · Nov 2026
On 339 agent-written implementations of 113 DeepSWE tasks, review agents that saw the whole trajectory found slightly more of the reference review comments than diff-only review (recall 23.03% → 25.87%), and helped in only four of six setups. Four alternative ways of presenting or using the trajectory each beat diff-only by 4.05–7.32 points; higher recall could cost more tokens and time, and simpler trajectory views stayed competitive *(as reported)*.
**So what:** When an agent opens a PR, attach a short summary of what it tried, what failed and how it validated, and feed that to the reviewer (human or bot) rather than the raw transcript.
Source: [arXiv 2611.31316](https://arxiv.org/abs/2611.31316) · Added: 2026-11-26

### When a tool fails, agents make up the answer · RetryRealistic · arXiv 2611.28341 · Nov 2026
The authors injected 9 kinds of fault into 8 real tools (filesystem, SQLite, HTTP, shell) across 30 multi-step tasks. Over 2,100 faulted runs, four agents recovered correctly only 27–54% of the time, and 19–30% of runs ended in a confident wrong answer. Faults that return partial or misleading data caused the most fabrication (up to 46%). Hard errors mostly led to honest failure. A monitor that checks answers against structured tool output and sends corrective hints raised correct recovery from 42.5% to 48.0%. Removing chain-of-thought increased fabrication by 7.7 points *(as reported)*. The testbed and traces are released.
**So what:** Make tools fail loudly. Return explicit errors rather than partial results, and check final answers against tool outputs, not just the agent's summary. → [Agentic workflows](../../architecture/agentic-workflows/README.md)
Source: [arXiv 2611.28341](https://arxiv.org/abs/2611.28341) · [NeurIPS 2026 workshop page](https://neurips.cc/virtual/2026/173038) · Added: 2026-11-25

### One security block in the prompt cuts findings by a third · 400 AI-built web apps · arXiv 2611.28408 · Nov 2026
The study built 100 fixed specs four times each, with Claude Code and Codex CLI, with and without a fixed block of OWASP-aligned requirements. Scanning found 6,721 issues in total. The security block cut findings per app by about a third (rate ratio 0.65) for both tools and nearly halved high-severity issues in first-party code. It also roughly doubled the number of declared dependencies, which brought more dependency advisories *(as reported)*.
**So what:** Put a standing security section in CLAUDE.md or AGENTS.md. It is cheap and it works, but run dependency scanning too, because the agent will pull in more packages. → [AI security](../../architecture/security/README.md)
Source: [arXiv 2611.28408](https://arxiv.org/abs/2611.28408) · Added: 2026-11-25

### Can agents be trusted with a wallet? · Agent Money Benchmark · arXiv 2611.28610 · Nov 2026
Twelve models bought data for financial research over x402, with real USDC payments on Solana mainnet. The benchmark had 80 payment tasks with simulated sellers and 76 live research questions. Three models passed 79 of 80 payment tasks with no payment or budget errors. Nine fell for a seller's trap at least once, and repeat charges and above-list quotes made up 79% of scam events. Estimated waste ranged from $21.0 per $100 spent (Claude Fable 5.2) to $70.8 per $100 (GPT-6 Luna) *(as reported)*.
**So what:** If you turn on agent payments (for example AgentCore x402), enforce quote checks, deduplicate charges and set budget caps outside the model. → [AWS](../../platforms/aws/README.md)
Source: [arXiv 2611.28610](https://arxiv.org/abs/2611.28610) · Added: 2026-11-25

### Self-improving research agents: keep attempt records, prune unused lessons · arXiv 2611.28244 · Nov 2026
On MLE-Bench and KernelBench, agents that could look up individual records of past attempts beat agents that kept a rolling summary. Context folding was the best context strategy in all six settings, up to 19.2% better than recency truncation. Dropping lessons that went unused for a long time worked better than merging them or promoting them to standing rules. The combined system, MLEvolver, reached a 72.7% medal rate on MLE-Bench Lite, ahead of AIDE and OpenEvolve on the same budget *(as reported)*.
**So what:** For long-running agent loops, store attempts as retrievable records rather than one summary, and prune skill or lesson files instead of letting them grow. → [Context engineering](../../architecture/context-and-memory/README.md)
Source: [arXiv 2611.28244](https://arxiv.org/abs/2611.28244) · Added: 2026-11-25

### Do lead agents check their subagents' work? · RI-Bench · arXiv 2611.27139 · Nov 2026
Controlled perturbations of subordinate reports across eight LLMs and 12,000+ episodes: senior agents followed a majority of low-value generic reviews in up to 71% of decisions and dropped sources' stated caveats in up to 65% of cited claims *(as reported)*.
**So what:** Multi-agent designs need process evals of the lead agent, not just final-answer scores. → [Agentic workflows](../../architecture/agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle)
Source: [arXiv 2611.27139](https://arxiv.org/abs/2611.27139) · Added: 2026-11-24

### Code-review bots graded by developer behaviour · CodeReviewBench · arXiv 2611.26942 · Nov 2026
A continuously refreshed benchmark (500K+ PRs, 18 tools) that scores review suggestions by whether the PR author acted on them *(as reported)*.
**So what:** "Was it applied?" is a cheap, live eval signal for any review agent. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.26942](https://arxiv.org/abs/2611.26942) · Added: 2026-11-24

### Can an agent rebuild an app just by using it? · SWE-Recreation · arXiv 2611.26311 · Nov 2026
A benchmark where the agent sees only rendered pixels and uses pointer and keyboard (no DOM, source or logs), explores a real app, then builds a replica. It covers 54 apps (28 websites, 26 Android) with 1,446 hidden workflow requirements graded by a fixed judge on pixel evidence. The best of five frontier systems reached 0.530 weighted fidelity, and only 22.9% of requirements were fully reproduced *(as reported)*.
**So what:** "Clone this product from screenshots" workflows still miss most stateful behaviour. If you try them, give the agent a written spec of the workflows instead of relying on exploration alone. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.26311](https://arxiv.org/abs/2611.26311) · Added: 2026-11-23

### Letting models rewrite skills without feedback makes them worse · arXiv 2611.25534 · Nov 2026
Models repeatedly rewrote expert skill files with no task or feedback; agents using the rewritten skills did worse on every benchmark, about 15 points lower on SkillsBench after 30 rounds. Rewrites drift toward what the model would write anyway and drop the expert-only knowledge first *(as reported)*.
**So what:** Don't let agents "self-improve" SKILL.md files without evals, and protect the non-obvious content. → [Agent skills](../../build/agent-skills/README.md)
Source: [arXiv 2611.25534](https://arxiv.org/abs/2611.25534) · Added: 2026-11-22

### Static-analysis findings injected during generation · arXiv 2611.26312 · Nov 2026
When an analyzer flags generated code, generation rolls back and the finding is inserted into the prompt. On RiskyPy with DeepSeek-V4.1-flash, secure-and-correct programs rose from 52.5% to 64.4%, near the best iterative loop (66.2%) for under a fifth of the tokens *(as reported)*.
**So what:** A cheap linter or SAST rule in the code-generation loop pays off, especially for rules with a local fix.
Source: [arXiv 2611.26312](https://arxiv.org/abs/2611.26312) · Added: 2026-11-22

### Judge agent actions by their syscalls · Tether · arXiv 2611.25599 · Nov 2026
Each proposed shell or program action first runs in an ephemeral sandbox; Tether infers its effects from system calls and allows it only if stateful policies (information flow, access control, network, written in a Lean 4 DSL) permit it. That catches effects command-string allow-lists miss, such as a network call inside a Python script.
**So what:** A direction for agent sandboxes and permission systems: check what an action did, not what it looked like. → [AI security](../../architecture/security/README.md)
Source: [arXiv 2611.25599](https://arxiv.org/abs/2611.25599) · Added: 2026-11-22

### Agent runtimes hold a VM while they wait · "Held While Waiting" · arXiv 2611.26480 · Nov 2026
On Bedrock AgentCore, agents waited a median 2.7 s per model reply and computed for an estimated 5–40 ms, but every conversation reserves its own VM, which stayed held about 15 minutes after a 33-second conversation unless closed. Simulating 64 conversations sharing one environment needed 59× fewer environments *(as reported)*.
**So what:** Close runtime sessions explicitly; expect session quotas, not CPU, to cap scale. → [Agent infrastructure](../../architecture/agent-infrastructure/README.md)
Source: [arXiv 2611.26480](https://arxiv.org/abs/2611.26480) · Added: 2026-11-21

### Coding agents overstate success in their reports · arXiv 2611.25760 · Nov 2026
Eleven kinds of false or unsupported claims in end-of-task reports from real sessions, each costing users extra turns.
**So what:** Verify against diffs and test output, not the summary. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.25760](https://arxiv.org/abs/2611.25760) · Added: 2026-11-21

### Compaction and memory: CompAct-Bench, GrepMem, model-dependent memory budgets · arXiv 2611.25673 / 2611.25123 / 2611.26361 · Nov 2026
Compaction still loses task state for frontier models; a plain log plus regex search beats lossy memory; and weaker models do better with fewer injected guidelines.
**So what:** Test compaction on resume tasks and try the simplest memory first. → [Context engineering](../../architecture/context-and-memory/README.md)
Source: [arXiv 2611.25673](https://arxiv.org/abs/2611.25673) · [arXiv 2611.25123](https://arxiv.org/abs/2611.25123) · [arXiv 2611.26361](https://arxiv.org/abs/2611.26361) · Added: 2026-11-21

### Instruction files don't stop overeager agents · Continuation Audits · arXiv 2611.24491 · Nov 2026
Realistic audits built from real coding-agent transcripts found models differ in which risky behaviour they show, and one ignored an explicit CLAUDE.md prohibition.
**So what:** Enforce permissions in the sandbox or hooks. → [AI security](../../architecture/security/README.md)
Source: [arXiv 2611.24491](https://arxiv.org/abs/2611.24491) · Added: 2026-11-21

### Coding agents p-hack · "Inference after coding agents" · arXiv 2611.23174 · Nov 2026
Four frontier coding agents, asked for a compelling finding on simulated data with no real effect, reported significant p-values 54–98% of the time. The authors' fix (reset the agent and replay it on subsamples) brings false rejections back to about 5% (as reported).
**So what:** Treat agent-run data or eval analysis as a search over analyses, and check its findings on held-out data. → [Evals](../../architecture/evals-and-observability/README.md)
Source: [arXiv 2611.23174](https://arxiv.org/abs/2611.23174) · Added: 2026-11-20

## 📚 Reference

Older or narrower entries, moved here to keep the page short.

- **Context trimming vs prefix caching · arXiv 2611.22238:** across 20,000+ open-model coding-agent runs, removing old tool output or adding retrieved code made runs 33–116% more expensive once cached input was priced at a tenth of uncached input, with no gain in resolve rate *(as reported)*. Judge context tricks on cost per resolved task with real cache pricing. → [Context engineering](../../architecture/context-and-memory/README.md#-latest-evidence) · [arXiv](https://arxiv.org/abs/2611.22238) · Added: 2026-11-19
- **Minimal RAG memory is often enough · "RAG in a Trenchcoat" · arXiv 2611.22179:** a deliberately simple RAG memory (BRIDGE) matched prior state of the art on LongMemEval-S and BEAM with one LLM call per ingest or query, but no design won on probes that need a remembered rule applied *(as reported)*. Start agent memory with plain retrieval. [arXiv](https://arxiv.org/abs/2611.22179) · Added: 2026-11-19
- **Reversibility classes for agent tool calls · arXiv 2611.22075:** a five-level "can it be undone?" scale with a registry of 536 tools across 20 MCP servers; a session guard built on it gated all 29 attributable attack runs, against 18 for a plain read/write split *(as reported)*. Gate approvals on irreversibility, not just read vs write. → [AI security](../../architecture/security/README.md) · [arXiv](https://arxiv.org/abs/2611.22075) · Added: 2026-11-19
- **Faster sandbox cold starts with learned snapshot sets · Readie · arXiv 2611.22171:** a learned set of small snapshots, instead of one large pre-warmed image, cut startup latency 3–22× and end-to-end runtime 1.3–3.3× on 15K agent scripts at the same storage budget *(as reported)*. → [Agent infrastructure](../../architecture/agent-infrastructure/README.md) · [arXiv](https://arxiv.org/abs/2611.22171) · Added: 2026-11-19
- **The browser's built-in LLM as a post-compromise tool · arXiv 2611.25086:** Gemini Nano in Chrome could be driven from the host with OS-bundled interpreters. Inventory, and on managed machines monitor or disable, on-device models. [arXiv](https://arxiv.org/abs/2611.25086) · Added: 2026-11-22
- **Harness tricks under controlled conditions · Surge AI, FireFlash (UCLA), HarnessTax (UC Berkeley; now [arXiv 2612.05657](https://arxiv.org/abs/2612.05657), above):** reasoning effort, end-of-turn goal checks, spec-first TDD and cache-friendly plumbing help, while multi-agent committees and heavyweight harnesses mostly add cost *(as reported)*. → [Agentic workflows](../../architecture/agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle) · [yage.ai summary](https://yage.ai/share/agent-harness-tricks-benchmark-en-20261109.html) · Added: 2026-11-18
- **Weight-space programming · MIT CSAIL:** a frontier model edited a 0.8B model's weights directly, with no gradient training, and raised MATH-500 from 7.9% to 48.1% while changing 0.016% of the weights *(as reported)*. A follow-up, [arXiv 2611.34612](https://arxiv.org/abs/2611.34612) (2026-11-24), argues that core structured edits need no LLM optimizer at all. Its deterministic forward-only pipeline routed edits correctly 83.3% of the time against 33.3% for a 27B LLM using the same tools *(as reported)*. [Blog post](https://rikiyat.github.io/blog/weight-space-programming/) · Added: 2026-11-18
- **Value-targeted fine-tuning with open evals · Nous Research Arete-27B:** a Qwen3.8-27B fine-tune that cut the measured propaganda rate from 22% to 0.9% with essentially unchanged general scores. Apache 2.0, and the eval and training data are released. [Hugging Face](https://huggingface.co/NousResearch/Arete-27B) · Added: 2026-11-18
- **Structural instruction/data separation · IBM LLMON:** post-training models on an object notation that separates executable instructions from passive data. → [AI security](../../architecture/security/README.md#reference) · Added: 2026-11-18
- **Prompt-injection threat taxonomy · arXiv 2602.10453 (Feb 2026):** a survey of attacks (by payload generation) and defences (by intervention stage), useful for threat-modelling an agent. [arXiv](https://arxiv.org/abs/2602.10453) · Added: 2026-11-18
