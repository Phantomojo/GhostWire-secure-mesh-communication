# GhostWire v1 Architecture, Integration & Readiness Audit

**Audit date:** 2026-12-02  
**Repository:** `Phantomojo/GhostWire-secure-mesh-communication`  
**Branch:** `main`  
**Audited code commit:** `59db181f0e1f7891ec9277629fbe0dae97bc623f` (2026-11-24)  
**Current documentation HEAD:** `33d6e4dca0ae73a3060727706970d2e6ebaa6ace` (2026-12-02; audit-document commit)  
**Purpose:** Establish a durable map and evidence-based v1 completion plan.  
**Method:** Static inspection of repository manifests, architecture/specification documents, Rust entry points and core modules, API/controllers, Tauri shell, React client, selected tests and CI configuration. High-risk paths were inspected at source level with line references. No code was changed by this audit.

> **Scope limitation:** This is a deep architecture and critical-path audit, not a claim that every line of all repository files was manually reviewed. The repository is very large (the previous inventory counted roughly 876 tracked files and GitHub reports a repository size near 1 GB). The review prioritised executable code and documentation that define the protocol, node, transport, persistence, API and reference client. It did not download the full repository, run Cargo/npm builds, execute tests, deploy nodes, fuzz parsers, or perform a penetration test. Findings are labelled as source observations, documentation claims, or items requiring runtime proof.

---

## 1. Executive assessment

**Recommendation: keep the project and its current Rust implementation. Do not restart or rewrite it. Refactor toward a protocol-first architecture while preserving the existing node and reference client.**

GhostWire already has substantial implementation work:
- A Rust library and executable node.
- A daemon/CLI lifecycle and an Axum HTTP/WebSocket API.
- A React reference client embedded into the Rust web server.
- A Tauri shell that launches the node as a sidecar.
- A libp2p networking implementation with TCP, QUIC, WebSocket, relay and discovery behaviours.
- A Reticulum integration path.
- Identity, encryption, persistence, mailbox, reliability, routing, Sphinx, DTN, content storage and application-service modules.
- A meaningful set of unit, integration and source-regression tests.

The central problem is not missing features. It is that the repository currently mixes several product and protocol responsibilities in one large application-oriented Core, while the normative protocol specification, current implementation, public claims and maturity of individual transports are not consistently aligned.

The most important release blockers are:

1. **The normative wire specification does not describe the current frame encoding.** The written header and the Rust frame header differ in fields and length. Independent implementations cannot safely interoperate from the published specification.
2. **The DTN identity model is inconsistent.** Local DTN identity bytes are derived from a UUID string, while a bundle destination is derived from a hash of a libp2p PeerId.
3. **The active DTN store is in-memory.** It is not a durable custody store and does not survive node restart.
4. **The DTN sync path is incomplete.** It broadcasts sync handshakes, sends only bundle payload bytes, and does not demonstrate complete bundle reconstruction, validation and durable storage by a relay.
5. **Delivery reliability is not yet a complete end-to-end contract.** ACK/retry code exists, but retry tracking, mailbox deletion, broadcast semantics and ACK peer binding need tightening.
6. **The Rust Core owns too many concerns.** It is the orchestration centre for identity, crypto, persistence, transports, mailbox, DTN, social features, channels, AI, power, monitoring and other services.
7. **Transport maturity varies sharply.** libp2p is the primary working network path; Reticulum has meaningful integration but requires end-to-end delivery proof; BLE, Wi-Fi, Meshtastic and WebRTC must not be treated as equally production-ready.
8. **The frontend is already present.** The real work is connecting it to honest, stable operations and using it as a protocol test console, not creating another frontend.
9. **The test and release evidence is not yet a stable gate.** The repository's own truth ledger reports aggregate test, doctest, Clippy and signing blockers. Some CI security checks are deliberately non-blocking.

### Overall judgement

GhostWire is best understood today as an **ambitious Rust node/application with protocol components**, moving toward a **general-purpose secure data-delivery protocol and reference implementation**.

That is not a downgrade. It is a precise description of the transition still required.

---

## 2. Architecture map: what exists today

### 2.1 Repository-level components

| Path | Current responsibility | Audit assessment |
|---|---|---|
| `ghostwire/` | Main Rust package: library, executable, Core, networking, API, CLI/TUI, persistence and services | Main implementation; too much responsibility converges in Core |
| `ghostwire/src/main.rs` | Executable entry point, CLI commands, daemon lifecycle, config/bootstrap setup and web-server startup | Real node entry point |
| `ghostwire/src/core/` | Identity, crypto, message, mesh, transport, DTN, mailbox, storage, routing, security and optional services | Large module graph; needs clearer boundaries |
| `ghostwire/src/web.rs` | Axum server, HTTP routes, auth middleware, WebSocket integration and embedded static UI | Existing node API and UI host |
| `ghostwire/src/controllers/` | API request handlers for identity, messaging, peers, security, channels, recovery, Ark and system operations | API boundary; not yet a versioned public SDK contract |
| `ghostwire/src/tui/` and `cli/` | Terminal clients and daemon HTTP client | Existing operator interfaces |
| `ghostwire-libs/` | Separate library workspace, including Sphinx and a second DTN implementation | Needs explicit ownership and consolidation decisions |
| `gw-reliability/`, `gw-routing/`, `newest/` references | Extracted or ported library work described in README/changelog | Verify actual current paths and package publication before treating all as consumable SDK crates |
| `webui/` | React/Vite reference client | Existing frontend; preserve and improve |
| `src-tauri/` | Tauri desktop/mobile wrapper | Launches the Rust node as a sidecar; does not currently expose a separate protocol implementation |
| `website-next/` | Public/marketing website | Separate from the reference client |
| `docs/spec/` | Protocol and subsystem specifications | Draft material; needs reconciliation with executable wire format |
| `docs/audits/` and `ghostwire/docs/` | Audits, truth ledger, security model and design records | Useful institutional memory; establish one current source of truth |
| `.github/workflows/` | Build, test, lint, audit and release automation | Some security/release checks are non-blocking |

