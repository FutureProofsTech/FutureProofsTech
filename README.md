# Future Proofs Tech
# Cryptography Research & Systems Architecture

Independent development and formal analysis of post-quantum cryptographic primitives and zero-knowledge proving systems. Focused on zero-dependency, constant-time, and adversarial-resilient implementations from first principles.

---

### Current Projects & Implementations

#### 1. [z0p — Zero-Knowledge STARK & IVC Stack](https://github.com/FutureProofsTech/z0p)
* **Architecture:** From-scratch, zero-dependency zero-knowledge proving stack implemented in 100% safe Rust. Utilizes binary tower fields, an NTT-friendly prime field, BLAKE3, and an arity-4 FRI polynomial commitment scheme.
* **Recursion:** Features a post-quantum, hash-folded Incrementally Verifiable Computation (IVC) mechanism.
* **Security & Performance:** Formally hardened against proof malleability and transcript-poisoning vectors via strict domain separation. Validated through an adversarial test suite covering 970+ hostile vectors (FRI surgery, leaf/node confusion, fold tampering) with zero panics. Prover runtime measures ~6.4s for 2²⁰ rows on a 16-core CPU.

#### 2. [CA-PQ — Post-Quantum Hybrid KEM Framework](https://github.com/FutureProofsTech/CA-PQ)
* **CA-PQ** is a post-quantum cryptography framework that refuses the usual trade-offs. Instead of choosing between battle-tested classical ECDH and larger post-quantum KEMs, it combines both—plus a deterministic chaotic-stream layer—under a single transcript, in a single dependency-free Rust tree where every primitive is hand-written and every claim is tested.
* **Two PQ profiles** (ML-KEM-768 at NIST level 3, ML-KEM-512 at level 1) feed two hybrid combiners alongside a hand-written X25519 leg.
* **The result** on commodity hardware: ∼17k PQ encapsulations per second, ∼2.7k hybrid pairs per second, 828–1 148-byte ciphertexts, zero third-party code.

#### 3. [HypG — Complete Post-Quantum Cryptographic Suite](https://github.com/FutureProofsTech/HypG)
* **HypG** is a from-scratch post-quantum cryptographic suite written in 100% safe Rust with zero dependencies: a Module-LWE key-encapsulation mechanism, BLAKE3-based hashing, ChaCha20 / keyed-BLAKE3 authenticated encryption (one-shot and streaming), and state-less hash-based signatures.
* **The suite** is a frozen research prototype (v1.0): every construction is implemented, deterministically tested, adversarially exercised, and fully gated in CI.


#### 4. [SiCaS — Side-Channel Attenuation & Leakage Assessment](https://github.com/FutureProofsTech/SiCaS)
* **SiCaS** helps engineers build and test software that is harder to attack by measuring the unintended power and electromagnetic signals a chip gives off while it runs, so weaknesses can be found before deployment. SiCaS is a safe Rust, zero runtime dependency workspace that combines first order Boolean-masked primitives and a masked ChaCha20 reference implementation with a leakage-assessment harness for TVLA, CPA, DPA, and timing analysis.

#### 5. [Sirus — Binary-Level x86-64 Code Virtualizer](https://github.com/FutureProofsTech/Sirus)
- **Architecture:** Post-compilation binary virtualizer for ELF64 and PE32+ images. Lifts a strict subset of x86-64 into a typed IR, flattens control flow, expands arithmetic via MBA identities, and compiles into a per-build randomized encrypted ISA executed by a freestanding `no_std`, zero-dependency, 100% safe Rust VM.
- **Hardening & Modes:** Enforces fail-closed binary translation, constant-time execution profiles, and an optional `unsafe` hardened boundary for anti-debug and self-integrity checks.

#### 6. [qWp — Versioned Post-Quantum Hash-Based Signature Family](https://github.com/FutureProofsTech/qWp)
- **Architecture:** From-scratch, zero-dependency post-quantum hash-based signature toolkit implemented in 100% safe Rust (`#![forbid(unsafe_code)]`) with a `no_std` cryptographic core. Built on in-tree BLAKE3 (256-bit and 512-bit modes) and hand-written Ed25519/SHA-512 primitives with strict version separation across all wire formats.
- **Profiles & Trade-offs:** Covers stateful WOTS/Merkle schemes (`QHS-1` through `QHS-3.1` with tree caching), stateless FORS/hypertree variants (`QHS-4` through `QHS-4.2` with parallel signing), a 512-bit-margin construction (`QHS-5`), an Ed25519 classical hybrid (`QHS-6`), and a verifier-only embedded profile (`QHS-E`) for constrained MCUs and bootloaders.
- **Verification & Evidence:** Backed by an evidence-first verification suite including 308 release tests, 20 adversarial attack groups, exhaustive signature bit sweeps, Kani/Creusot/Frama-C formal checks, ~47M libFuzzer runs, constant-time validation (`dudect` max `|t| ≤ 1.07`), and multi-hour soak runs.

#### 7. [VORB3 — VOLEitH/QuickSilver Post-Quantum Signature Scheme](https://github.com/FutureProofsTech/VORB3)

