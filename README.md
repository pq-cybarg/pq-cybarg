<div align="center">

<img src="https://raw.githubusercontent.com/pq-cybarg/pq-cybarg/main/assets/header.svg" alt="pq-cybarg — post-quantum cryptography · formal verification · opsec" width="100%" />

<br/>

**Post-quantum cryptography · machine-checked proofs · privacy & opsec tooling**

[![Live catalog](https://img.shields.io/badge/▸_live_project_catalog-pq--cybarg.github.io-5BE9E0?style=for-the-badge&labelColor=0a0e14)](https://pq-cybarg.github.io/)
[![Contact](https://img.shields.io/badge/contact-resistant@tuta.com-7FD1FF?style=for-the-badge&labelColor=0a0e14)](mailto:resistant@tuta.com)

![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=fff)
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

I build **post-quantum security tooling that comes with its own proof of correctness.** The recurring pattern across this account: take a real-world security problem — messaging, on-chain signatures, endpoint forensics, running an LLM over untrusted files, surviving a hostile network — implement it against the modern PQC suite (**ML-KEM**, **ML-DSA**, **SLH-DSA**, AES-256-GCM, SHA-3), and then **pin the part that matters to a machine-checked proof** (Lean 4, EasyCrypt, Coq, Gobra) or a model checker (Z3/SMT, TLA+, Alloy) so the security claim is something you can verify, not just trust.

Everything here is **local-first, no-telemetry, opsec-conscious** — including the tool that manages the identities these repos are pushed under.

> Most of this is experimental, pre-release, and explicitly **not audited or certified**. Where that's true, each repo says so loudly and states its real threat model up front.

**🔎 Browse everything with live descriptions, README snippets and download links → [pq-cybarg.github.io](https://pq-cybarg.github.io/)**

---

## Post-quantum cryptography & machine-checked proofs

### 🛰️ [talkrypt](https://github.com/pq-cybarg/talkrypt) · `Rust`
Post-quantum, end-to-end-encrypted, forward-secret chat over Tor (CLI/TUI).
- **What it does** — Establishes forward-secret sessions secured with the **CNSA 2.0** suite (ML-KEM-1024 key exchange, ML-DSA-87 signatures, AES-256-GCM) in pure Rust, and carries them over Tor from a terminal client.
- **Why it exists** — A usable reference for *harvest-now-decrypt-later*-resistant messaging when you commit fully to the CNSA 2.0 algorithm set and a CSfC-style layered architecture — with the limits (not FIPS-validated, not accredited, not audited) stated up front instead of oversold.

### 🔗 [sui-pq](https://github.com/pq-cybarg/sui-pq) · `Lean` · `Move`
FIPS-205 SLH-DSA verifier for the Sui blockchain, with a Lean 4 machine-checked spec.
- **What it does** — An **on-chain post-quantum signature verifier** (SLH-DSA / SPHINCS+, FIPS-205) written in Sui Move, backed by a Lean 4 formalization and bytecode-equivalence proofs — shipped inside a broad Sui workspace (SDK, wallets, Walrus, Seal, DeepBook, zkLogin, oracles, bridge, and contract-layer PQ authorization primitives).
- **Why it exists** — Smart-contract platforms have no native post-quantum signatures; this demonstrates a contract-layer PQ verifier whose correctness is *machine-checked* rather than merely tested, so a chain can gate value behind quantum-resistant signatures today.

### 🧮 [ml-adsa-site](https://github.com/pq-cybarg/ml-adsa-site) · `docs` · [site ↗](https://pq-cybarg.github.io/ml-adsa-site/)
ML-ADSA — a trapdoor-free, BLS-like **aggregate** signature that stays post-quantum.
- **What it does** — Publishes the documentation for **ML-ADSA**: a trapdoor-free aggregate signature over ML-DSA-87 (FIPS-204) that compresses many signers into one short signature like BLS, but post-quantum — machine-checked across **EasyCrypt, Coq, and Gobra**.
- **Why it exists** — Aggregate signatures today are dominated by BLS, which is *not* quantum-safe. This is a **defensive publication** of a PQ alternative, inviting independent cryptanalysis. (Implementation repo is private; this is the public record.)

---

## Security · forensics · sandboxing

### 🧷 [digger](https://github.com/pq-cybarg/digger) · `Python` · [site ↗](https://pq-cybarg.github.io/digger/)
Cross-platform endpoint forensics suite that runs entirely on your machine.
- **What it does** — Collects artifacts, stores them in a **dual SHA-256 + SHA3-256 hash-chained** evidence store, and runs **32 detectors** (a defensive mirror of every offensive kill-chain phase) with local-LLM triage — emitting **ML-DSA-65-signed** evidence and reports. 337 tests; macOS/Linux/Windows.
- **Why it exists** — Responders need defensible, court-credible local forensics that don't phone home and can't be silently altered. Codified ethics + PQ-signed chain-of-custody make the output trustworthy with zero cloud dependency.

### 📦 [seck](https://github.com/pq-cybarg/seck) · `Rust`
Sandboxed-LLM file/project analyzer with a **machine-checked IO boundary**.
- **What it does** — Runs a local LLM (llama.cpp / Ollama / MLX) against a file or directory inside an OS-level sandbox (Landlock+seccomp+ns, Seatbelt, AppContainer, rootless podman), with a Rust **typestate** that statically prevents untrusted bytes from ever reaching `argv` / `env` / paths / URLs / DNS — plus a **Lean 4 proof** that the boundary holds for every well-typed program. No network egress during analysis.
- **Why it exists** — "Analyze this untrusted file with an LLM" is a prompt-injection and exfiltration minefield; seck turns the safe boundary into a compile-time *and* machine-checked guarantee.

### 📡 [tetherand](https://github.com/pq-cybarg/tetherand) · `Kotlin` · [site ↗](https://pq-cybarg.github.io/tetherand/) · [⬇ download v0.1](https://github.com/pq-cybarg/tetherand/releases/tag/v0.1)
Reverse-tethering, privacy-chain, and threat-detection app for Android.
- **What it does** — Built for hostile networks (e.g. security conferences): **reverse-tethers** the phone through a laptop; routes traffic through a **self-composed privacy chain** (WireGuard, Mullvad with PQ tunnels + DAITA, Nym's Sphinx mixnet, Tor with the full obfs4/meek/webtunnel/conjure bridge stack); **detects** IMSI catchers, evil-twin APs, BLE trackers and permission drift; and offers a one-toggle **conference lockdown** with attestation snapshot, honeypot, tamper-watcher and an incident-response runbook.
- **Why it exists** — At a conference the local cellular/Wi-Fi can't be trusted. This puts reverse-tethering, post-quantum VPN chaining, and on-device threat detection behind a single hardening switch.

### 🎬 [aegisub-upgraded](https://github.com/pq-cybarg/aegisub-upgraded) · `C++` · `Lua`
LLM-powered subtitling built into the Aegisub editor — with a security/opsec audit.
- **What it does** — Adds native **Translate / Condense / Proofread / Rephrase** commands to Aegisub via a provider-agnostic client (Anthropic, OpenAI, and local **Ollama / llama.cpp** for zero data egress), with the request/response core unit-tested. Ships with a full **security, opsec & cryptography audit**: hardened/verified TLS, API keys kept out of `argv` and off disk, and a documented non-PQ-TLS finding plus the CRC-32 cache keys identified as the **SHA-3 drop-in** candidates.
- **Why it exists** — Subtitle and fansub workflows are adopting LLMs with little thought to where the text and the API keys actually go. This is a usable, local-first integration whose threat model — data egress, key handling, transport crypto — is written down and addressed rather than ignored.

---

## Opsec tooling

### 🔐 [ghidbar](https://github.com/pq-cybarg/ghidbar) · `Shell`
The multi-identity GitHub safety tool — **this profile was published with it.**
- **What it does** — `ghid` is a CLI that forces identity-aliased SSH URLs (`git@github-<id>:owner/repo`), **locks a repo to one identity** via a pre-push hook, verifies the identity GitHub *actually* sees, and rewrites remotes; `ghidbar` is a macOS menu-bar companion showing the current repo's bound identity.
- **Why it exists** — GitHub authenticates SSH by **key fingerprint**, not the cosmetic `User` field — so a machine with several identities will silently push under the wrong account. ghid makes that mistake impossible.

---

## Research · open data

### 🫧 [bubble-map](https://github.com/pq-cybarg/bubble-map) · `Python` · [site ↗](https://pq-cybarg.github.io/bubble-map/)
A **formally-verified** anatomy of the AI capital loop.
- **What it does** — A forensic analysis of the circular funding among the major AI/compute firms, with the falsifiable core proven by four independent engines (**Tarjan SCC, Z3/SMT, TLA+, Alloy**), layered claims that keep *proof* separate from *evidence* separate from *speculation*, an interactive dashboard + globe, and a transparent server-less poll.
- **Why it exists** — "AI bubble" claims are usually vibes. This pins the structural core to machine-checked proofs and open data anyone can reproduce with `bash run_all.sh`.

---

## QRL / Zond (post-quantum chain)

### ⏳ [zond-deadman-switch](https://github.com/pq-cybarg/zond-deadman-switch)
- **What it does** — A configurable **dead-man's-switch** system of smart contracts for QRL's **Zond** (post-quantum) chain: actions that fire automatically if the owner stops checking in.
- **Why it exists** — Key-recovery and "if I disappear" guarantees need a quantum-resistant settlement layer; QRL Zond provides one. *(Early-stage.)*

### 🗡️ [zRonin](https://github.com/pq-cybarg/zRonin)
- Reserved, early-stage repo (license only today) — placeholder for forthcoming QRL/Zond work.

---

<details>
<summary><b>Forks &amp; community contributions</b></summary>

- [qrl-ecosystem-index](https://github.com/pq-cybarg/qrl-ecosystem-index) — contributions to the QRL ecosystem project index.
- [claude-code](https://github.com/pq-cybarg/claude-code) — fork.

</details>

---

<div align="center">

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=pq-cybarg&layout=compact&hide_border=true&bg_color=0a0e14&title_color=5BE9E0&text_color=9fb4c7&langs_count=10)

**Defensive security · post-quantum readiness · proofs over promises.**
Independent cryptanalysis and review are invited — `resistant@tuta.com`

</div>

If you would like to buy me a coffee to support my work, I accept QRL to the following donor address (not mixed with personal funds): Q020700dd819e151f7b21bbd7c6565f894057f8fe7b6d0bb819bdb4bf55a55f0604d7addc2da1c5