The root has no single top-level Cargo workspace manifest at `Cargo.toml`; the main package is under `ghostwire/Cargo.toml`, and other Rust workspaces/packages are separate.

### 2.2 Runtime topology

The actual runtime shape is approximately:

```text
                 ┌──────────────────────────────┐
                 │      Applications / CLI     │
                 │  Rust SDK use / HTTP clients│
                 └──────────────┬───────────────┘
                                │
                  ┌─────────────▼──────────────┐
                  │     Axum API / WebSocket  │
                  │       ghostwire/web.rs     │
                  └─────────────┬──────────────┘
                                │
                  ┌─────────────▼──────────────┐
                  │       Core (Rust)          │
                  │ identity · crypto · state  │
                  │ storage · routing · policy│
                  └─────────────┬──────────────┘
                                │
            ┌───────────────────┼───────────────────┐
            │                   │                   │
     ┌──────▼──────┐     ┌──────▼──────┐     ┌──────▼──────┐
     │ libp2p mesh │     │ Reticulum   │     │ Other /     │
     │ primary     │     │ integration │     │ experimental│
     └─────────────┘     └─────────────┘     └─────────────┘

     React webui is embedded by web.rs from webui/dist.
     Tauri launches the ghostwire executable as a sidecar.
     website-next is a separate website, not the node UI.
```

This is a real and useful starting point. The protocol-first target should separate the contract from the implementation without throwing away this working node/API/UI arrangement.

### 2.3 Rust package and Core

The main package is named `ghostwire`, version `0.2.0`, edition 2021. It contains both library and binary entry points. The library can be imported by Rust consumers, but the public API and stability guarantees need to be deliberately defined before calling it a stable SDK.

The Core struct in `ghostwire/src/core/mod.rs` holds a large number of services directly:
- Config, identity and encryption.
- libp2p MeshManager and Reticulum manager.
- Transport registry, active transport and adapter registry.
- Persistence manager, secure message store and mailbox store.
- Security manager, failed-attempt tracking and audit logging.
- Network monitor, transport switcher and event bus.
- DTN store and reliability layer.
- Trust/reputation, discovery directory, peer/message caches.
- BlockStore, Knowledge Ark, social graph and channels.
- Panic manager, pairing manager and power manager.
- Optional anomaly detector, ONNX router, GNN router and Gemma client.

**Assessment:** this is a functional composition root, but it is also a large coupling point. The next refactor should establish internal boundaries and contracts first. Do not split everything into a dozen crates immediately. Extract only after module ownership and API boundaries are stable.

### 2.4 Node and daemon lifecycle

`ghostwire/src/main.rs` supports:
- Start/stop/status daemon commands.
- Web/API mode.
- CLI mode.
- TUI mode.
- Peer listing and message sending through a running daemon.
- First-run setup.
- Bootstrap address parsing and optional bootstrap-worker seed hints.
- Profile selection and dev-profile mode.

The executable is therefore more than a library wrapper. It is a node runtime and operator process. This is valuable for the standalone-node use case and should remain available even if a Rust SDK becomes the primary developer integration.

### 2.5 API and reference client

The API is implemented in `ghostwire/src/web.rs`, with controllers under `ghostwire/src/controllers/`. It exposes identity/profile, messages, peers, health, security, channels, recovery, Ark, network/discovery, pairing and transport-operation routes.

The React client is in `webui/`:
- `src/App.tsx` controls login/locked state and panel selection.
- Panels include dashboard, channels, communication, network, Ark, security, system, settings and about.
- `src/services/api.ts` is the backend client.
- `src/context/AppContext.tsx` manages backend state, identity, mesh state, messages, WebSocket events and UI notifications.

The Axum server embeds `../webui/dist/` using RustEmbed. The UI is therefore already a reference client hosted by the node.

**Recommendation:** keep this client. Reframe it as the GhostWire Reference Client / Node Console. Add data-envelope inspection, delivery-state inspection, queue/custody views, transport diagnostics and test scenarios. Do not make it a mandatory part of the protocol.

### 2.6 Tauri shell

`src-tauri/src/lib.rs` starts a `ghostwire` sidecar using the Tauri shell plugin and monitors stdout/stderr/termination events. The frontend is configured from `../webui/dist`.

Observed limitations:
- The shell logs a sidecar launch failure and allows the UI to continue without a backend.
- The child process handle is not used for a deliberate restart/supervision policy in the inspected setup.
- The Tauri app has no visible Tauri command layer in the inspected `src/lib.rs`; the React client communicates through the node API.
- `tauri.conf.json` has `csp: null`; define and test an explicit Content Security Policy before a stable packaged release.
- Product identifier and window title still say “messenger” in the Tauri configuration. This is naming/product polish, not a protocol defect.

**Recommendation:** keep Tauri as a shell around the same node/API. Make sidecar readiness and failure visible and deterministic. Do not fork protocol logic into Tauri commands.

### 2.7 Marketing website

`website-next/` is a separate Next.js website. It must not be confused with `webui/`, the node's actual reference client. Public claims should be sourced from the truth ledger and test evidence, not inferred from module names or design documents.

---

## 3. Protocol identity: what GhostWire should become

The intended identity is coherent:

> **GhostWire is an open, transport-independent secure data-delivery protocol, with a Rust reference implementation and pluggable network adapters.**

Messaging is the first demonstration workload, not the protocol's whole purpose.

The protocol should define:
- Node identity and its cryptographic binding.
- Versioned data envelope and canonical serialization.
- Payload type and application metadata.
- Encryption/authentication profile and key lifecycle.
- Destination addressing and transport identity mapping.
- Delivery state machine.
- Expiry, hop limits, deduplication and replay rules.
- Acknowledgement and custody semantics.
- Routing policy and forwarding eligibility.
- Transport adapter contract and capability negotiation.

