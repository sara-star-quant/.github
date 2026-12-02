# Sara Star Quant

Software that publishes its claims, evidence and limits.

We build encrypted network links, reproducible numerical computation, offline-first device software and verification gates for automated code changes. Each project states its scope. It also says what the project does not do.

One person maintains every project. Quantum-Go and KioskOps have had no independent security audit. No project holds a certification. See [Status](#status).

## Post-quantum network links

**[Quantum-Go](https://github.com/sara-star-quant/Quantum-Go)** is a pre-1.0 Go library and tunnel for long-lived data, against an attacker who records traffic now and tries to decrypt it with a quantum computer. A hybrid handshake, complete in one round trip, combines ML-KEM-1024 with X25519. Against a quantum computer only ML-KEM protects. X25519 covers a classical flaw in ML-KEM. The server authenticates by a pinned key, or both peers by a pre-shared key. No computational proof covers the combiner yet. We test the replay window and have not proven it. It gives no anonymity and does not hide traffic patterns.

It has a TCP transport and a UDP transport. `quantum-tunnel forward` wraps an existing TCP service with no code change. The plain hop to each endpoint stays unprotected, so keep it on loopback. It does not help services that already use TLS 1.3 with hybrid post-quantum key exchange. Documented fits, none field-tested yet: database and broker links between sites; bulk replication between clusters; legacy industrial links.

Evidence: the [wire specification](https://github.com/sara-star-quant/Quantum-Go/blob/main/docs/PROTOCOL.md), [conformance vectors](https://github.com/sara-star-quant/Quantum-Go/blob/main/testdata/conformance/README.md) that another implementation can check byte for byte, [symbolic ProVerif models and their limits](https://github.com/sara-star-quant/Quantum-Go/blob/main/docs/formal/README.md), the [threat model](https://github.com/sara-star-quant/Quantum-Go/blob/main/docs/technical/THREAT_MODEL.md), [scope and open work](https://github.com/sara-star-quant/Quantum-Go/blob/main/docs/SCOPE.md) and a [one-page guide](https://github.com/sara-star-quant/Quantum-Go/blob/main/docs/usage/PILOT.md). The review we would value most is independent analysis of how the combiner binds keys and ciphertexts.

## Reproducible numerics

**[oxfuse](https://github.com/sara-star-quant/oxfuse)** is an experimental Rust compiler for small float32 graphs, written in JSON or imported from a limited ONNX subset. On the CPU it returns the same output bits on every tested platform (Linux and Windows on arm64 and x86_64, macOS on arm64), so you can reproduce a result and check it bit for bit. The check ignores NaN sign and payload. macOS, Linux and Windows CI each reproduce a hash over all 2^32 `exp` and `Sigmoid` outputs. We measure the optional GPU backend per adapter and do not claim it is bit-exact. It is not for large models, training or speed-critical work. Its README names mature alternatives.

Evidence: a [claims table with reproduction commands](https://github.com/sara-star-quant/oxfuse/blob/main/docs/claims.md) and a statement of [who it is for and who it is not](https://github.com/sara-star-quant/oxfuse/blob/main/docs/use-cases.md).

## Mobile and connected devices

**[KioskOps SDK for Android](https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise)** keeps a managed device fleet recording through outages. It encrypts events at rest, validates them, screens them for personal data and hash-chains them. A server that holds a stored chain head can detect alteration, rollback and truncation after it. Truncation before a trust-on-first-use point is a documented limit ([secure design](https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/blob/main/docs/SECURE_DESIGN.md)). Its presets map controls to compliance frameworks and give no certification. Android today; the 1.7.0 release candidate adds an iOS preview.

**[filesigner-sdk-android](https://github.com/sara-star-quant/filesigner-sdk-android)** signs files offline with ECDSA P-256 keys that never leave the device's secure hardware.

## Verification gates for code changes

**[presence](https://github.com/sara-star-quant/presence)** checks what a coding assistant claims about its own changes. It keeps project context for Claude Code across sessions, records what happened to each change (reverts, amends, closed pull requests) and warns when you call a change done with no test or build since it. Stricter presets block the commit instead. It runs locally and makes no outbound calls by default. Its [signed receipts](https://github.com/sara-star-quant/presence/blob/main/docs/receipts.md) are experimental. **[presence-mcp](https://github.com/sara-star-quant/presence-mcp)** exposes the same context to other tools.

## Status

- **Activity:** Quantum-Go, oxfuse, KioskOps and presence get active development. presence-mcp and filesigner-sdk-android do not.
- **Maintenance:** one person maintains every project. presence documents its continuity plan in `GOVERNANCE.md`.
- **Review:** no independent security audit of Quantum-Go or KioskOps. Evidence is our own tests, models, vectors and fuzzing, linked per project. Quantum-Go's fixed security advisories are [published](https://github.com/sara-star-quant/Quantum-Go/security/advisories).
- **Licenses:** Apache-2.0, except KioskOps (source-available, BSL 1.1: production use unless you sell a competing product or service; each release converts to Apache-2.0 by January 1, 2032, [exact terms](https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/blob/main/LICENSE)).

## What you can check

- **Claims.** Each statement in our documentation points to a test, a measurement or a document, or says it has none. "Pre-1.0", "unaudited" and "experimental" mean exactly that.
- **Releases.** Quantum-Go, oxfuse and KioskOps publish checksums or signed build provenance. A [script](https://github.com/sara-star-quant/Quantum-Go/blob/main/scripts/release-verify.sh) verifies each Quantum-Go release.
- **Disclosure.** Report security issues through GitHub's private vulnerability reporting, which is on in every repository listed here.

Further repositories hold applied research notes and open analytical models on public data. [All repositories](https://github.com/sara-star-quant?tab=repositories).
