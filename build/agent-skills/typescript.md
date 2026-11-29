# Agent skills · 🟦 TypeScript

← [Back to Agent skills](README.md) · _Last updated: 2026-11-30_

> Skills for TypeScript, Node.js and React/Next.js work. Also see the [TypeScript starter skill](starter-skills/typescript-service/SKILL.md).

## ⭐ Start here

### fastify-best-practices · `mcollina/skills` 🆕
Matteo Collina's Fastify skill covers routes, plugins, JSON Schema validation and serialization, hooks and the request lifecycle, error handling, Pino logging, testing with `inject`, and TypeScript via type stripping. The same repo has `node`, `typescript-magician`, `nodejs-core`, `oauth` and `linting-neostandard-eslint9` skills.
**Why it matters:** With ~107K installs it is by far the most-used Fastify skill, and it passes the skills.sh security audits (Gen Agent Trust Hub, Socket, Snyk); install it alongside your own skill that pins the test runner and lint setup.
```bash
npx skills add https://github.com/mcollina/skills --skill fastify-best-practices
```
Source: [github.com/mcollina/skills](https://github.com/mcollina/skills) · ~112K installs on [skills.sh](https://skills.sh/mcollina/skills/fastify-best-practices) (2026-11-30) · Added: 2026-11-23

### Vercel React best practices · `vercel-labs`
Vercel's own guidance on React and Next.js performance and patterns, packaged as a skill (`vercel-react-best-practices`). One of the ten most-installed skills overall.
**Why it matters:** It comes from the team that maintains Next.js, which makes it the most authoritative React skill available.
```bash
npx -y skills add vercel-labs/agent-skills --skill vercel-react-best-practices --agent claude-code
```
Source: [skills.sh: vercel-react-best-practices](https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices) · ~944K installs, ~35K ⭐ (2026-11-30) · [Skillselion: State of AI Agent Skills 2026](https://skillselion.com/state-of-ai-agent-skills-2026) · Added: 2026-11-18

### typescript-expert · nodejs-best-practices · `sickn33/agentic-awesome-skills`
The most-installed TypeScript and Node skills in a 2,639-skill collection: `nodejs-best-practices` (~14.1K installs), `typescript-expert` (~12.9K) and `api-security-best-practices` (~9.0K).
**Why it matters:** These are general-purpose TS/Node guardrails. Pair them with a project skill that pins your tsconfig and test runner. The repo has been renamed from `antigravity-awesome-skills` to `agentic-awesome-skills`, so use the new name in install commands.
```bash
npx -y skills add sickn33/agentic-awesome-skills --skill typescript-expert --agent claude-code
```
Source: [skills.sh/sickn33/agentic-awesome-skills](https://skills.sh/sickn33/agentic-awesome-skills) · ~50.5K ⭐ (2026-11-30) · Added: 2026-11-18 · Updated: 2026-11-30

### typescript-advanced-types · `wshobson/agents`
Generics, conditional, mapped and template-literal types, and utility types, for building type-safe libraries and APIs.
**Why it matters:** Agents often reach for `any` when the type gets hard. This skill pushes them to model the type properly. This page previously linked a low-traffic copy (`ovachiever/droid-tings`, ~54 installs). The `wshobson/agents` version is the one people actually install, and it passes the skills.sh audits.
```bash
npx -y skills add wshobson/agents --skill typescript-advanced-types --agent claude-code
```
Source: [skills.sh: typescript-advanced-types](https://skills.sh/wshobson/agents/typescript-advanced-types) · ~103K installs, ~43K ⭐ (2026-11-30) · Added: 2026-11-18 · Updated: 2026-11-30

### dogfood · `vercel-labs/agent-browser`
Browser-driven self-testing for web apps. See [Agent skills](README.md#dogfood--vercel-labsagent-browser).

### find-skills · `vercel-labs`
The single most-installed skill in the ecosystem. It finds and installs other skills for the task at hand. Snyk's audit on skills.sh shows a warning, so review what it installs.
Source: [skills.sh: find-skills](https://skills.sh/vercel-labs/skills/find-skills) · ~4.6M installs (2026-11-30) · [Skillselion report](https://skillselion.com/state-of-ai-agent-skills-2026) · Added: 2026-11-18

## 🧩 Write your own

Encode the parts that differ between repos: package manager (`pnpm`/`bun`), `tsconfig` strictness, test runner (Vitest/Jest), lint (Biome/ESLint), runtime (Node/Bun/edge) and framework (Next.js, Hono, NestJS).

→ Template: [starter-skills/typescript-service/SKILL.md](starter-skills/typescript-service/SKILL.md)

## 🔭 Watching

- **Vercel AI SDK 7 harness adapters**. They let you run Claude Code, Codex and others as agents from TypeScript. See [Libraries · TypeScript](../libraries/typescript.md).
