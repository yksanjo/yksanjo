<div align="center">

# Yoshi Kondo

**AI-agent infrastructure, MCP developer tools, and secure Solana automation.**

[Projects](#flagship-projects) · [Current Focus](#current-focus) · [LinkedIn](https://linkedin.com/in/yoshikondo) · [X](https://twitter.com/yksanjo) · [Email](mailto:yoshi@musicailab.com)

</div>

## What I Build

I build open-source infrastructure that makes AI agents more useful, observable,
and safe: coding assistants, MCP discovery and memory, multi-agent operations,
and transaction-capable Solana tools.

My strongest work is designed as software you can install and run—not just a
concept demo. The flagship projects below have automated tests, documented
security boundaries, and reproducible local setup.

## Flagship Projects

| Project | What it does | Proof |
| --- | --- | --- |
| [deepseek-code](https://github.com/yksanjo/deepseek-code) | Low-cost, open-source AI coding assistant CLI with a real tool-use loop | Python package · 29 tests |
| [clawdbot-deepseek](https://github.com/yksanjo/clawdbot-deepseek) | Self-hosted personal AI with persistent memory | Python · Docker · deployment guides |
| [mcp-discovery](https://github.com/yksanjo/mcp-discovery) | Offline MCP discovery over a bundled 17K-server index | TypeScript · 22 tests · hosted mode |
| [sol-agent-wallet](https://github.com/yksanjo/sol-agent-wallet) | Transaction-capable Solana agent with explicit spend controls | Python · 34 tests · security model |
| [conductor](https://github.com/yksanjo/conductor) | CLI, web cockpit, and MCP server for live coding-agent sessions | Zero dependencies · full test suite |
| [gmem](https://github.com/yksanjo/gmem) | Persistent project memory for Solana agents over MCP | TypeScript · SQLite · schema versions |

## Agent Reliability Toolkit

A growing set of small, offline, zero-dependency Python tools for checking what agents did — and what they're allowed to do. Each one reads a recorded trace, manifest or plan, never calls a model, and does one job.

| Area | Tools |
| --- | --- |
| Security & authority | [agent-injection-scan](https://github.com/yksanjo/agent-injection-scan) · [agent-memory-scan](https://github.com/yksanjo/agent-memory-scan) · [agent-mcp-audit](https://github.com/yksanjo/agent-mcp-audit) · [agent-dep-audit](https://github.com/yksanjo/agent-dep-audit) · [agent-permission-lint](https://github.com/yksanjo/agent-permission-lint) · [agent-delegation-check](https://github.com/yksanjo/agent-delegation-check) · [agent-cap-token](https://github.com/yksanjo/agent-cap-token) · [agent-egress-check](https://github.com/yksanjo/agent-egress-check) · [agent-pii-check](https://github.com/yksanjo/agent-pii-check) |
| Approval & evidence | [action-boundary](https://github.com/yksanjo/action-boundary) · [agent-approval-audit](https://github.com/yksanjo/agent-approval-audit) · [agent-evidence-check](https://github.com/yksanjo/agent-evidence-check) · [agent-receipt-verify](https://github.com/yksanjo/agent-receipt-verify) · [agent-effect-check](https://github.com/yksanjo/agent-effect-check) · [agent-citation-check](https://github.com/yksanjo/agent-citation-check) |
| Reliability | [agent-idempotency-guard](https://github.com/yksanjo/agent-idempotency-guard) · [agent-operation-ledger](https://github.com/yksanjo/agent-operation-ledger) · [agent-retry-audit](https://github.com/yksanjo/agent-retry-audit) · [agent-fallback-chain](https://github.com/yksanjo/agent-fallback-chain) · [agent-loop-watch](https://github.com/yksanjo/agent-loop-watch) · [agent-budget-guard](https://github.com/yksanjo/agent-budget-guard) · [agent-context-budget](https://github.com/yksanjo/agent-context-budget) |
| Traces, plans & contracts | [agent-span](https://github.com/yksanjo/agent-span) · [agent-trace-check](https://github.com/yksanjo/agent-trace-check) · [agent-plan-lint](https://github.com/yksanjo/agent-plan-lint) · [agent-tool-diff](https://github.com/yksanjo/agent-tool-diff) · [agent-contract-check](https://github.com/yksanjo/agent-contract-check) · [agent-handoff-check](https://github.com/yksanjo/agent-handoff-check) · [agent-eval-check](https://github.com/yksanjo/agent-eval-check) · [agent-novelty-check](https://github.com/yksanjo/agent-novelty-check) |

## Current Focus

- **Agent operations:** observability and control for parallel coding agents
- **MCP infrastructure:** discovery, orchestration, and durable project memory
- **Secure execution:** bounded authority for agents that can move assets
- **Agent reliability:** offline auditors for traces, permissions, retries and evidence
- **Open-source economics:** practical alternatives to expensive AI tooling

## Engineering Principles

- Local-first when practical
- Explicit security boundaries for write-capable agents
- Small dependency surfaces
- Automated tests for critical behavior
- Honest labeling of prototypes and experimental software

## Selected Stack

`Python` · `TypeScript` · `JavaScript` · `Node.js` · `MCP` · `SQLite` · `Solana`

## Contact

- [LinkedIn](https://linkedin.com/in/yoshikondo)
- [X / Twitter](https://twitter.com/yksanjo)
- [yoshi@musicailab.com](mailto:yoshi@musicailab.com)
- [Music Ai Lab](https://musicailab.com)