Applications should be able to submit a data envelope without knowing whether it travels over libp2p, Reticulum, Bluetooth, radio, or a future adapter.

### Target logical separation

```text
Protocol specification
  ├── Identity and addressing
  ├── Envelope / wire format
  ├── Security profiles
  ├── Delivery state machine
  └── Transport adapter contract
           │
           ▼
Rust protocol types + delivery engine
  ├── durable queue / custody
  ├── retry / ACK / expiry / dedup
  ├── routing policy
  └── transport-independent API
           │
      ┌────┴──────────────┐
      ▼                   ▼
Rust SDK / embedding   Node daemon API
                          │
                          ▼
                   Reference client / TUI
```

Do not turn this target diagram into a premature repository rewrite. First make the contracts true inside the existing package. Then extract stable crates if there is a concrete consumer need.

---

## 4. Critical findings

Severity meanings:
- **P0:** blocks a credible first stable release or invalidates a core guarantee.
- **P1:** must be resolved or explicitly excluded from v1 claims.
- **P2:** valuable follow-up; should not hold the core release hostage.

### P0-1 — Wire specification and implementation disagree

**Specification:** `docs/spec/WIRE_FORMAT.md` describes a frame with:
- 4-byte magic.
- 1-byte version.
- 1-byte type.
- 8-byte sequence number.
- 4-byte length.
- Payload.

That is an 18-byte header.

**Implementation:** `ghostwire/src/core/wire_protocol.rs` encodes:
- 4-byte `FRAME_MAGIC`.
- 2-byte `FrameKind`.
- 4-byte payload length.
- Payload.

That is a 10-byte header. The current `Frame` type has only `kind` and `payload`; there is no per-frame version or 64-bit sequence field in the structure. Frame-kind numeric assignments also differ from the draft table for some kinds (for example RouteSetup/RoutedPayload and Mailbox kinds).

The source has bounded payload decoding and a frame-size cap, which are good hardening improvements. But bounded parsing does not solve wire-format disagreement.

**Impact:** a third-party implementation following the published spec cannot reliably parse frames produced by the current Rust implementation. The specification is not yet a normative interoperability contract.

**Required action:**
1. Decide whether to adopt the current 10-byte header or implement the published 18-byte header.
2. Publish a versioned, canonical frame definition and freeze field widths, byte order, enum values, serialization profile and unknown-field behaviour.
3. Add byte-for-byte golden test vectors.
4. Add at least one independent decoder/encoder test (a small second-language implementation is ideal).
5. Make fuzzing and malformed-frame tests part of CI.

Do not claim cross-implementation protocol interoperability until this is complete.

### P0-2 — DTN node identity is not canonical

In `ghostwire/src/core/mod.rs:908-918`, the local DTN node ID is made by copying the first 32 bytes of `identity.id` into a byte array. In `ghostwire/src/core/identity/core_identity.rs:174`, that ID is created as a UUID string.

In `ghostwire/src/core/mesh.rs:2398-2405`, the DTN bundle destination is instead calculated as BLAKE3 of the recipient's libp2p PeerId string.

These are different derivations. `DtnStore::on_encounter` compares the bundle destination to its own node ID and to the encountered peer's node ID. Those values must share one canonical identity namespace.

**Impact:** correct local delivery and destination matching cannot be trusted across those different identifier derivations.

**Required action:**
1. Define a canonical `NodeId` type derived from a stable cryptographic identity.
2. Specify the exact relationship between GhostWire NodeId, DID and libp2p PeerId.
3. Bind the mapping to an authenticated public key/handshake transcript.
4. Use the same derivation in Core, bundles, mailbox, pairing, routing and discovery.
5. Add tests proving the same node ID survives restart and is identical across all relevant code paths.

Do not patch this by choosing a different ad hoc hash in one location. Write the identity ADR first.

### P0-3 — Active DTN custody is not durable

`ghostwire/src/core/dtn/epidemic.rs:184-203` defines `DtnStore` with an in-memory `HashMap` behind an `Arc<RwLock>`. A new store is constructed by Core. It is not backed by persistent storage.

There is a separate Sled-backed mailbox path in `ghostwire/src/core/mailbox.rs`. That is useful for origin-side pending messages, but it is not equivalent to a relay accepting custody of a complete DTN bundle and retaining it across restart.

**Impact:** the defining store-carry-forward promise is not met by the active DTN store. A relay restart can erase its in-memory bundle custody.

**Required action:**
- Persist the complete bundle, including CID, source, destination, timestamps, expiry, copy budget, routing metadata and encrypted payload.
- Commit storage before advertising custody to a sender.
- Recover the queue after restart.
- Make deletion depend on explicit delivery/custody state, not local publish success.
- Add crash/restart tests for origin, relay and destination.

### P0-4 — DTN sync does not transfer a complete durable bundle

`ghostwire/src/core/mesh.rs:3601-3655`:
- Decodes a `DtnSyncHandshake` from a global Gossipsub message.
- Uses the handshake's application-level `node_id` and Bloom filter.
- Publishes `bundle.payload.clone()` to the DM topic rather than a complete serialized `DtnBundle`.
- Broadcasts its reply handshake to the same global sync topic.

The inspected path does not demonstrate an inbound complete-bundle reconstruction, validation and persistent custody path.

The handler also does not visibly bind the handshake's claimed `node_id` to the authenticated Gossipsub `message.source`. A global broadcast reply can cause every subscriber to process a response intended for one peer.

**Impact:** sync is not yet a complete peer-authenticated DTN custody protocol. Payload-only transfer discards the bundle metadata needed for durable forwarding and delivery-state management.

