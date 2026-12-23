# Yoshi Kondo

Real-time audio infrastructure in Rust: low-latency streaming, peer-to-peer sync, and AI pipelines for music work. 18 years in the music industry (Warner Music / Atlantic A&R, global business development at SOUNDRAW); now I build the tools myself.

[Website](https://musicailab.com) · [LinkedIn](https://linkedin.com/in/yoshikondo) · [X](https://twitter.com/yksanjo) · [yoshi@musicailab.com](mailto:yoshi@musicailab.com)

Available for contract work on real-time audio and streaming infrastructure in Rust: [yoshi@musicailab.com](mailto:yoshi@musicailab.com)

## Audio, in Rust

- [wasm-daw](https://github.com/yksanjo/wasm-daw): a DAW in a browser tab, zero-dependency Rust engine in WebAssembly on an AudioWorklet
- [listening-room](https://github.com/yksanjo/listening-room): p2p listening rooms, host a folder, friends join with a ticket
- [iroh-jam](https://github.com/yksanjo/iroh-jam): browser jam session, shared step sequencer over iroh-gossip
- [iroh-stem-sync](https://github.com/yksanjo/iroh-stem-sync): sync audio stems between machines over iroh
- [pocket-looper](https://github.com/yksanjo/pocket-looper): five-track loop station in one HTML file, no build, no dependencies

## The music business, playable

- [music-biz-games](https://github.com/yksanjo/music-biz-games): five short browser games about how the business works: royalty splits, sync briefs, IP scouting, running a label, brand deals. [Play them](https://yksanjo.github.io/music-biz-games/)

## AI pipelines, in Rust

- [tally](https://github.com/yksanjo/tally): fast, cached LLM evals with run diffs
- [seam](https://github.com/yksanjo/seam): dataset hygiene for LLM pipelines (schema validation, near-duplicate removal)
- [ripdoc](https://github.com/yksanjo/ripdoc): document extraction and chunking for RAG
- [ingest-clean-eval](https://github.com/yksanjo/ingest-clean-eval): the three above, end to end: docs to RAG chunks to clean JSONL to evals

## Agents and developer tools

- [conductor](https://github.com/yksanjo/conductor): stop Claude Code agents before they deploy, send, delete or spend. A model-free PreToolUse gate (`conductor gate install`), plus an optional cockpit for watching every window
- [deepseek-code](https://github.com/yksanjo/deepseek-code): open-source AI coding assistant CLI powered by DeepSeek-V3, a low-cost alternative to proprietary coding agents
- [pocketshell](https://github.com/yksanjo/pocketshell): private peer-to-peer terminal from your phone to your computer (Rust + iroh)
- [agent-guard](https://github.com/yksanjo/agent-guard): guardrails for AI agents, 30 offline checks and primitives in stdlib-only Python with 675 tests. Idempotency keys so retries never repeat side effects, circuit-breaker provider fallback, egress redaction, run budgets, tracing, and audits of recorded traces for loops, unapproved calls, PII and prompt injection

## How I build

Local-first. No allocation on the audio path, with a test that proves it. Small dependency surfaces. Honest labels on prototypes.
