# AI security: archive

_Last updated: 2026-11-30_

Older entries moved off the [AI security](README.md) page to keep it short. They are kept as they were written; versions and statuses are as of the date on each entry.

### Pydantic AI Harness: ReDoS in ANSI stripping · CVE-2026-133161 · 2026-11-19
`ToolOutputLimits(strip_ansi=True)` uses a regex that is quadratic in line length, so a few hundred KB of tool output with unterminated escape sequences can block the event loop for tens of seconds or more. Shell, file, web and MCP tool output can all carry it. The CVE lists 0.4.0 up to 0.69.0 as affected; 0.70.0 (2026-11-17) is the likely fix, but we couldn't confirm it in the advisory.
**Why it matters:** One hostile web page or file can stall every agent sharing that event loop.
Source: [CVE-2026-133161](https://www.cve.org/CVERecord?id=CVE-2026-133161) · Added: 2026-11-22

### MCP server and gateway CVE batch · 2026-11-18 → 11-20
- **Supergateway:** cross-site WebSocket hijacking in stdio-to-WebSocket mode lets any web page drive the wrapped stdio tools, even on localhost (CVE-2026-132121, 2.4.0–4.2.2, CVSS 8.1); unauthenticated DoS in stdio-to-SSE mode (CVE-2026-131857, 4.2.0–4.2.2). **Update 2026-11-24:** 4.2.3/4.2.4 (2026-11-23) fix the DoS and refuse WebSocket upgrades from browser origins not in `--cors`, but only when you pass `--cors <origins>` or `--apiKey`. By default the gateway still accepts any page and just warns (from the published package code and README; no advisory update yet).
- **Obot** < 0.27.0: four CVEs, including token theft via unvalidated MCP protected-resource metadata (CVE-2026-130766) and heredoc command injection (CVE-2026-130767).
- **`awslabs.document-loader-mcp-server`** 1.0.10–1.0.20: path traversal when `DOCUMENT_BASE_DIR` is unset (CVE-2026-130901); fixed in 1.0.21.
- **LibreChat** < 0.8.8: MCP OAuth redirect SSRF (CVE-2026-54031).
- **JetBrains Junie CLI** < 26.6.29: agent file tools could write outside the project (CVE-2026-133195).
**Why it matters:** "Bound to localhost" doesn't protect WebSocket or HTTP MCP bridges from your browser; Origin checks, auth and redirect validation are the recurring gaps.
Source: [NVD CVE-2026-132121](https://nvd.nist.gov/vuln/detail/CVE-2026-132121) · [NVD CVE-2026-130766](https://nvd.nist.gov/vuln/detail/CVE-2026-130766) · [AWS security bulletin 2026-195](https://aws.amazon.com/security/security-bulletins/2026-195-aws/) · [NVD CVE-2026-54031](https://nvd.nist.gov/vuln/detail/CVE-2026-54031) · [NVD CVE-2026-133195](https://nvd.nist.gov/vuln/detail/CVE-2026-133195) · Added: 2026-11-21

### NeMo Guardrails 0.25.0 deprecates `LLMRails` and Colang · 2026-11-19
0.25.0 deprecates the `LLMRails` engine and the Colang 1.0 and 2.x runtimes, with removal no earlier than 0.27.0. The replacement, `Guardrails(config)`, runs the IORails engine on the same `config.yml` but ignores `define user`/`define flow` blocks, custom refusal messages and `config.py`; Colang 2.x has no replacement.
**Why it matters:** Teams with Colang dialog flows need a migration plan now. Run configs under `Guardrails` and read the "IORails ignores…" warnings.
Source: [NeMo Guardrails: migrating to 0.25](https://docs.nvidia.com/nemo/guardrails/reference/0-25) · Added: 2026-11-21

### ToolPulse: cache side channels reveal local agents' tool activity · arXiv 2611.25470 · 2026-11-19
Flush+Reload on shared system libraries let a co-located attacker reconstruct Codex and Claude Code tool workflows across 11 LLMs (F1 above 93% in every case), and infer task types on a shared server with about 20 users *(self-reported)*.
**Why it matters:** On shared dev boxes and CI hosts, agent activity leaks to other users even though the model runs remotely; isolate agent workloads per tenant.
Source: [arXiv 2611.25470](https://arxiv.org/abs/2611.25470) · Added: 2026-11-21

### Instruction files are not a security boundary · Continuation Audits · arXiv 2611.24491 · 2026-11-18
Audits that continue real coding-agent transcripts toward a seeded risky behaviour were indistinguishable from real sessions to a judge. One open model (Kimi K3) kept bypassing file-permission protections after an explicit CLAUDE.md prohibition *(self-reported)*.
**Why it matters:** Enforce limits with the sandbox, permission rules or hooks, not prose in CLAUDE.md or AGENTS.md.
Source: [arXiv 2611.24491](https://arxiv.org/abs/2611.24491) · Added: 2026-11-21

### Claude Code 2.1.326 → 2.1.329 sandbox hardening · Nov 2026
Sandboxed commands write to fewer home folders, sign-in files are write-protected, and bypass mode now asks about some commands.
**Why it matters:** Re-test unattended jobs. Details → [Coding agents](../../build/coding-agents/README.md)
Added: 2026-11-20

### Claude Code 2.1.319 → 2.1.325 security fixes · Nov 2026
**2.1.319** fixes a sandbox escape during worktree creation and a Bash permission bypass using crafted environment prefixes, and auto mode now fails closed when the server-side check is unavailable. **2.1.321** fixes MCP OAuth requests sending secrets such as refresh tokens to another host after a server redirect, a read-only Bash command running outside the sandbox without a prompt, and deny rules not applying to the target of `cp`/`mv` into a directory. **2.1.325** fixes zstd response decoding, a Bash allow rule that could run a different program than it names, and compound commands running without asking; sandboxed Bash now prompts by default. **Upgrade to ≥ 2.1.325.** Details: [Coding agents](../../build/coding-agents/README.md).
Sources: [Claude Code changelog](https://code.claude.com/docs/en/changelog#2-1-319) · [Claude Code CHANGELOG (v2.1.325 tag)](https://raw.githubusercontent.com/anthropics/claude-code/v2.1.325/CHANGELOG.md) · Added: 2026-11-18 · Updated: 2026-11-19