**Required action:**
- Bind each sync exchange to the authenticated transport peer.
- Use a peer-specific request/response or authenticated unicast channel.
- Serialize and validate the complete versioned bundle.
- Validate destination, source, CID, expiry, size, copy budget and signature/authentication before storage.
- Return an explicit custody receipt only after durable commit.
- Add replay/freshness controls and rate limits.

### P0-5 — Spray-and-Wait copy accounting is not enforced by the encounter path

`DtnBundle::split_copies()` exists, but `DtnStore::on_encounter` (`epidemic.rs:286-~370`) pushes `bundle.clone()` into the forwarding list when a peer is a better candidate or the destination. The GNN variant also clones bundles. The inspected encounter path does not call `split_copies()` or create a relay copy with a reduced copy count.

**Impact:** the implementation can distribute copies without enforcing the declared Spray-and-Wait budget. That risks uncontrolled replication and makes the routing algorithm's documented semantics inaccurate.

**Required action:** select one DTN forwarding algorithm and implement its state transition exactly. If using binary Spray-and-Wait, update sender and relay copy counts atomically with durable custody transfer. Add property tests proving the total copy budget never increases.

### P0-6 — DTN buffer accounting is inconsistent

In `epidemic.rs:206-228`, `store()` increments `buffer_bytes` before inserting into the map. Replacing an existing CID does not subtract the prior bundle's size.

In `epidemic.rs:245-253`, `purge_expired()` removes entries without recalculating/decrementing `buffer_bytes`.

In `epidemic.rs:421-435`, `drain_local_deliveries()` removes locally delivered entries without decrementing the counter. The separate `remove()` path does decrement, and eviction recalculates, but not every deletion path uses those operations.

**Impact:** the configured buffer limit and reported usage can diverge from actual stored bytes.

**Required action:** centralise insertion/removal/accounting in a single store abstraction or recalculate from the map after every mutation. Add tests for duplicate CID replacement, expiry purge, local delivery drain, eviction and failed insertion.

### P0-7 — First stable release needs one proven end-to-end DTN test

The repository has DTN-related unit tests and message-delivery tests, but the required acceptance case must cover complete custody and restart, not merely in-memory store/retrieve.

**Required proof:**
1. A sends a data envelope for C while C is offline.
2. B receives the complete envelope and durably accepts custody.
3. B restarts.
4. B still has the bundle and its metadata.
5. C reconnects, potentially through a different transport.
6. B forwards the bundle.
7. C validates and persists/delivers it.
8. C sends an authenticated delivery receipt.
9. B and A update delivery state.
10. Duplicate forwarding is suppressed; expiry, copy budget and byte accounting remain correct.

This is the defining v1 demonstration. Until it passes, describe DTN as an implementation in progress, not a stable end-to-end guarantee.

---

## 5. Reliability and message-delivery findings

### P1-1 — ACK identity is not visibly bound to the expected recipient

In `ghostwire/src/core/mesh.rs:3374-3379`, an incoming message with `message_type == "ack"` parses the UUID from its content, calls `reliability.on_ack_received()`, removes the pending message and attempts mailbox cleanup.

The inspected ACK branch does not visibly compare the authenticated transport source or the message sender to the recipient expected for that pending message. Gossipsub DM-topic messages are visible to subscribed peers; the UUID is part of the message envelope.

**Risk:** a peer that can observe and publish on the topic may be able to forge an ACK for another peer's pending message and suppress retransmission. This is an availability/integrity concern, not evidence of arbitrary message decryption.

**Required action:** store expected recipient identity with each pending message and accept an ACK only when the authenticated transport peer and canonical sender identity match that recipient. Authenticate the ACK contents and bind it to message ID, recipient, protocol version and delivery stage.

### P1-2 — Reliability tracking begins before persistence succeeds

`Core::send_message` (`core/mod.rs:1520+`) and `Core::send_direct_message` (`core/mod.rs:1684+`) call `reliability.on_message_sent(message.id)` before the encrypted persistence operation completes.

The mesh send path later tracks the same ID again after encryption. This means tracker state can be created/reset before a send is actually persisted or transmitted, and multiple layers currently own the same transition.

**Required action:** define one authoritative delivery-state owner. Suggested sequence:
1. Validate envelope.
2. Persist outbound record.
3. Resolve recipient and encryption session.
4. Submit to transport.
5. Record transport acceptance.
6. Await custody/delivery ACKs.
7. Retry or expire according to durable state.

Do not create an ACK-pending state for an operation that failed before it could be transmitted.

### P1-3 — RetryQueue exists but the active retry loop uses AckTracker directly

`ReliabilityLayer` contains both `AckTracker` and `RetryQueue`. The mesh driver's retry loop (`mesh.rs:3828-3862`) calls `check_timeouts()` on the ACK tracker and retransmits IDs present in `pending_messages`. The inspected loop does not call `retry_queue.record_attempt()`; the queue is populated and removed but does not appear to govern actual retries.

**Required action:** either make RetryQueue the single source of retry timing/attempt state or remove it from the active design. Avoid two parallel retry state machines.

### P1-4 — Mailbox removal is tied to local Gossipsub publish acceptance

On peer connection, `mesh.rs:2723-2747` reads queued mailbox deliveries, publishes each frame to the DM Gossipsub topic and removes the queued record when local `publish()` returns success.

Local publish acceptance does not prove that the recipient received, authenticated, persisted or delivered the message.

**Required action:** retain the durable outbound record until the appropriate authenticated receipt is received. Distinguish:
- queued locally,
- accepted by local transport,
- accepted into relay custody,
- delivered to destination node,
- acknowledged by destination application.

The API's `accepted / receipt_pending` response is a useful start, but these states must be durable and observable.

### P1-5 — Broadcast and direct-message semantics differ

The source regression test `ghostwire/tests/broadcast_honesty.rs` explicitly records that the retry loop retransmits only IDs present in `pending_messages`, which are inserted by the direct-message path. Broadcast is not queued for retry in the same way.

