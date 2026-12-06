# Yoshi Kondo

Real-time audio infrastructure in Rust: low-latency streaming, peer-to-peer sync, and AI pipelines for music work. 18 years in the music industry (Warner Music / Atlantic A&R, global business development at SOUNDRAW); now I build the tools myself.

[Website](https://musicailab.com) · [LinkedIn](https://linkedin.com/in/yoshikondo) · [X](https://twitter.com/yksanjo) · [yoshi@musicailab.com](mailto:yoshi@musicailab.com)

Available for contract work on real-time audio and streaming infrastructure in Rust: yoshi@musicailab.com

## Audio, in Rust

- [wasm-daw](https://github.com/yksanjo/wasm-daw): a DAW in a browser tab, zero-dependency Rust engine in WebAssembly on an AudioWorklet
- [listening-room](https://github.com/yksanjo/listening-room): p2p listening rooms, host a folder, friends join with a ticket
- [iroh-jam](https://github.com/yksanjo/iroh-jam): browser jam session, shared step sequencer over iroh-gossip
- [iroh-stem-sync](https://github.com/yksanjo/iroh-stem-sync): sync audio stems between machines over iroh

## AI pipelines, in Rust

- [tally](https://github.com/yksanjo/tally): fast, cached LLM evals with run diffs
- [seam](https://github.com/yksanjo/seam): dataset hygiene for LLM pipelines (schema validation, near-duplicate removal)
- [ripdoc](https://github.com/yksanjo/ripdoc): document extraction and chunking for RAG

## How I build

Local-first. No allocation on the audio path, with a test that proves it. Small dependency surfaces. Honest labels on prototypes.
