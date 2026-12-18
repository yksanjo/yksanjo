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

## AI pipelines, in Rust

- [tally](https://github.com/yksanjo/tally): fast, cached LLM evals with run diffs
- [seam](https://github.com/yksanjo/seam): dataset hygiene for LLM pipelines (schema validation, near-duplicate removal)
- [ripdoc](https://github.com/yksanjo/ripdoc): document extraction and chunking for RAG
- [ingest-clean-eval](https://github.com/yksanjo/ingest-clean-eval): the three above, end to end: docs to RAG chunks to clean JSONL to evals

## Agents and developer tools

- [deepseek-code](https://github.com/yksanjo/deepseek-code): open-source AI coding assistant CLI powered by DeepSeek-V3, a low-cost alternative to proprietary coding agents
- [pocketshell](https://github.com/yksanjo/pocketshell): private peer-to-peer terminal from your phone to your computer (Rust + iroh)
- Agent reliability, stdlib-only Python:
  [agent-guard](https://github.com/yksanjo/agent-guard) (idempotency keys so retries never repeat side effects, plus run budgets),
  [agent-fallback-chain](https://github.com/yksanjo/agent-fallback-chain) (circuit-breaker provider fallback),
  [agent-egress-check](https://github.com/yksanjo/agent-egress-check) (block or redact outbound data),
  [agent-span](https://github.com/yksanjo/agent-span) (tracing for agent runs),
  [agent-novelty-check](https://github.com/yksanjo/agent-novelty-check) (keep only new findings)

## How I build

Local-first. No allocation on the audio path, with a test that proves it. Small dependency surfaces. Honest labels on prototypes.