The broadcast controller now correctly returns an error when transmission fails rather than claiming it was queued. Keep that honesty. Either define broadcast as best-effort and document it, or build a separate durable broadcast policy. Do not imply direct-message delivery guarantees apply to broadcast.

### P1-6 — API acceptance is not delivery

`MessagingController::send_message` returns `status: accepted` and `delivery: receipt_pending` after Core accepts the send operation. That is not final delivery. The reference client currently displays “Message accepted by daemon; receipt pending”, which is directionally honest.

Keep this semantic distinction and formalise it in the protocol and API. Do not use “sent”, “delivered” or “queued” interchangeably.

---

## 6. Identity, cryptography and local security

### 6.1 Identity model

The active `Identity` structure includes a UUID-style `id` and a `did:ghost:<SHA-256 public-key hash>`. The libp2p PeerId is derived from the libp2p identity public key. The code contains useful comments about verifying a DID against known candidate PeerIds rather than trying to invert a one-way hash.

However, the DTN identity derivation described in P0-2 is inconsistent. A canonical typed identity must replace ad hoc string and byte-array conversions across the system.

### 6.2 Pairing initialization needs review

In `ghostwire/src/core/mod.rs:919-927`, the Core constructs `PairingManager` with the Ed25519 public key and an empty X25519 public-key vector (`vec![]`), with a comment that X25519 derivation/wiring is still pending.

**Required action:** inspect every pairing operation and determine whether this value is required for safety-number calculation, key agreement or encrypted identity transfer. Do not advertise production-ready cross-device pairing until the empty-key path is removed and tested end-to-end.

### 6.3 Hybrid and ratchet cryptography

The source contains a hybrid X25519 + ML-KEM-768 encryption path, and the code includes a Double Ratchet implementation. That is meaningful work, but primitive presence is not a complete authenticated session protocol.

The current repository contains conflicting internal documentation:
- `GHOSTWIRE_CRYPTOGRAPHIC_SECURITY_MODEL.md` describes a vodozemac-backed interactive session path.
- The active `core/mod.rs` module graph does not declare the separate `crypto_machine` / `crypto_processor` path described in older documents.
- The encryption source comments describe the v4 ratchet entry point as unreachable/broken in production, while the direct-message path only uses ratchet encryption when a session already exists.

**Assessment:** do not claim a production Double Ratchet or vodozemac-backed session lifecycle until the active module graph, session establishment, persistence, restart recovery and cross-node tests all prove it.

**Required action:**
- Choose the production session implementation (prefer a maintained, reviewed protocol/library over a custom ratchet).
- Define versioned crypto profiles and transcript binding.
- Bind sender, recipient, device, profile, direction, protocol version and message ID into authenticated context.
- Require authenticated/verified peer keys for sensitive operations.
- Test first contact, simultaneous initiation, skipped/out-of-order messages, replay, restart, key rotation, revocation and downgrade attempts.
- Keep ML-KEM claims qualified as “implemented in code; interoperability and independent review pending” until independently verified.

### 6.4 Local persistence

The code has a PersistenceManager and encrypted message storage, and it deliberately fails closed when encrypted message persistence fails rather than silently writing direct messages in plaintext. This is the correct direction.

The cryptographic security model itself states that at-rest account-state protection is not yet verified as active for every persistence path. Make the persistence boundary explicit and test every stored object type: identity, session state, mailbox, pending deliveries, routing metadata, app data and logs.

### 6.5 API authentication and local trust boundary

`web.rs` uses a persisted random API token and JWT support, with restrictive token-file permissions. It also intentionally bypasses auth for loopback clients in all builds; private LAN/Tailscale bypass is debug-only. The WebSocket path accepts a query token because browser WebSocket constructors cannot set custom headers.

These choices need a documented local threat model:
- Any local process able to connect to the loopback API is inside the current trust boundary.
- Query-string credentials must not leak through access logs, telemetry, crash reports or browser history.
- WebSocket Origin validation and auth must be tested in packaged deployments.
- The Tauri WebView should use a restrictive CSP.
- The default bind address must remain loopback unless the operator explicitly opts into network exposure.

Do not treat API authentication as a substitute for peer authentication in the protocol.

---

## 7. Transport map and honest maturity

| Transport / path | Evidence in repository | v1 treatment |
|---|---|---|
| libp2p over TCP | Active Swarm transport and mesh behaviour | **Primary v1 transport**; test across real machines, restart and NAT conditions |
| libp2p QUIC | Integrated into Swarm; graceful degradation if listener bind fails | **Candidate v1 transport**; verify independently in end-to-end delivery tests |
| libp2p WebSocket | Configured in Swarm stack | **Candidate v1 transport**; prove listener/dial/interoperability in CI |
| libp2p relay / DCUtR | Behaviours are present | **Experimental-to-supported depending on tests**; document relay dependency and limits |
| Reticulum / RNS | Optional manager, receive pump and direct-send code exist; truth ledger says it is initialized but not yet carrying normal traffic | **Important integration, not yet a proven production adapter**; prove actual end-to-end data delivery |
| Bluetooth LE | Feature-gated code and platform dependencies exist; registry descriptor exposes observe-only controls | **Experimental** until bidirectional payload transfer, reconnect and custody tests pass |
| Wi-Fi Direct | `wifi = []` feature flag; no dedicated adapter established in inspected source | **Not implemented as a dedicated transport** |
| Meshtastic | Adapter code exists, but when feature is disabled it prints mock output and returns success; receive path does not parse a real Meshtastic message in the inspected code | **Do not advertise as operational** until real radio tests and receive decoding pass |
| WebRTC | libp2p-webrtc dependency/transport path exists; prior source audit found listener/certificate/data-channel gaps | **Experimental** until end-to-end data-channel proof |
| StealthTCP | Explicitly retired in `ghostwire/docs/REMOVED_STEALTHTCP.md`; source comments warn against reintroduction | **Removed; do not reintroduce or advertise** |
| Sphinx | Real code path and tests exist, with mix queue and relay handling | **Privacy/routing prototype**; no blanket anonymity or traffic-analysis-resistance claims without threat-model proof |

