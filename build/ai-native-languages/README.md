# AI-native programming languages

_Last updated: 2026-12-07_

> Languages designed with LLMs and agents as primary users, and the essays arguing about whether we need them. All of these are experimental. Watch them; don't ship production code in them.

## 🧪 Languages

### Jac · Jaseci Labs / University of Michigan · Python superset with `by llm()`
A Python-superset language whose runtime (Jaseci) treats LLM calls, agent routing and graph-shaped workflow state as language features. You write a typed function body as `by llm()`, and you let the model choose where a "walker" goes next with `visit ... by llm()`, so the compiler and runtime can see the agent's control flow instead of it being hidden inside an SDK. A new paper (arXiv 2611.21298, 2026-11-16) reports 1.8× to 8.7× less AI-integration code than the OpenAI SDK across five benchmarks, with comparable task quality *(self-reported)*. MIT-licensed. Unlike most languages on this page, it is installable from PyPI.
```bash
pip install jaclang
```
**Why it matters:** It is the most complete test so far of making LLM calls a language primitive rather than a library call. The paper also shows speculative execution and service partitioning applied through configuration alone, which a plain SDK can't do because it can't see the workflow.
Sources: [arXiv 2611.21298: *Agent-Native by Design*](https://arxiv.org/abs/2611.21298) · [jaseci-labs/jaseci](https://github.com/jaseci-labs/jaseci) · [PyPI: jaclang](https://pypi.org/project/jaclang) · [The Register (2026-10-23)](https://www.theregister.com/devops/2026/10/23/michigan-prof-creates-python-like-jac-language-for-ai-agents/5305110) · Added: 2026-11-23

### Truss · Bret Taylor · contracts and proofs for agent-written code 🆕
A prototype language, released 2026-12-02 under Apache-2.0 at `finiteloop/truss`, built on the premise that agents write most code. Packages are defined by contracts that state data structures and functions together with formally verified behaviour. A provider has to supply a proof that it satisfies the contract, and anything that depends on it checks the proof instead of re-verifying the code. The standard library ships verified examples such as sort, SHA-256, CRC-32, ZIP extraction and HTTP response framing. Taylor calls it "just a prototype" meant to start a conversation.
**Why it matters:** it bets on proof-carrying dependencies as the way to trust code nobody reads, the opposite end of the design space from Zero's JSON diagnostics. I could not open the repository, so there is no install command or implementation detail here yet.
Sources: [AI Weekly](https://aiweekly.co/alerts/bret-taylor-open-sources-truss-a-programming-language-designed-around-agent) · [Emergent](https://emergent.sh/news/truss-bret-taylor-s-language-agent-written) · Added: 2026-12-07

### Zero · Vercel Labs · systems language for agents
An experimental systems language whose toolchain talks to agents: every diagnostic is structured JSON with stable repair IDs and fix plans. Agents query and patch a **semantic program graph** instead of editing raw text, and the compiler checks every change. Native binaries are under 10 KiB. The design prefers one obvious way to write each thing ("regularity over syntax"). Apache-2.0, pre-1.0, breaking changes expected.
```bash
curl -fsSL https://zerolang.ai/install.sh | bash
npx skills add vercel-labs/zerolang      # agent bootstrap skill
zero skills get language                  # compiler ships version-matched skills
```
**Why it matters:** It is the most serious attempt so far to redesign the compiler ↔ agent contract. Even if Zero fades, expect JSON-first diagnostics and bundled skills to spread to mainstream toolchains.
Sources: [github.com/vercel-labs/zero](https://github.com/vercel-labs/zero) · [InfoQ](https://infoq.com/news/2026/08/vercel-ships-zero-ai) · First release May 2026 · Added: 2026-11-18

### NanoLang · Jordan Hubbard
A tiny language meant to be targeted by coding LLMs: unambiguous syntax, **mandatory tests**, and transpilation to C. It ships a `MEMORY.md` written for LLMs to read, so a model can learn the language in-context.
**Why it matters:** It shows the "teach the model the language in the prompt" approach to languages with no training data.
Sources: [jordanhubbard/nanolang](https://github.com/jordanhubbard/nanolang) · [Simon Willison's notes](https://simonwillison.net/2026/jan/19/nanolang) · Jan 2026 · Added: 2026-11-18

### Weft · LLM calls and humans as language primitives
An open-source language where calling an LLM, waiting for human input, orchestrating agents and **durable execution** are built-in primitives rather than library calls.
**Why it matters:** It points to the "workflow language" direction, the same space Temporal-style durable execution occupies.
Source: [Luca Berton: Weft overview](https://lucaberton.com/blog/weft-programming-language-ai-agents-durable-execution/) · Added: 2026-11-18

### SPELL · AI-native dataflow language (preprint)
A dataflow language with explicit dependencies and types, written in structured JSON, designed around how LLMs generate rather than how humans read.
Source: [Zenodo preprint, Dec 2025](https://zenodo.org/records/17826541) · Added: 2026-11-18

## 📝 Essays worth reading

| Essay | Argument |
|---|---|
| [Armin Ronacher: *A language for agents*](https://lucumr.pocoo.org/2026/2/9/a-language-for-agents/) (Feb 2026) | Agentic engineering will produce new languages. Priorities: less reliance on LSP, tokenisation-robust syntax, explicit flow context. |
| [Mark Seemann: *Which language is best suited for LLM generation?*](https://blog.ploeh.dk/2026/03/30/programming-languages-for-ai/) (Mar 2026) | Strong type systems (for example exhaustive sum types) catch LLM mistakes, but in practice Python or JS will probably win. |
| [Akita: *Best programming language for LLMs*](https://akitaonrails.com/en/2026/02/09/ai-agents-best-programming-language-for-llms/) (Feb 2026) | A thought experiment asking models to design their ideal language: a Lisp-like AST with rich metadata. |

## 🔭 What to watch

- JSON or SARIF diagnostics added to existing compilers (rustc, tsc, kotlinc) for agent consumption.
- Languages that ship their own agent skills, as Zero does with `zero skills`.
