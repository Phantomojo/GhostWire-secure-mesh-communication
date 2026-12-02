# GhostWire Architecture & Security Audit

**Audit date:** 2026-12-02  
**Repository:** [Phantomojo/GhostWire-secure-mesh-communication](https://github.com/Phantomojo/GhostWire-secure-mesh-communication)  
**Audited branch:** `main`  
**Audited commit:** `59db181f0e1f7891ec9277629fbe0dae97bc623f` (2026-11-24)  
**Method:** Static source inspection through the GitHub repository. No local build, runtime deployment, penetration test, or test-suite execution was performed. Findings below distinguish source-level evidence from runtime claims.

---

## 1. Executive assessment

**Recommendation: refactor, do not restart. Prefer direction B: make GhostWire a transport-independent secure messaging and delivery protocol/engine, rather than trying to own a complete standalone mesh networking stack.**

GhostWire already contains meaningful engineering: a Rust/libp2p mesh implementation, multiple transport integrations, Sphinx packet handling, a hybrid classical/post-quantum encryption path, a custom ratchet implementation, DTN concepts, and a broad set of integration-test files.

The central issue is not lack of code. It is that several important pieces exist in parallel or are only partially connected to the production path. In particular:

1. The active DTN path has an incompatible node-ID derivation between local node identity and destination identity.
2. The active DTN store is in-memory, and the inbound synchronization path does not reconstruct and persist complete received bundles.
3. The codebase has overlapping DTN and Sphinx implementations, creating maintenance and integration ambiguity.
4. The custom Double Ratchet exists, but source inspection did not find it initialized in the normal production runtime path.
5. Some transport integrations are real, while others are scaffolding or incomplete.
6. AI routing artifacts are absent from the tracked repository and the model/training/runtime feature schemas do not align.
7. CI and test files exist, but the audited commit had failed workflow runs and some test/harness claims are weaker than their names suggest.

This is a substantial refactoring and verification task, not a reason to discard the project.

## 2. Repository structure and dependency picture

The repository contains approximately 876 tracked files. Major areas include:

- `ghostwire/`: 340 files; main Rust application and runtime.
- `docs/`: 193 files.
- `website-next/`: 115 files.
- `scripts/`: 47 files.
- `src-tauri/`: 43 files.
- `webui/`: 35 files.
- `ghostwire-libs/`: 23 files; separate Rust library workspace.

There are separate Rust workspaces for the main application and `ghostwire-libs`. This is workable, but dependency ownership needs to be made explicit.

### Duplicate / parallel implementations

- The main application manifest uses published crates.io dependencies such as `ghostwire-dtn = "0.1"` and `sphinx-rs = "0.1"`; local path dependencies are commented out.
- The active `Core` runtime constructs and uses the internal `crate::core::dtn::epidemic::DtnStore`, rather than the separate `ghostwire-libs/crates/ghostwire-dtn` crate.
- There is a separate `sphinx-rs` crate as well as internal Sphinx routing code under `core/routing/sphinx.rs`.

**Implication:** choose one canonical implementation for each protocol responsibility. Avoid maintaining two DTN stores or two Sphinx abstractions unless their roles are deliberately distinct and documented.

### Cargo features

The default feature set includes `web`, `cli`, `mesh`, `security`, `qr`, `reticulum`, `bluetooth`, and `wifi`. Several are empty feature declarations (`web=[]`, `cli=[]`, `mesh=[]`, `security=[]`, `qr=[]`, `wifi=[]`). `meshtastic` is optional and not enabled by default.

An empty feature flag is not itself proof that the named capability is implemented or compiled into a working integration. Feature names should accurately describe what they gate.

## 3. Networking and transport layer

### libp2p mesh

The main mesh implementation configures real libp2p Swarm behaviours, including TCP, QUIC, WebSocket, relay, Gossipsub, Kademlia, mDNS, Identify, AutoNAT, DCUtR, ping, and request-response.

The QUIC listener has graceful-degradation handling when binding fails. QUIC is not redundantly wrapped in Noise.

### Routing limitations

- `MeshTransport::find_route()` currently returns a direct route (`vec![target_node]`) when the target is present in topology.
- The source comment identifies multi-hop pathfinding as unimplemented.
- Separately, the Gossipsub direct-message handler can relay live messages between peers while tracking hop count and a maximum-hop limit.

These are different capabilities: live forwarding while peers are online is not equivalent to durable store-carry-forward delivery across offline periods.

### Sphinx

Sphinx is not merely an unused library in the tree: it is integrated into the mesh path, with a subscribed topic, an outgoing Sphinx attempt before direct DM delivery, incoming packet handling, and a mix queue.

That integration should be retained and audited as a distinct privacy layer. Its existence does not, by itself, establish strong anonymity, resistance to traffic analysis, or a complete mix network. Those properties require a separate threat-model and implementation review.

### WebRTC

The WebRTC implementation is incomplete:

- There is no proper listener creation path.
- Certificates are regenerated on restart.
- STUN probes do not demonstrate a functioning WebRTC data channel.

Do not advertise WebRTC as a production-ready transport based on the current source.

### Bluetooth LE

The BLE code includes scanning, GATT service definitions, connection, TX writes, and RX subscription setup. However:

- `send_ble_data()` can return `Ok` when the peer is disconnected while only logging that data was queued.
- No actual durable queue was identified behind that behaviour.
- A complete RX notification consumption and verified bidirectional message path was not established during inspection.

Treat BLE as partial integration until end-to-end tests prove bidirectional delivery, reconnect behaviour, and persistence.

### Wi-Fi and Meshtastic

- No dedicated Wi-Fi Direct adapter was identified. TCP/QUIC operating over a Wi-Fi interface is not the same thing as a Wi-Fi Direct mesh integration.
- Meshtastic support is an optional feature flag, but no dedicated Meshtastic source module was identified in the inspected tree.

### Reticulum

A separate Reticulum adapter and integration-test files exist. Reticulum should be treated as an existing transport/network substrate to interoperate with, not a system GhostWire needs to recreate.

## 4. DTN and routing: highest-priority correctness issues

This is the most important architectural area to repair before adding features.

### 4.1 Incompatible node identity derivation

The current source derives identity in two incompatible ways:

1. `Core::new` creates the local DTN node ID from the first 32 bytes of `identity_for_fields.id`.
2. `Identity` creates `id` as a random UUID string using `uuid::Uuid::new_v4().to_string()`.
3. When creating a DTN bundle in `mesh.rs`, the destination is calculated as `BLAKE3(recipient.to_string().as_bytes())`, where `recipient` is a libp2p PeerId.

These are not the same derivation. The DTN destination comparison and local-delivery matching are therefore undermined by an identifier mismatch.

**Required repair:** define one canonical, stable GhostWire node identity. Specify how it is cryptographically bound to the authenticated transport identity (such as a libp2p PeerId), and use a single documented mapping everywhere. Do not derive a node ID by truncating a UUID string in one place and hashing a PeerId in another.

### 4.2 Active DTN store is not durable

The internal `DtnStore` uses an in-memory `Arc<RwLock<HashMap<[u8;32], DtnBundle>>>`. The Core constructs a new instance on startup. This means bundles in that store do not survive process restart.

A separate Sled-backed `MailboxStore` exists and is used for origin-side local durable queueing. That is useful, but it is not equivalent to network-wide durable relay custody by intermediate nodes.

### 4.3 Incoming DTN synchronization does not complete the DTN lifecycle

The inspected `handle_dtn_sync()` path:

- exchanges synchronization handshakes over a Gossipsub topic;
- sends `bundle.payload.clone()` on the DM topic rather than a complete serialized DTN bundle envelope;
- did not show an inbound path that reconstructs the complete bundle metadata and persists the received bundle into the DTN store for later forwarding.

The ordinary DM handler can relay live messages, but that should not be conflated with receiving, validating, storing, and forwarding a durable DTN bundle.

### 4.4 Spray-and-Wait copy accounting is not enforced in the forwarding path

The internal DTN code contains Spray-and-Wait-related logic, including `split_copies()`. However, the inspected `on_encounter()` forwarding path clones bundles without invoking that copy-splitting logic. The intended copy-count policy is therefore not enforced by that path.

### 4.5 Buffer accounting defects

In the internal `DtnStore`:

- `store()` increments buffer-byte accounting before inserting into the HashMap; replacing an existing CID does not subtract the old size.
- `purge_expired()` and `drain_local_deliveries()` remove bundles without decrementing the buffer-byte counter.

This can make reported buffer use diverge from actual stored data.

### 4.6 Sync identity and response handling

- `handle_dtn_sync()` accepts an application-level handshake `node_id` without binding it to the authenticated Gossipsub `message.source`. This creates an identity-spoofing / routing-score-poisoning risk.
- Handshake responses are broadcast on the same global sync topic rather than sent directly to the authenticated source. Other subscribers may process and respond, creating unnecessary amplification and possible feedback behaviour.
- A clear freshness / replay policy was not identified in the inspected path.

### 4.7 DTN concepts present, end-to-end DTN not yet proven

The internal DTN code includes PRoPHET-style delivery probability tables and transitivity, Bloom-filter concepts, and Spray-and-Wait concepts. The presence of those algorithms in source is not proof that the full durable delivery lifecycle works in the application.

**Minimum proof test:** three nodes A, B, and C. A sends to C while C is offline; B receives and durably stores the complete bundle; B restarts; C later reconnects; B forwards; C validates and acknowledges; duplicates are suppressed; expiry and buffer accounting remain correct. Repeat with partitions, peer churn, and publish failures.

## 5. Cryptography and identity

### 5.1 Hybrid encryption path

`EncryptionManager::generate_hybrid_key_pair()` creates:

- Ed25519 signing keys;
- X25519 key material;
- ML-KEM-768 key material.

The public-key layout is 32 + 32 + 1184 = 1248 bytes.

The inspected v3 `encrypt_message()` path actually calls ML-KEM-768 encapsulation, combines the KEM shared secret with ECDH-derived session material through HKDF, encrypts using XChaCha20-Poly1305, and signs the ciphertext plus the PQ ciphertext. The corresponding decryption path performs ML-KEM decapsulation.

Therefore ML-KEM is used in that v3 path; it is not merely an unused dependency. This is still not a claim that the construction has been independently audited or formally verified.

### 5.2 Double Ratchet

A v4 custom Double Ratchet exists in `core/double_ratchet.rs`, using X25519, HMAC-SHA256 root/chain-key derivation, XChaCha20-Poly1305, message counters, and skipped-message keys.

However:

- `init_ratchet_session()` exists, but no production call site was found in the normal runtime path.
- The mesh send path chooses ratchet encryption only when a session already exists.
- The v4 serialized ratchet header is placed in the field named `pq_key`, overloading a field that has a different meaning in the v3 hybrid-KEM format.
- `vodozemac = "0.11"` is in the manifest, but the active manager imports the local ratchet implementation rather than vodozemac.
- `crypto_machine.rs` appears to be a prototype outside the active Core module graph.

Do not describe the Double Ratchet as active in normal production messaging until session establishment, persistence, and end-to-end runtime use are demonstrated.

### 5.3 Peer-key binding issue

In `handle_handshake`, the key is stored under the authenticated transport `peer_id` and also under `msg.sender.clone()`, which is an application-provided alias. The source contains a security comment warning against storing under `msg.sender`, but the preceding insertion remains.

`add_peer_key` marks a key unverified and refuses to overwrite an existing key, while the encryption path does not appear to require the verified flag.

This is an identity/key-binding and first-key-pinning concern. It should be corrected and tested; this source finding alone is not proof of an exploitable man-in-the-middle attack.

### Crypto recommendations

- Define one authenticated identity-to-transport-key binding.
- Remove untrusted aliases as key-store authorities.
- Make verification state a hard precondition for sensitive operations where appropriate.
- Separate v3 hybrid-KEM envelopes from v4 ratchet headers with explicit versioned types.
- Add test vectors, replay tests, key rotation tests, session persistence tests, and independent cryptographic review.
- Avoid expanding a custom cryptographic protocol until its lifecycle and threat model are clearly specified.

## 6. AI routing and model readiness

The tracked tree did not contain the model artifacts expected by the inspected runtime paths, including:

- `models/mesh_anomaly_detector.json`
- `models/anomaly_detector.json`
- `models/ghostwire_routing.onnx`
- `models/gnn_routing/gnn_routing.onnx`
- `models/gnn_routing/node_embeddings.json`

The runtime degrades to `None` when model loading fails, so these models are not available in a normal checkout based on the audited tree.

Other findings:

- The expected `embed_topology.py` path under `models/scripts/` was not tracked.
- Inspected training scripts use differing input schemas: 5, 6, and 8 features, while the Rust runtime declares 9.
- External datasets needed to reproduce training were absent.
- The GNN `NodeIdMapper` maps PeerIds to indices in discovery order, while embeddings appear tied to a fixed training topology. Without stable identity mapping, those indices may not refer to the intended nodes.
- `GemmaClient` is initialized empty in a `OnceLock`; no production initialization/use was found.
- ONNX routing is called through an explicit anomaly-check path, not established as an automatic route-decision system.
- `RoutingClassifier::select_next_hop` uses heuristic weights such as RSSI, latency, packet loss, and trust. PRoPHET is implemented separately in the DTN code.

**Recommendation:** make deterministic, explainable routing the baseline. Treat GNN/anomaly models as optional experiments until a reproducible dataset, stable node mapping, training pipeline, versioned model artifacts, and benchmark results exist. Do not put a generative model in the latency-sensitive forwarding path without a compelling measured reason.

## 7. Tests, CI, and operational maturity

The repository contains meaningful test files, including:

- `node_to_node.rs`
- `delivery_rate.rs`
- `connection_churn.rs`
- `duplicate_delivery.rs`
- `quic_transport.rs`
- `reticulum_integration.rs`
- `pairing_survives_disconnect.rs`
- `mesh_supervision.rs`
- `protocol_integration.rs`
- `crypto_tests.rs`
- `persistence_honesty.rs`
- `transport_honesty.rs`

But test-file existence is not proof of successful execution. For example, `tests/ai_routing_tests.rs` includes a tautological assertion, `assert!(result.is_ok() || result.is_err())`, which cannot fail based on the result.

The GitHub Actions workflow includes tests, formatting/linting, audit, and coverage-related steps. However, `cargo audit || true` and `continue-on-error: true` make some security/coverage checks non-blocking.

For the audited commit, the following workflow runs were reported as failed:

| Workflow | Run ID |
|---|---:|
| Rust CI | 45424944129 |
| Benchmarks | 45424944180 |
| Gitleaks | 45424944533 |
| Release-plz | 45424944288 |
| Auto version | 45424944166 |
| Main push | 45424943650 |

The underlying job logs were not available during this audit, so no cause is attributed. In particular, a failed Gitleaks workflow is not by itself proof that a secret was exposed.

The Proving Ground documentation references `raw-logs.sh`, `chaos.sh`, `mesh-health.sh`, and `preflight.sh`, but those scripts were not found in the inspected recursive tree.

The Docker mesh test compose file has apparent harness issues: a placeholder PeerId for node A, node A and node B on different Docker networks, and build/source paths that need validation. It should not be treated as a proven multi-node test environment until repaired and executed.

**Audit limitation:** no `cargo test`, build, benchmark, live network test, or exploit validation was run for this report. The report is a static source audit of the specified commit.

## 8. Competitive and architectural positioning

Generic decentralized messaging, encrypted communication, and store-and-forward are not empty markets.

- **Reticulum + LXMF:** Reticulum provides a transport-agnostic networking stack with path discovery and transport nodes; LXMF provides a messaging format and propagation-node store-and-forward model.
- **Briar:** combines Bluetooth, Wi-Fi, and Tor for private communication; its mailbox and forum mechanisms address offline/indirect delivery in specific ways.
- **Meshtastic:** provides mesh messaging over radio with its own packet and relay model.
- **IETF Bundle Protocol v7 (RFC 9171) and BPSec (RFC 9172):** establish standards for delay/disruption-tolerant bundle transport and security.

The implication is important: GhostWire should not claim novelty merely because it combines decentralized messaging, encryption, and offline forwarding.

A more defensible niche is a **Rust-native, embeddable, application-independent secure delivery protocol/engine** that can operate over multiple existing transports, with strong durable-delivery semantics, authenticated identity, clear security properties, and a usable SDK.

## 9. Direction B: what GhostWire becomes

Direction B does **not** mean GhostWire stops being a protocol.

It means GhostWire stops trying to own every layer of the network stack. It becomes a transport-independent secure messaging and delivery protocol, with adapters to carry its packets over other networks.

A useful separation:

1. **GhostWire protocol layer:** canonical node identity, versioned message/bundle envelope, cryptographic identity binding, encryption metadata, expiry, acknowledgements, duplicate suppression, delivery receipts, and policy.
2. **Delivery engine:** durable storage, custody, forwarding decisions, retries, quotas, expiry, deduplication, and restart recovery.
3. **Transport adapters:** libp2p, Reticulum, Bluetooth LE, Meshtastic/radio, and ordinary IP links where supported.
4. **Application SDK/API:** let applications send and receive GhostWire messages without needing to understand the underlying transport.

The protocol must specify its wire format and state machine independently of any one transport. A transport adapter should carry opaque, versioned GhostWire envelopes and report transport events; it should not redefine message identity or delivery semantics.

### Naming and claims

A careful description would be:

> **GhostWire is an open, transport-independent secure messaging and delay-tolerant delivery protocol, implemented in Rust, with adapters for heterogeneous networks.**

Use that as the target description, not as a claim that the current implementation already meets every requirement. Until the DTN lifecycle and identity binding are repaired and tested, describe the current state as an experimental implementation/prototype.

## 10. Keep, refactor, defer, remove

| Area | Recommendation | Reason |
|---|---|---|
| Rust codebase | Keep | No evidence that a language rewrite solves the core problems |
| libp2p integration | Keep as an adapter | Existing functional networking substrate |
| Reticulum integration | Keep and deepen | Reuse a mature existing network substrate |
| Internal DTN implementation | Refactor/consolidate | Correct identity, persistence, bundle lifecycle, custody, and accounting |
| Duplicate DTN crate | Choose one canonical implementation | Reduce drift and ambiguous ownership |
| Sphinx integration | Keep isolated; audit claims | Useful privacy layer, but anonymity claims need validation |
| v3 hybrid crypto | Preserve behind versioned interfaces; audit | ML-KEM is used in source, but construction is not independently verified |
| Custom Double Ratchet | Defer production claims until session lifecycle is wired and reviewed | No production initialization path found |
| BLE | Keep experimental until end-to-end bidirectional tests pass | Queue and RX lifecycle gaps |
| WebRTC | Defer | Listener/certificate/data-channel path incomplete |
| Wi-Fi Direct | Do not claim yet | Dedicated adapter not found |
| Meshtastic | Treat as future adapter until implementation is present | Feature flag alone is not integration |
| AI/GNN/Gemma routing | Defer | Missing artifacts and inconsistent pipeline |
| Deterministic routing | Prioritize | Required foundation for reliable delivery |

## 11. Recommended implementation sequence

### Phase 0 — Establish a trustworthy baseline
- Pin the exact audited commit and record a clean build/test baseline.
- Repair CI so security checks and tests cannot silently pass through `|| true` or non-blocking failures without an explicit reason.
- Make the multi-node test harness reproducible.

### Phase 1 — Protocol identity and envelope
- Define canonical stable GhostWire node IDs.
- Cryptographically bind node identity to transport peer identity.
- Define a versioned, transport-neutral bundle/message envelope.
- Separate cryptographic format versions and ratchet headers into typed fields.
- Define acknowledgements, expiry, deduplication, and delivery receipt semantics.

### Phase 2 — Real DTN
- Consolidate to one DTN implementation.
- Persist bundles at every node that accepts custody.
- Reconstruct and validate complete inbound bundles.
- Implement authenticated peer-specific sync.
- Enforce Spray-and-Wait copy accounting if that is the selected algorithm.
- Correct buffer accounting.
- Ensure publish failures do not silently discard bundles.
- Add restart, partition, replay, duplicate, expiry, and churn tests.

### Phase 3 — Transport adapters
- Make libp2p the first proven adapter.
- Validate Reticulum interoperability and define clear responsibility boundaries.
- Complete BLE bidirectional delivery and reconnect semantics.
- Add radio/Meshtastic only when a real adapter and test hardware path are available.
- Keep WebRTC and Wi-Fi Direct claims out of the product until complete.

### Phase 4 — Security and privacy verification
- Fix peer-key binding and verification enforcement.
- Add cryptographic test vectors and protocol-level negative tests.
- Review Sphinx integration and state exactly what anonymity properties are and are not provided.
- Arrange independent review of the cryptographic protocol before production security claims.

### Phase 5 — SDK and adoption
- Expose a stable Rust API first.
- Add a small reference application and integration examples.
- Document transport adapter contracts and the wire protocol.
- Consider language bindings only after the Rust API stabilizes.

### Phase 6 — AI as optional research
- Establish a deterministic baseline and measurable routing objective.
- Reconcile training/runtime feature schemas.
- Version datasets, preprocessing, model artifacts, and stable node identity mapping.
- Benchmark model decisions against the baseline under repeatable network conditions.
- Keep AI out of the core delivery correctness path.

## 12. The decisive proof of progress

The next meaningful milestone is not another feature, UI, or model.

It is a reproducible test demonstrating:

> Node A sends a message for offline node C. Node B receives and durably stores the complete authenticated bundle. B restarts without losing it. C later reconnects. B forwards the bundle. C validates and acknowledges it. Duplicate delivery is suppressed, expiry works, and buffer accounting remains correct.

Run that over at least one partition/reconnect scenario and one transport adapter. Once that works, GhostWire has a credible core to build around.

---

## Final judgement

**Do not restart GhostWire. Do not rewrite it in another language. Refactor toward B.**

GhostWire can still call itself a protocol. The stronger and more precise identity is a **transport-independent secure messaging and delay-tolerant delivery protocol**, with a Rust implementation and pluggable transport adapters.

The key is to make the protocol's own guarantees real: stable identity, authenticated envelopes, durable custody, correct forwarding, acknowledgements, and tested recovery. That is where the project earns its name.