### Important implementation distinction

`TransportRegistry`, `TransportKind`, `AdapterRegistry` and the protocol-bridge `AdapterKind` are not one unified public adapter contract.

- `TransportKind` is an internal enum for selected runtime transports.
- `TransportRegistry` stores those enum variants and provides descriptors.
- `AdapterKind` in Core covers Matrix and Meshtastic application bridges.
- The protocol spec describes a broader `Transport` trait, but the active Core comments say the old trait was removed in favour of an enum.

**Required action:** define one explicit transport adapter contract around opaque GhostWire envelopes. The adapter should expose capabilities, maximum frame size, availability, send/receive and lifecycle events. It must not own GhostWire identity, encryption or delivery semantics.

---

## 8. Routing, AI, Sphinx and application services

### 8.1 Deterministic routing first

The code contains PRoPHET delivery scores, heuristic link scoring, routing classifiers and a GNN path. Model files expected by Core are not present in the inspected tracked paths according to the previous source inventory, and Core degrades to `None` when they cannot load.

The Core constructs AI model handles opportunistically from paths such as:
- `models/mesh_anomaly_detector.json`
- `models/anomaly_detector.json`
- `models/ghostwire_routing.onnx`
- `models/gnn_routing/gnn_routing.onnx`
- `models/gnn_routing/node_embeddings.json`

The repository's truth ledger says there is no measured production ML pipeline. Keep AI optional and outside the correctness path.

**v1 rule:** delivery correctness must not depend on a trained model. Establish a deterministic, explainable routing baseline and compare optional AI against it with repeatable benchmarks.

### 8.2 Sphinx

Sphinx packet construction, forwarding and a mixing queue are present in the mesh path. That is not equivalent to proving a complete anonymity network.

Before public claims, test:
- Minimum hop count and route construction.
- Whether hop tokens reveal real PeerIds or linkable identities.
- SURB lifecycle and replay handling.
- Mix queue behaviour under low traffic.
- Timing, packet-size and traffic-correlation leakage.
- Failure and fallback semantics (a failed Sphinx attempt must not silently weaken the security profile).

Treat Sphinx as an optional privacy-routing layer, not a prerequisite for core delivery correctness.

### 8.3 BlockStore, Knowledge Ark, social graph and channels

These are useful application-level or higher-level services. They should consume the same stable delivery engine rather than being prerequisites for the protocol's first stable milestone.

For v1, preserve the modules but do not let unfinished Ark/social/channel features block the protocol core unless a module is directly coupled to identity, persistence or transport correctness.

---

## 9. Frontend and operator experience

### What already exists

The reference client already has:
- Login and locked-profile states.
- Dashboard and mesh health.
- Communication and channels.
- Network and transport views.
- Security dashboard.
- System and settings panels.
- WebSocket event handling.
- REST API integration.

The React context refreshes mesh health and system state and displays honest “accepted; receipt pending” feedback for sends.

### What should change for a protocol reference client

The UI should demonstrate protocol behaviour, not only act as a messenger:
1. Node identity and transport identity binding.
2. Envelope metadata and protocol version.
3. Encryption profile and authenticated peer state.
4. Local queue, relay custody and pending ACK state.
5. TTL, hop count, duplicate suppression and expiry.
6. Active transport, available transports and capability status.
7. A/B/C test-node simulation and offline/partition controls.
8. Delivery timeline with explicit transitions.
9. Exportable diagnostic trace with secrets and private content redacted.

### Frontend/API consistency issue

The API client comments say “No polling — callers use WebSocket”, but `AppContext.tsx` also refreshes mesh health every 60 seconds. This is not necessarily harmful, but the code and documentation should agree. Prefer WebSocket for events and a slower health refresh for reconciliation, with clear wording.

---

## 10. Documentation and public-claim drift

### 10.1 Draft specifications

The main protocol specs show version `0.2.0-draft`, date April 12, 2026 and pending GIPs. They are not yet a frozen interoperable protocol contract.

### 10.2 README and feature matrix

The README still presents a broad stack and feature matrix, including several capabilities that the repository's own truth ledger labels partial, experimental, disabled or unverified. Examples include:
- A four-layer AI routing stack.
- Multiple transports represented as a single supported list.
- Anonymous routing and coercion resistance.
- Post-quantum interoperability.
- Full offline delivery.

The truth ledger is much more cautious and should be the basis for public claims.

### 10.3 Existing internal audit documents disagree

The repository contains multiple historical audits and design notes that were written at different points in the project's evolution. Some describe modules as unwired while later source contains partial wiring; others describe an intended architecture rather than the active code path.

**Required action:** maintain one current capability truth ledger with:
- Commit/build hash.
- Feature flags and platform.
- Test command and result.
- Environment and hardware.
- Current limitations.
- Security classification.
- Date last verified.

Historical audits should remain archived and never be treated as current truth without revalidation.

---

## 11. Tests, CI and release engineering

### Positive evidence

The repository includes:
- Node-to-node tests.
- Delivery-rate and connection-churn tests.
- Duplicate-delivery tests.
- QUIC and Reticulum integration tests.
- Pairing persistence tests.
- Mesh supervision tests.
- Crypto tests.
- Persistence and transport honesty regression tests.
- Frame parsing and bounded-decoding tests.

These are useful foundations. The presence of a test file is not evidence that it passes on the current commit or in a real deployment.

### Weak or incomplete test patterns