- **Architecture:** Compact, `no_std`, zero-dependency post-quantum signature library implemented in 100% safe Rust (`#![forbid(unsafe_code)]`) with no allocator. Combines a 15-round Rain-SP1 inversion permutation, GGM/Merkle vector commitments, QuickSilver batched multiplication proofs over 60 gates, and WH512 (64-byte wide BLAKE3).
- **Profiles & Performance:** Targets three fixed-size profiles — **SP-288/35** (default, 13,672-byte signatures, ≈140-bit quantum / 256-bit classical floor), **NIST Level 1+** (7,976 B), and **NIST Level 3+** (10,296 B). Achieves sub-5 ms signing and verification on compact profiles while fitting within a 32 KiB internal stack budget.
- **Verification & Evidence:** Cross-checked byte-for-byte against an independent Python reference model and frozen KATs, validated with 440M+ libFuzzer runs, mutation testing, Kani formal helper proofs, Miri, and constant-time checks (`dudect`). Accompanied by full academic white and yellow papers.

#### 8. [SK3W3R — Zero-Dependency Cryptographic & PQC Posture Scanner](https://github.com/FutureProofsTech/SK3W3R)

- **Architecture:** Live and offline cryptographic evidence scanner written in 100% safe Rust (`#![forbid(unsafe_code)]`) with zero third-party dependencies, built on a `no_std`, allocation-free cryptographic and parsing core (`sk3w3r-core`).
- **Protocol & Primitive Coverage:** Implements full handshakes and posture probes from first principles for TLS 1.0–1.3, DTLS 1.2/1.3, QUIC v1/v2, HTTP/3, ECH (HPKE), SSH, IKEv1/v2 (PSK and EAP-TLS), DNSSEC, DANE, and 14 STARTTLS protocols, alongside FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA) verification and hybrid key exchanges (`X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`).
- **Offline Forensics & Reporting:** Audits X.509 chains, PKCS#7/8/10/12, JKS, COSE/CBOR, JWT/JWK, OpenPGP, TPM quotes, PCAPs, OCI layouts, archives, and binary signatures (Authenticode, ELF, Mach-O, APK, RPM, DEB, Sigstore), emitting deterministic CycloneDX 1.6/1.7 CBOM, SARIF 2.1.0, SIEM, JSON, and HTML reports.
- **Verification & Status:** Pre-1.0 research/engineering baseline validated by 1,000+ deterministic unit/hostile-input tests, 64 end-to-end integration tests, OpenSSL 3.5 / Libreswan 5.4.1 interop vectors, and strict SSRF/bounds-checked egress controls.

#### 9. [0l0 — Post-Quantum Confidential Transfers on Lattice Proofs](https://github.com/FutureProofsTech/0l0)

- **Architecture:** From-scratch, zero-dependency post-quantum confidential-transfer stack implemented in 100% safe Rust (`#![forbid(unsafe_code)]`) with a `no_std`, allocation-free proof core (`sq-pq-core`). Combines 20×20 MLWE commitments over R_q = Z_q[X]/(X⁶⁴+1), R* short-preimage proofs, mixed-note proofs, Path-A range equations, and a live v9 chain/rollup settlement prototype (`sq-chain`).
- **Performance & Scaling:** Proves a 1-in-2-out transfer in **~2.87 ms** and verifies in **~1.48 ms** (~98.8 KB proof wire / ~135.8 KB live transaction) without general-purpose R1CS circuits or trusted setup, scaling up to **~3,784 TPS** (8-core CPU ceiling) and **~10,000+ settlement TPS** via compact (~96 B) rollup state diffs.
- **Verification & Evidence:** Backed by 278 release tests, Kani (14/14), Creusot (6/6 scalar proofs), AORAI+WP, Z3/Sage/SymPy algebraic checks, Loom concurrency models, `dudect` timing checks, 12.68M+ `libFuzzer` runs, and zero-missed `cargo-mutants` coverage, accompanied by full white and yellow papers.

#### 10. [RMD-Q — Post-Quantum KEM, Lattice Signatures & Two-Family Hybrid](https://github.com/FutureProofsTech/RMD-Q)

- **Architecture:** Compact post-quantum toolkit built around fixed-weight-secret module-LWE over $R_q = \mathbb{Z}_q[X]/(X^{256}+1)$ ($q = 3329$), implemented in strict, zero-dependency C90 with an AVX2 backend and a byte-exact Python reference. Ships a constant-time Fujisaki–Okamoto KEM, a lattice-only ML-DSA-shaped signature (`v5`, $q = 8380417$), and `HYB1` — an independent two-family composite pairing `v5` with round-3 `MAYO` under strict domain-separated envelopes.
- **Performance & Footprint:** AVX2 KEM beats OpenSSL 3.5.9 ML-KEM across all 9 cells (**10.2 / 8.0 / 10.5 µs** at 512), while the Cortex-M4 KEM core links at **7.3 KiB** with $\le 64\text{ B}$ streaming frames. `v5-512` signatures are **1,186 B** (~half ML-DSA-44) with **0.032 ms** verification; `HYB1-512` delivers a two-family signature in **1,653 B** (**0.064 ms** verify).
- **Verification & Honest Posture:** Gated by `bash run_all.sh` (`ALL_OK`), CBMC all-inputs proofs (14,000+ checks), Frama-C WP/EVA (2,459 goals), ASan/UBSan, Valgrind, 177M+ Atheris/libFuzzer runs, and `dudect`/Welch timing gates. Accompanied by full white and yellow papers, public break-me challenges (`L1–L4`), and transparent post-mortem records of earlier broken designs (`v3`/`v4` P0/P0.2 and K20 red-team findings).

---

### Project Support
Contributions to support independent, self-funded cryptographic research are accepted at the following sovereign addresses:
* **Ethereum (ETH / ERC-20):** `0xAE0ac3296f7b6DDc5921913DbdC5c80E119a1DC3`
* **Bitcoin (BTC):** `bc1qvd7yz2n7nnjumrygr0q77cr589sf6ztp6erl85`

