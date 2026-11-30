# Agent skills

> Reusable `SKILL.md` instruction packs that coding agents load when they need them. This page covers cross-language development skills. Stack-specific pages: **[Python](python.md) · [TypeScript](typescript.md) · [Java/Kotlin + Spring Boot](jvm-spring-kotlin.md)** · **[Starter skills to copy](starter-skills/)**

_Last updated: 2026-12-01_

## What a skill is (30-second version)

A skill is a folder containing a `SKILL.md`: a short description that tells the agent *when* to load it, followed by instructions and optional scripts or reference files. Skills follow the open Agent Skills format, so the same folder works in Claude Code, Codex, Cursor, Copilot and others.

```bash
# Install a skill from any GitHub repo (Vercel's skills CLI / skills.sh registry)
npx -y skills add <owner>/<repo> --skill <skill-name> --agent claude-code
# → installs into .claude/skills/ of the current project
```

**Ecosystem size:** Vercel reports that skills.sh passed 1M skills and about 280M installs within seven months of launch (Jan 2026). Most of that is noise, which is why this page is curated.

---

## ⭐ Start here: language-agnostic dev-workflow skills

### superpowers · `obra/superpowers` · methodology
A software development methodology for coding agents, built from reusable skills: clarify the spec, write failing tests first, plan, then run subagent-driven development.
**Why it matters:** In Surge AI's Nov 2026 controlled study, the clarify-spec + TDD loop gave a statistically significant gain (+2.4 points) for about 10% more cost. Few workflow plugins showed any gain at all. See [Agentic workflows](../../architecture/agentic-workflows/README.md#-latest-evidence-what-actually-moves-the-needle).
```bash
npx -y skills add obra/superpowers --skill subagent-driven-development --agent claude-code
```
Source: [github.com/obra/superpowers](https://github.com/obra/superpowers) · ~329K ⭐, `subagent-driven-development` ~272K installs on [skills.sh](https://skills.sh/obra/superpowers/subagent-driven-development) (2026-11-30) · Added: 2026-11-18

### mattpocock/skills · handoff, grill-me, tdd, improve-codebase-architecture
Matt Pocock's collection is among the most-installed in the ecosystem. `handoff` compresses a session into a markdown document so you can continue in a fresh context. `grill-me` makes the agent question you before it builds. `tdd` and `improve-codebase-architecture` cover the core engineering loop.
**Why it matters:** Context hand-off and clarifying questions fix two of the most common long-session failures: context rot and building the wrong thing.
```bash
npx -y skills add mattpocock/skills --skill handoff --agent claude-code
npx -y skills add mattpocock/skills --skill grill-me --agent claude-code
```
Source: [github.com/mattpocock/skills](https://github.com/mattpocock/skills) · ~336K ⭐, `handoff` ~1.2M and `grill-me` ~1.6M installs on [skills.sh](https://skills.sh/mattpocock/skills/grill-me) (2026-11-30) · Added: 2026-11-18

### anthropics/skills · mcp-builder, frontend-design
Anthropic's official skill repository. `mcp-builder` guides an agent through building an MCP server. `frontend-design` pushes UI work away from generic, templated output.
**Why it matters:** Official skills are a safe default to install and a reference for how to write good ones.
```bash
npx -y skills add anthropics/skills --skill mcp-builder --agent claude-code
```
Source: [github.com/anthropics/skills](https://github.com/anthropics/skills) · ~202K ⭐, `mcp-builder` ~150K installs on [skills.sh](https://skills.sh/anthropics/skills/mcp-builder) (2026-11-30) · Added: 2026-11-18

### karpathy-guidelines · `multica-ai/andrej-karpathy-skills`
Coding guidelines distilled from Andrej Karpathy's advice on working with LLM coding agents.
**Why it matters:** A cheap, general "behave like a careful engineer" baseline that sits in the top 3 AI/agent-building skills by recent install copies.
**Repo moved:** skills.sh now lists this skill under `multica-ai/andrej-karpathy-skills` (formerly `forrestchang/…`), with the same install count and passing audits. Install from the new owner so you don't depend on a GitHub redirect from the old name. If you already installed it, check the source recorded in your lock file.
```bash
npx -y skills add multica-ai/andrej-karpathy-skills --skill karpathy-guidelines --agent claude-code
```
Source: [skills.sh: karpathy-guidelines](https://skills.sh/multica-ai/andrej-karpathy-skills/karpathy-guidelines) · ~237K ⭐, ~50K installs (2026-11-30) · Added: 2026-11-18 · Updated: 2026-11-30

### dogfood · `vercel-labs/agent-browser`
Lets the agent test what it built by driving a headless browser through the app.
**Why it matters:** Running and checking the result beats asking the model to "double-check". Self-assessment is unreliable, and execution is what catches bugs.
```bash
npx -y skills add vercel-labs/agent-browser --skill dogfood --agent claude-code
```
Source: [github.com/vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) · ~55K ⭐, ~1.8M installs on [skills.sh](https://skills.sh/vercel-labs/agent-browser/dogfood) (2026-11-30) · Added: 2026-11-18

### task-observer · `rebelytics/one-skill-to-rule-them-all`
Ranked #1 on Claude Marketplaces' AI & agent-building chart by install copies over 90 days (as of 2026-11-13). It observes the task in progress and keeps the agent on track.
```bash
npx -y skills add rebelytics/one-skill-to-rule-them-all --skill task-observer --agent claude-code
```
Source: [claudemarketplaces.com ranking](https://claudemarketplaces.com/best/skills/ai-agents) · ~21.5K installs, ~4.1K ⭐ on [skills.sh](https://skills.sh/rebelytics/one-skill-to-rule-them-all/task-observer) (2026-11-30) · Added: 2026-11-18

---

Star and install snapshots on this page are as shown on skills.sh, which displays each repo's GitHub star count.

## 📊 Where the rankings come from

| Source | What it measures | Link |
|---|---|---|
| skills.sh | Install counts across agents (Vercel registry) | [skills.sh](https://skills.sh) |
| Claude Marketplaces "best" lists | Install-command copies over the last 90 days, by category; bots filtered | [AI & agents](https://claudemarketplaces.com/best/skills/ai-agents) |
| Skillselion | Daily-refreshed catalogue and leaderboard (skills, MCP servers, marketplaces) | [leaderboard](https://skillselion.com/leaderboard) |
| Vercel "State of agent skills" | What the most-installed skills are used for | [vercel.com/blog](https://vercel.com/blog/state-of-agent-skills) |

## 🔒 Install hygiene

- Read the full `SKILL.md` and **audit every bundled script** before installing community skills. `anthropics/skills` and partner skills from Vercel, Trail of Bits and Remotion are reasonable defaults.
- Prefer project-scoped installs (`.claude/skills/`) so a skill only loads where it is relevant.
- Skills are context. Every always-on skill description costs tokens in every session, so prune the ones you don't use.
- **Skills in `.agents/skills`** are now also loaded by Antigravity CLI 1.5.16 (2026-11-24, from `~/.agents/skills`; same-named skills in `~/.gemini` win) and Kiro CLI 3.7.1 (2026-11-27, the shared `.agents/skills` folder), so a skill you put there reaches more agents than you may expect. ([Antigravity changelog](https://antigravity.google/docs/changelog) · [Kiro CLI 3.7](https://kiro.dev/changelog/cli/3-7/))
- **Don't install a `superpowers` skill by name alone.** On 2026-12-01 most of skills.sh's 24-hour trending list came from repos called `superpowers` that are unrelated to `obra/superpowers`, for example `beltsh/superpowers` (about 380K installs, 6 GitHub stars) and `101-skills/superpowers` (about 1.1M installs, 37 stars). Their `ai-video-generation` skills have you install and log in to a third-party inference CLI. The skills pass skills.sh's audits, but an install count that far ahead of the star count is a reason to read the repo before trusting it. Install obra's skills with the full `obra/superpowers` path. ([skills.sh: beltsh/superpowers](https://skills.sh/beltsh/superpowers/ai-video-generation) · [skills.sh: 101-skills/superpowers](https://skills.sh/101-skills/superpowers/ai-video-generation))
- **Claude Code ≥ 2.1.325** asks before scheduled tasks and `/loop` run skills that declare `allowed-tools` or hooks. Plugin authors can pin a compatible range with `engines["claude-code"]` in `plugin.json` (2.1.323). ([CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/v2.1.325/CHANGELOG.md), 2026-11-19)