- `ghostwire/tests/ai_routing_tests.rs` includes `assert!(result.is_ok() || result.is_err())`, which is tautological and does not test the classifier's behaviour.
- Some source-honesty tests inspect source text and assert that a particular branch/string is present or absent. These are useful regression pins for certain architectural decisions, but they do not replace runtime tests.
- Broadcast tests explicitly document that broadcast retry semantics differ from direct-message retry semantics.
- DTN unit tests exercise in-memory store/encounter behaviour; they do not prove durable relay custody across process restart.

### CI

The current `.github/workflows/rust-ci.yml` contains `cargo audit || true` and non-blocking audit steps. The comments explain this was temporary while dependency advisories were being worked through.

The repository's own `GHOSTWIRE_TRUTH_LEDGER.md` reports:
- Aggregate node-to-node integration failure.
- Failing doctests.
- Clippy with `-D warnings` failing at project scale.
- Release signing and binary-hash configuration absent.

A previous commit message (`63a2109`, 2026-11-17) reports `cargo check --lib` clean and 524 library tests passing, with one ignored test. That is useful historical evidence, but it does not override the later truth-ledger blockers or prove the current full test suite passes.

**Required action:**
1. Run and record the current main commit's full build/test matrix.
2. Fix all failing core tests and doctests.
3. Decide whether Clippy is a release gate; if so, make it pass rather than hiding failures.
4. Keep dependency audit visible and non-green while advisories remain, with explicit risk acceptance where necessary.
5. Configure release verification keys and build hashes.
6. Test packaging, install, upgrade, rollback and data migration.
7. Add reproducible multi-node integration jobs.

---

## 12. Recommended v1 architecture and acceptance boundary

### v1 product definition

**GhostWire v1 is a Rust-implemented secure data-delivery protocol and node runtime.** The Rust library is the primary integration surface; the standalone node/API is the operational surface; the reference client is the demonstration and diagnostic surface.

This does not require all three to ship with equal maturity:
- Protocol and Rust delivery engine define the stable contract.
- Node runtime provides a working reference deployment.
- API exposes node operations for other languages.
- Reference client demonstrates and tests those operations.
- Tauri packages the same node/client combination; it is not a separate protocol implementation.

### v1 must guarantee

1. Stable, authenticated node identity.
2. Versioned and documented wire envelope.
3. Authenticated encryption profile with explicit lifecycle.
4. Durable local outbound queue.
5. Durable relay custody for DTN.
6. Explicit delivery/receipt states.
7. Authenticated ACKs and bounded retries.
8. Expiry, deduplication, replay protection and hop limits.
9. One production-proven transport adapter (libp2p).
10. At least one reproducible offline/restart delivery demonstration.
11. Honest API/UI reporting of accepted, queued, forwarded, delivered and failed states.
12. A reproducible build and test pipeline.

### v1 does not need to guarantee

- Every transport in the repository.
- Production-grade Sphinx anonymity.
- AI/GNN routing.
- Voice or video.
- Knowledge Ark, social graph or every channel feature.
- Every censorship-resistance or coercion-resistance design.
- Mobile app-store readiness.
- A multi-language SDK beyond a documented API and stable Rust crate.

Those can remain in the repository and roadmap without being marketed as stable v1 guarantees.

---

## 13. Ordered implementation plan

### Phase 0 — Freeze scope and establish baseline

- [ ] Declare the v1 product definition above as the target.
- [ ] Pin the exact code commit and run current build/test commands.
- [ ] Record all current failures without suppressing them.
- [ ] Establish one current truth ledger.
- [ ] Freeze new feature work unless a change fixes a v1 blocker.

**Exit:** a reproducible baseline and a finite list of release blockers.

### Phase 1 — Protocol contract

- [ ] Write the canonical NodeId/PeerId/DID identity ADR.
- [ ] Resolve the 10-byte versus 18-byte frame mismatch.
- [ ] Define envelope fields, version negotiation and serialization.
- [ ] Define delivery state machine and receipt semantics.
- [ ] Define transport adapter contract.
- [ ] Generate golden vectors and independent parser tests.

**Exit:** two independent implementations can encode/decode the same test vectors and agree on identity and delivery semantics.

### Phase 2 — Durable DTN

- [ ] Consolidate the active DTN implementation and library duplicate.
- [ ] Persist complete bundles and custody state.
- [ ] Fix node identity mapping.
- [ ] Fix authenticated sync and complete bundle transfer.
- [ ] Enforce copy budget and forwarding algorithm.
- [ ] Fix buffer accounting.
- [ ] Keep records until authenticated custody/delivery receipt.
- [ ] Implement expiry, replay and duplicate rules.
- [ ] Pass A → B → restart B → C delivery.

**Exit:** repeatable three-node offline delivery survives relay restart and duplicate/reconnect scenarios.

### Phase 3 — Reliability and security

- [ ] Bind ACK to expected recipient and authenticated peer.
- [ ] Consolidate AckTracker/RetryQueue ownership.
- [ ] Track delivery only after durable persistence and accepted transmission.
- [ ] Define direct, broadcast and relay semantics separately.
- [ ] Verify pairing's X25519 key lifecycle.
- [ ] Select and wire one production session crypto implementation.
- [ ] Add replay, key rotation, restart and downgrade tests.
- [ ] Keep all plaintext fallbacks fail-closed.

**Exit:** message lifecycle and crypto lifecycle have negative tests and repeatable end-to-end evidence.

### Phase 4 — Transport adapters

- [ ] Make libp2p the first fully proven adapter.
- [ ] Test TCP, QUIC and WebSocket as distinct paths.
- [ ] Prove Reticulum actually carries an application envelope end-to-end.
- [ ] Define adapter capability descriptors accurately.
- [ ] Mark BLE, Meshtastic and WebRTC experimental until their acceptance tests pass.
- [ ] Ensure mock adapters cannot report production success in release builds.

**Exit:** transport matrix is backed by tests and actual deployment evidence.

### Phase 5 — Rust API, node API and reference client

