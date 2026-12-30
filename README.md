<div align="center">

<img src="https://raw.githubusercontent.com/pq-cybarg/pq-cybarg/main/assets/header.svg" alt="pq-cybarg — post-quantum cryptography · formal verification · opsec" width="100%" />

<br/>

**Post-quantum cryptography · machine-checked proofs · privacy & opsec tooling**

[![Live catalog](https://img.shields.io/badge/▸_live_project_catalog-pq--cybarg.github.io-5BE9E0?style=for-the-badge&labelColor=0a0e14)](https://pq-cybarg.github.io/)
[![Contact](https://img.shields.io/badge/contact-resistant@tuta.com-7FD1FF?style=for-the-badge&labelColor=0a0e14)](mailto:resistant@tuta.com)

![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=fff)
![Go](https://img.shields.io/badge/Go-2b3a4a?style=flat-square&logo=go&logoColor=fff)
![C](https://img.shields.io/badge/C-2b3a4a?style=flat-square&logo=c&logoColor=fff)
![Python](https://img.shields.io/badge/Python-2b3a4a?style=flat-square&logo=python&logoColor=fff)
![Kotlin](https://img.shields.io/badge/Kotlin-2b3a4a?style=flat-square&logo=kotlin&logoColor=fff)
![Lean 4](https://img.shields.io/badge/Lean_4-2b3a4a?style=flat-square)
![EasyCrypt](https://img.shields.io/badge/EasyCrypt-2b3a4a?style=flat-square)
![Coq](https://img.shields.io/badge/Coq-2b3a4a?style=flat-square)
![Z3 · TLA+ · Alloy](https://img.shields.io/badge/Z3_·_TLA+_·_Alloy-2b3a4a?style=flat-square)
![Move](https://img.shields.io/badge/Move-2b3a4a?style=flat-square)
![ML-KEM · ML-DSA · SLH-DSA](https://img.shields.io/badge/ML--KEM_·_ML--DSA_·_SLH--DSA-1f3b44?style=flat-square)

</div>

---

## `whoami`

I build **post-quantum security tooling that comes with its own proof of correctness.** The recurring pattern across this account: take a real-world security problem — messaging, on-chain signatures, a chain you can actually run, endpoint forensics, an LLM over untrusted files, a hostile network — implement it against the modern PQC suite (**ML-KEM**, **ML-DSA**, **SLH-DSA**, AES-256-GCM, SHA-3), and then **pin the part that matters to a machine-checked proof** (Lean 4, EasyCrypt, Coq, Gobra, F*) or a model checker (Z3/SMT, TLA+, Alloy) so the security claim is something you can verify, not just trust.

Everything here is **local-first, no-telemetry, opsec-conscious**.

> Most of this is experimental, pre-release, and explicitly **not audited or certified**. Where that's true, each repo says so loudly and states its real threat model up front.

**🔎 The live catalog autoupdates from the GitHub API — descriptions, README snippets, sites, and release downloads → [pq-cybarg.github.io](https://pq-cybarg.github.io/)**

---

## QRL 2.0

### 🧱 [qrl-popup-nodes](https://github.com/pq-cybarg/qrl-popup-nodes) · `Go` · [site ↗](https://pq-cybarg.github.io/qrl-popup-nodes/)
Rootless, hardened popup stack for a QRL 2.0 node.
- **What it does** — Packages `gqrl` + `qrysm` + a validator and an operator dashboard as **rootless, read-only** containers (seccomp, AppArmor, SELinux), with three variants side by side. It vendors pinned public artifacts from the QRL project. **Not affiliated with or endorsed by The QRL Foundation.**
- **Why it exists** — Standing up a post-quantum chain node should not mean a privileged, unreproducible compose file. The threat model and the two-builder reproducibility check are in the repo.

### 🌉 [arql](https://github.com/pq-cybarg/arql) · `JavaScript` · [site ↗](https://pq-cybarg.github.io/arql/)
Native USDC on Circle's Arc Testnet, minted on QRL 2.0 as a QRC-20.
- **What it does** — Locks native USDC on Arc and mints on **QRVM** (Hyperion contracts, ML-DSA-87 accounts, SLH-DSA attestation). Arc consensus is still elliptic-curve, so a QRVM-anchored **code seal** has to match before QRL mints. Settlement desk is the Pages site.
- **Why it exists** — A stablecoin path onto a post-quantum VM that does not pretend Arc's validator set is quantum-safe.

### ⏳ [zond-deadman-switch](https://github.com/pq-cybarg/zond-deadman-switch)
- **What it does** — A configurable **dead-man's-switch** of smart contracts for QRL's **Zond** chain: actions that fire if the owner stops checking in.
- **Why it exists** — "If I disappear" guarantees need a quantum-resistant settlement layer. *(Early-stage.)*

### 🗡️ [zRonin](https://github.com/pq-cybarg/zRonin)
- Reserved, early-stage repo (license only today) — placeholder for forthcoming QRL work.

---

## Post-quantum cryptography & machine-checked proofs

### 🛰️ [talkrypt](https://github.com/pq-cybarg/talkrypt) · `Rust`
Post-quantum, end-to-end-encrypted, forward-secret chat over Tor (CLI/TUI).
- **What it does** — Forward-secret sessions on the **CNSA 2.0** suite (ML-KEM-1024, ML-DSA-87, AES-256-GCM) in Rust, carried over Tor. The repo includes F* and EasyCrypt proofs plus Kani harnesses for hand-written models and the wire decoders, **not** for the full Rust implementation.
- **Why it exists** — A usable reference for *harvest-now-decrypt-later*-resistant messaging when you commit to that algorithm set. It is **not** FIPS-validated, **not** CSfC-accredited, **not** audited. The README says that before it says anything else.

### 🤖 [robobus-benchmarks](https://github.com/pq-cybarg/robobus-benchmarks) · [site ↗](https://pq-cybarg.github.io/robobus-benchmarks/)
Full-system benchmarks for a post-quantum real-time robotics bus.
- **What it does** — One portable script measures a nanosecond shared-memory bus, CNSA 2.0 key agreement (ML-KEM / ML-DSA), and DDS-Security. A missing backend is recorded as **SKIPPED**, so the same script runs on every platform.
- **Why it exists** — That stack spans nanoseconds to full handshakes. Collapsing it into one latency number is how benchmarks lie.

### 🔗 [sui-pq](https://github.com/pq-cybarg/sui-pq) · `Lean` · `Move`
FIPS-205 SLH-DSA verifier for the Sui blockchain, with a Lean 4 machine-checked spec.
- **What it does** — An **on-chain post-quantum signature verifier** (SLH-DSA / SPHINCS+, FIPS-205) in Sui Move, backed by a Lean 4 formalization and bytecode-equivalence proofs, inside a broad Sui workspace.
- **Why it exists** — Smart-contract platforms have no native post-quantum signatures. This puts a contract-layer verifier behind a machine-checked spec rather than tests alone.

### 🧮 [ml-adsa-site](https://github.com/pq-cybarg/ml-adsa-site) · `docs` · [site ↗](https://pq-cybarg.github.io/ml-adsa-site/)
ML-ADSA — a trapdoor-free, BLS-like **aggregate** signature that stays post-quantum.
- **What it does** — Public documentation for **ML-ADSA**: aggregate signatures over ML-DSA-87 (FIPS-204), machine-checked across **EasyCrypt, Coq, and Gobra**.
- **Why it exists** — Aggregate signatures today are dominated by BLS, which is not quantum-safe. This is a **defensive publication**. The implementation repo is private. This is the public record. Independent cryptanalysis is invited.

### ⚡ [fastgit](https://github.com/pq-cybarg/fastgit) · `C` · [⬇ v0.1.1](https://github.com/pq-cybarg/fastgit/releases/tag/v0.1.1)
A hash-agile Git implementation in C.
- **What it does** — SHA-256 by default, with SHA-384 (CNSA), SHA-3/SHAKE available. Loose objects and pack v2 read are interoperable with Git's layout. Smart HTTP/SSH, merge/rebase, and the io_uring path are still marked planned. `brew install pq-cybarg/fastgit/fastgit` via [homebrew-fastgit](https://github.com/pq-cybarg/homebrew-fastgit).
- **Why it exists** — Hash agility and measured throughput, with the unfinished parts labeled unfinished.

---

## Security · forensics · sandboxing

### 🧷 [digger](https://github.com/pq-cybarg/digger) · `Python` · [site ↗](https://pq-cybarg.github.io/digger/)
Cross-platform endpoint forensics suite that runs entirely on your machine.
- **What it does** — Collects artifacts into a **dual SHA-256 + SHA3-256 hash-chained** evidence store and runs detectors across the kill chain with local-LLM triage, emitting **ML-DSA-65-signed** reports. macOS/Linux/Windows.
- **Why it exists** — Responders need local forensics that don't phone home and can't be silently altered.

### 📦 [seck](https://github.com/pq-cybarg/seck) · `Rust`
Sandboxed-LLM file/project analyzer with a **machine-checked IO boundary**.
- **What it does** — Runs a local LLM (llama.cpp / Ollama / MLX) against a file or directory inside an OS sandbox (Landlock+seccomp+ns, Seatbelt, AppContainer, rootless podman). A Rust typestate keeps untrusted bytes out of `argv`, env, paths, URLs, and DNS, with a Lean 4 proof of that boundary for well-typed programs.
- **Why it exists** — "Analyze this untrusted file with an LLM" is a prompt-injection and exfiltration problem. The safe boundary is a compile-time guarantee.

### 📡 [tetherand](https://github.com/pq-cybarg/tetherand) · `Kotlin` · [site ↗](https://pq-cybarg.github.io/tetherand/) · [⬇ download v0.1](https://github.com/pq-cybarg/tetherand/releases/tag/v0.1)
Reverse-tethering, privacy-chain, and threat-detection app for Android.
- **What it does** — For hostile networks: **reverse-tethers** the phone through a laptop, routes through a self-composed privacy chain (WireGuard, Mullvad with PQ tunnels, Nym, Tor with the obfs4/meek/webtunnel/conjure stack), and detects IMSI catchers, evil-twin APs, BLE trackers, and permission drift. One switch for conference lockdown.
- **Why it exists** — At a conference the local cellular and Wi-Fi cannot be trusted.

### 🧪 [crucible](https://github.com/pq-cybarg/crucible) · `Python` · [site ↗](https://pq-cybarg.github.io/crucible/)
Local workbench for open-weight models: run, diagnose, edit, restore, benchmark.
- **What it does** — A local agent harness and GUI. It locates where a refusal lives in the weights and measures what a cut removes before anything is edited. llama.cpp serving, optional torch, optional LoRA retraining.
- **Why it exists** — You cannot responsibly change a guardrail you have not measured.

### 🎬 [aegisub-upgraded](https://github.com/pq-cybarg/aegisub-upgraded) · `C` · `Lua`
LLM-powered subtitling inside Aegisub, with the egress and key handling written down.
- **What it does** — Translate, condense, proofread, and rephrase on the selected lines, plus Whisper transcription, through a provider-agnostic client (Anthropic, OpenAI, or local Ollama / llama.cpp). API keys stay out of `argv` and off disk.
- **Why it exists** — Subtitle workflows are adopting LLMs without deciding where the text and the keys go.

### 🧰 [opengrok](https://github.com/pq-cybarg/opengrok) · `Rust`
Local open build of the Grok Build suite, with a Colibrì submodule for a local model backend.
- **What it does** — A checkout of the Apache-2.0 Grok Build tree, built so the open binary is a separate command from the commercial CLI. Colibrì stays an unmodified submodule.
- **Why it exists** — The open tree should run on its own, not only be described.

---

## Research · open data

### 🫧 [bubble-map](https://github.com/pq-cybarg/bubble-map) · `Python` · [site ↗](https://pq-cybarg.github.io/bubble-map/)
A **formally-verified** anatomy of the AI capital loop.
- **What it does** — Forensic analysis of the circular funding among the major AI/compute firms. The falsifiable core is checked with **Tarjan SCC, Z3/SMT, TLA+, and Alloy**. Proof, evidence, and speculation stay in separate layers. Dashboard, globe, and a server-less poll.
- **Why it exists** — "AI bubble" claims are usually vibes. `bash run_all.sh` reproduces the checked core.

### 🗺️ [weak-intel](https://github.com/pq-cybarg/weak-intel) · [site ↗](https://pq-cybarg.github.io/bubble-map/weak.intel/)
Dual-use map of the cyber and operator landscape. Companion to bubble-map.
- **What it does** — One stack, two faces: cryptography, intrusion sets, crime, defenders, and collection surfaces, plus cryptographically relevant quantum computers. Z3/TLA+ checks are labeled **proven**. Public-record claims are labeled **evidenced**. The rest stays speculation. Reproduce with `bash run_all.sh`.
- **Why it exists** — A CRQC reprices harvested RSA/ECC ciphertext and classical signatures. That claim is only useful if the proved part is not mixed with the sourced part.

### ⚖️ [lawnavi](https://github.com/pq-cybarg/lawnavi) · [site ↗](https://pq-cybarg.github.io/lawnavi/)
A plain-English map of United States law, plus a legal Theory Builder.
- **What it does** — One self-contained page: federal, state, local, territorial, and tribal structure, procedure, and schools of interpretation, with import/export to Akoma Ntoso, LegalRuleML, AIF, and IRAC. Optional localhost sidecar for a PQC-encrypted matter vault. **No third-party requests.** Educational information only. **Not legal advice.** The author is not a lawyer.
- **Why it exists** — A map of the system that runs offline and says, in the first screen, that it is not the practice of law.

---

<details>
<summary><b>Forks &amp; community contributions</b></summary>

- [qrl-ecosystem-index](https://github.com/pq-cybarg/qrl-ecosystem-index) — contributions to the QRL ecosystem project index.
- [opentitan](https://github.com/pq-cybarg/opentitan) — open silicon root of trust.
- [faiss](https://github.com/pq-cybarg/faiss), [sglang](https://github.com/pq-cybarg/sglang), [x-algorithm](https://github.com/pq-cybarg/x-algorithm) — local forks of search, serving, and ranking code.
- [heretic](https://github.com/pq-cybarg/heretic), [scarlet-fork](https://github.com/pq-cybarg/scarlet-fork), [neurocraft-fly-public](https://github.com/pq-cybarg/neurocraft-fly-public), [Digital_twin_brain-open](https://github.com/pq-cybarg/Digital_twin_brain-open), [claude-code](https://github.com/pq-cybarg/claude-code).

</details>

---

<div align="center">

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=pq-cybarg&layout=compact&hide_border=true&bg_color=0a0e14&title_color=5BE9E0&text_color=9fb4c7&langs_count=10)

**Defensive security · post-quantum readiness · proofs over promises.**
Independent cryptanalysis and review are invited — `resistant@tuta.com`

</div>

If you would like to buy me a coffee to support my work, I accept QRL to the following donor address (not mixed with personal funds): Q020700dd819e151f7b21bbd7c6565f894057f8fe7b6d0bb819bdb4bf55a55f0604d7addc2da1c5