- [ ] Define a stable public Rust API around data submission and receipt subscription.
- [ ] Keep daemon/API as the process integration surface.
- [ ] Align API response types with the delivery state machine.
- [ ] Upgrade the React client into a protocol/node test console.
- [ ] Add Tauri readiness checks, sidecar supervision and CSP.
- [ ] Keep CLI/TUI using the same daemon API.

**Exit:** a small external Rust application and the reference client can submit data and inspect its actual delivery lifecycle.

### Phase 6 — Release readiness

- [ ] Fix full test suite and doctests.
- [ ] Make CI required checks meaningful.
- [ ] Configure signed release verification.
- [ ] Test clean install, upgrade and restart recovery.
- [ ] Publish supported transport matrix and limitations.
- [ ] Publish threat model and security claims ledger.
- [ ] Tag v1 only after all mandatory acceptance tests pass.

**Exit:** another developer can build, run, integrate, test and understand GhostWire without private guidance from the author.

---

## 14. First stable acceptance test matrix

| Test | Required result |
|---|---|
| A → C direct, both online | Authenticated payload delivered and receipt observed |
| A → B → C with C offline | B accepts complete durable custody |
| Restart B while holding custody | Bundle and state survive restart |
| C reconnects over same transport | Bundle forwarded and delivered |
| C reconnects over a different supported transport | Same envelope semantics and successful delivery |
| Duplicate bundle arrives | One logical delivery; duplicate suppressed |
| Expired bundle arrives | Rejected or discarded according to spec |
| Malformed/oversized frame | Bounded rejection; process remains alive |
| Wrong peer sends ACK | ACK rejected; pending delivery remains |
| Correct peer sends ACK | Correct pending state transitions |
| Relay buffer reaches limit | Deterministic eviction/rejection; byte accounting remains correct |
| Sender restarts with pending delivery | Outbound record and retry state recover |
| Encryption key/session unavailable | Fail closed; no plaintext fallback |
| Transport unavailable | Honest failure or durable queue state; never false delivery |
| Broadcast publish fails | Error is surfaced; no fake queued status |

---

## 15. File-level map for ongoing work

| Concern | Primary files to revisit |
|---|---|
| Protocol/wire contract | `docs/spec/PROTOCOL.md`, `WIRE_FORMAT.md`, `CRYPTO.md`, `IDENTITY.md`, `DTN.md`, `TRANSPORT.md`, `ghostwire/src/core/wire_protocol.rs` |
| Identity | `ghostwire/src/core/identity/core_identity.rs`, `deref.rs`, pairing modules, `ghostwire/src/core/mod.rs` |
| Crypto/session | `ghostwire/src/core/encryption.rs`, `double_ratchet.rs`, `typed_crypto.rs`, `crypto_profile.rs`, `persistence_manager.rs` |
| Mesh/transport | `ghostwire/src/core/mesh.rs`, `transport.rs`, `transport_manager.rs`, `transport_selector.rs`, `reticulum.rs`, `bluetooth/` |
| DTN | `ghostwire/src/core/dtn/bundle.rs`, `epidemic.rs`, `mesh.rs` sync path, `mailbox.rs`, separate `ghostwire-libs/crates/ghostwire-dtn` |
| Reliability | `ghostwire/src/core/reliability.rs`, `mesh.rs` send/ACK/retry handlers, `controllers/messaging.rs` |
| API/auth | `ghostwire/src/web.rs`, `api_v2_types.rs`, `controllers/`, `api_v2_endpoints.rs` |
| Node lifecycle | `ghostwire/src/main.rs`, `daemon.rs`, config/profile modules |
| Reference client | `webui/src/App.tsx`, `context/AppContext.tsx`, `services/api.ts`, `components/panels/` |
| Desktop/mobile shell | `src-tauri/src/lib.rs`, `tauri.conf.json`, sidecar configuration |
| Tests/CI | `ghostwire/tests/`, module unit tests, `.github/workflows/rust-ci.yml` |
| Public claims | `README.md`, `docs/spec/`, `ghostwire/docs/GHOSTWIRE_TRUTH_LEDGER.md`, `website-next/` |

---

## 16. Working rules to prevent another endless refactor

1. **No new capability without a v1 requirement.** A feature must directly support a stated guarantee or be deferred.
2. **Every refactor must close a named issue.** “Cleaner architecture” alone is not enough.
3. **One owner per state transition.** Identity, custody, ACK, retry and delivery state must not be mutated independently by multiple layers.
4. **A passing unit test is not an integration guarantee.** Critical claims need multi-node tests.
5. **A successful local publish is not delivery.** Keep transport acceptance, custody and destination delivery distinct.
6. **A module is not a capability.** A feature flag, enum variant, README row or mock adapter does not prove operation.
7. **The reference client is a test instrument.** Use it to observe protocol states, not to define protocol semantics.
8. **Do not rewrite working surfaces to achieve conceptual purity.** Stabilise the protocol contract first, then extract modules/crates where there is a demonstrated benefit.
9. **Keep the truth ledger current.** Public claims follow evidence, not ambition.
10. **Stop at the acceptance boundary.** Once the mandatory v1 tests pass, ship the stable core and continue optional work in later versions.

---

## 17. Final assessment

GhostWire does not need to become smaller in vision. It needs a narrower and testable first stable contract.

The existing Rust node, API, React reference client and Tauri shell are worth preserving. The strongest path is to make the protocol's identity, envelope, security and delivery semantics independent of the transport, then make the existing implementation honour those semantics.

The first meaningful finish line is not a feature count, a polished dashboard or a larger list of transports.

It is this:

> A developer can submit arbitrary application data to GhostWire. The data is authenticated and protected, survives an offline period and a relay restart, crosses a supported transport, reaches its destination, produces a verifiable receipt, and behaves correctly under duplication, expiry, failure and reconnection.

When that works reproducibly, GhostWire has earned a credible v1.

**Audit status:** source-level assessment complete for the listed critical paths; runtime/build/security verification remains outstanding.
