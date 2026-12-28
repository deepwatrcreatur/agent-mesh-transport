> **Editor's note (site publication, 2026-12-28).** This is the raw audit written for coding agents; the edited version is [Deep Dive 03](https://deepwatrcreatur.github.io/agent-mesh-transport/t3code-audit-and-roadmap.html). The PR roadmap is an independent proposal, not endorsed by the `t3code` maintainers. Two clarifications on `iroh`: `iroh-gossip` implements HyParView/PlumTree (not SWIM), and leaves topic membership checks to the application; Mainline DHT and mDNS address lookup are additional crates, while the default is Pkarr/DNS lookup through a server run by n0.
>
> **Superseded parts.** This document is kept as first written, apart from two sentences that misattributed points to Theo Browne. After a [review](./discussions/01-initial-monograph-review.md), Deep Dive 03 replaces the following:
>
> - **Roadmap order (Sections 1, 7 and 8).** Start with a wire baseline, persisted catch-up state and standby. Then design one-hub client connections. LAN discovery is optional. The `iroh`, anchor and sandbox work are proposals to discuss before any code. Do not follow the "best first prototype slice" or the Section 8 checklist as written.
> - **No-op interfaces.** Do not add empty interfaces in advance. Each should arrive with its first working implementation.
> - **Anchor election.** Use an owner-ordered list, not self-reported scores.
> - **Root-signed certificates.** An offline root certifies enroller devices, which issue device certificates.
> - **`< 1 KiB/min` idle gossip.** Dropped as a target until measured.
> - **Peer probing.** `PeerLinks.list` probes peers concurrently, waiting up to 3 s in total, not 3 s per peer.
> - **60 ms link queueing.** This is a target. The 64 KiB minimum window exceeds it on very slow links.
> - **Browsers.** `iroh` can run in a browser through a relay.
> - **Sidecar on mobile.** iOS apps cannot start helper programs, so they would need an in-process library.
> - **Impact statements** are inferences from reading the code, not measurements.

# `t3code` Mesh Discovery & 3-Plane Sync Audit — Worker-Agent Handoff

> **Audited Repository:** `pingdotgg/t3code`
> **Verified HEAD:** `bb6439df0ee26056011461b015ae968bbb485045` (`fix(server): deleting a worktree on Windows no longer fails on a library another program has loaded (#67834)`)
> **Purpose:** Ground-truth architectural audit answering (1) what already exists in `t3code`, (2) where the real discovery and bandwidth bottlenecks live in the code, (3) how the proposed 3-plane + Layer-7 cryptographic mesh architecture maps onto the codebase, and (4) the exact integration seams and phased prototype plan for a worker agent.

---

## 1. Executive Summary

`t3code` is **significantly further along on Plane 2/Plane 3 wire efficiency than a naive audit would assume**, and **structurally missing Plane 1 (gossip membership/digests), serverless Layer-7 transport/NAT traversal, and offline anchor replication**:

- **Already built (strong foundations):** Event-sourced SQLite V2 storage with `eventLogId + sequence` cursors, aggressive wire slimming and bounded lazy thread snapshots, 50 ms live event coalescing, an out-of-band `CommandOutputHub`, RTT-adaptive sliding-window PTY flow control, per-environment Ed25519 keys, ES256 DPoP client sessions, an `alwaysOn` 3-day rolling uptime classifier, weighted multi-environment selection, and server-to-server `PeerLinks` with `linkOrigin` fencing and `PeerThreadRelay`.
- **Where discovery & bandwidth still hurt today:**
  1. **Discovery is centralized or manual:** Serverless discovery does not exist. Multi-node discovery requires **T3 Connect** (`infra/relay`: Clerk + Cloudflare Workers + Postgres + per-host `cloudflared` tunnels) or manual pairing URLs / Tailscale / SSH. There is no mDNS/DNS-SD service advertisement or browsing and no P2P NAT traversal.
  2. **Client-driven $O(C \times N)$ star connections & active HTTP polling:** Each client opens persistent WebSockets + `subscribeServerConfig` + `subscribeShell` + pings + 60 s better-route probes to *every* saved environment simultaneously; server-to-server `PeerLinks.list` actively HTTP-probes every linked peer.
  3. **Zero node-to-node state caching / no Preferred Anchor:** A sleeping laptop's threads, checkpoints, and diffs are completely unreachable to other devices; there is no encrypted catch-up store on always-on homelab/desktop nodes.
  4. **Replay cliffs on slow/flaky links:** `orchestration_events` prunes after **1 day**, `ShellChangeLog` is in-memory only (lost on restart), and replay caps (`50` changed shell rows, `128` thread events / `1 MiB`, `LiveStreamBudget` `1,000` items / `8 MiB`) fall back to full bounded snapshots over single-stream WebSockets.
- **Best first prototype slice:** Build a **Rust `iroh` transport & gossip sidecar** (`native/mesh-transport`, mirroring `native/resource-monitor`) paired with a **Plane 1 Gossip Digest + Serverless Peer Discovery adapter** in `apps/server/src/peer/` that reuses `EnvironmentSigningKey` (Ed25519) and `alwaysOn` uptime telemetry to eliminate manual `PeerLinks` URLs, HTTP `list` probing, and central relay discovery — before adding Plane 2 encrypted anchor sync.

---

## 2. Monorepo Layout & Runtime Stack

- **Runtime & Tooling:** `node@26.15.1` (`node:sqlite` built-in), `pnpm@12.26.0`, `vite-plus` (`vp` task runner/bundler/test runner), `Effect` (services via `Context.Service`, `Effect.fn`, `Layer`, `Stream`, `PubSub`, `Effect/Schema`, `Effect/Rpc`, `Effect/Sql`), `effect-tsgo` + custom Oxlint rules (`oxlint-plugin-t3code`).
- **Apps (`apps/`):**
  - `apps/server` — Authoritative Node HTTP + WebSocket RPC server (`t3` CLI + daemon). Owns SQLite state (`statev2.sqlite`), provider CLIs/adapters, PTY terminals, Git/VCS checkpoints, attachments, auth, and `PeerLinks`.
  - `apps/web` — React/Vite SPA (served both locally by `apps/server` and publicly at `app.t3.codes`).
  - `apps/desktop` — Electron wrapper bundling `apps/server` + native helpers; renderer talks to local/remote servers over the same authenticated RPC boundary.
  - `apps/mobile` (shipping React Native) & `apps/mobile-nitro` (next-gen Nitro UI client) — iOS/Android clients connecting remotely to `t3code` servers.
- **Shared Packages (`packages/`):**
  - `packages/contracts` — `Effect/Schema` wire contracts (`orchestrationV2.ts`, `peerLink.ts`, `environment.ts`, `relay.ts`, `rpc.ts`, `terminal.ts`, `canonicalDigest.ts`, `checkpointDiff.ts`).
  - `packages/client-runtime` — Shared connection supervisor, route selector, RPC session, offline cache, and thread/shell state across web, desktop, and mobile.
  - `packages/shared` — Shared runtime utilities (`relayJwt.ts`, `hostClassification.ts`, `orchestrationV2BoundedSnapshot.ts`, `orchestrationV2DedupedBodies.ts`, `socketFrameParts.ts`).
  - `packages/tailscale` & `packages/ssh` — Existing transport integrations for Tailscale (`tailscale status` / HTTPS Serve probe) and SSH port-forwarding/remote server launch.
  - `packages/provider-*`, `packages/source-control-*`, `packages/secret-provider-*` — Adapter ecosystems.
- **Native Rust/C/Swift Sidecars (`native/`):**
  - `native/resource-monitor` — **Existing Rust binary** (`t3-resource-monitor`, built via `cargo build --locked --release --manifest-path native/resource-monitor/Cargo.toml`) discovered and spawned by `apps/server/src/resourceTelemetry/ResourceMonitorBinary.ts` and bundled in Electron via `apps/desktop/src/backend/DesktopBackendConfiguration.ts`. **This establishes a first-class precedent for shipping a Rust sidecar.**
  - `native/hyprland-snap-shot`, `native/kde-snap-shot` (Rust), `native/libghostty-vt` (C headers), `native/apple-speech` (Swift).
- **Cloud Control Plane (`infra/relay`):**
  - Cloudflare Worker + Postgres + Durable Objects (`HookInboxObject`) + Clerk identity + Cloudflare Tunnel management (`ManagedEndpointProvider.ts`).

---

## 3. What Already Exists in `t3code` (Verified Against Source)

### 3.1 Storage, Event Log, Snapshots & Projections

- **Database engine (`apps/server/src/persistence/Sqlite.ts`):**
  - Single-owner SQLite WAL database (`statev2.sqlite`, `PRAGMA journal_mode = WAL`, `synchronous = NORMAL`, `auto_vacuum = INCREMENTAL`, `WAL_SIZE_LIMIT_BYTES = 128 MiB`, 190+ migrations).
  - Write pipeline (`docs/internals/01_architecture.md`, `apps/server/src/orchestration-v2/Orchestrator.ts`, `EventSink.ts`, `EffectWorker.ts`): commands serialize through `Orchestrator`, decide events, and `EventSinkV2` atomically commits **events + materialized projections + command receipts + outbox effects** in one SQLite transaction before publishing to in-memory `PubSub`.
- **Event log & cursor identity (`apps/server/src/persistence/OrchestrationEventStore.ts`):**
  - Monotonic `sequence` (`AUTOINCREMENT`) across `project` and `thread` aggregates.
  - **`eventLogId` epoch guard (`OrchestrationEventStore.ts:133-142`):** Every server run records `event-log-run:<id>` with head sequence; `holdsCursor({ sequence, eventLogId })` detects database restores from backup so sequence reuse never corrupts client state.
  - **Bounded retention (`apps/server/src/orchestration-v2/ProjectionMaintenance.ts:71`):** `RETAINED_EVENT_HISTORY = Duration.days(1)`. Projections are authoritative; the event log is only a short replay tail, not an infinite rebuildable log.
  - **In-memory coalesced change log (`apps/server/src/orchestration-v2/ShellChangeLog.ts`):** `makeShellChangeLog(2_048)` tracks the latest change per project/thread in RAM so shell resumes can send one current row per changed aggregate instead of replaying every intermediate event.

### 3.2 Real-Time Sync, Wire Compression, Coalescing & Flow Control

- **WebSocket & HTTP Compression:**
  - `apps/server/src/server.ts:460` enables `websocket: { perMessageDeflate: true }` on the Effect RPC WebSocket server.
  - HTTP responses use `apps/server/src/httpCompression.ts` (gzip/br) + conditional ETags (`httpConditional.ts`).
- **Shell Sync (`apps/server/src/orchestration-v2/ShellStream.ts`):**
  - **Partial active snapshots:** Initial shell sends active projects + open threads + only the `NEWEST_SETTLED_KEPT = 25` newest settled threads (`ShellStream.ts:268`), omitting archived threads, older settled threads, and idle subagents.
  - **3-way resume planner (`planShellResume`, `ShellStream.ts:85-133`):** Chooses between:
    1. `changes` (from `ShellChangeLog` if `<= SHELL_RESUME_MAX_CHANGED_ROWS = 50` rows changed),
    2. `events` (SQLite replay if gap `<= SHELL_RESUME_MAX_GAP = 1_000` and raw payload `<= 8 MiB`), or
    3. `snapshot` fallback.
  - **Digest-gated identity dedupe (`projectIdentitiesDigest`, `ShellStream.ts:172-203`):** SHA-256 digest of project repository identities lets resuming clients skip re-sending unchanged repository roots.
  - **Canonical config digest (`packages/contracts/src/canonicalDigest.ts`):** Deterministic 64-bit FNV-1a digest over canonical JSON avoids redundant `ServerConfig` resends on reconnect.
  - **Per-key live coalescing (`bufferShellLiveStream`, `ShellStream.ts:206-229`):** Coalesces live deltas by `project:<id>` / `thread:<loc>:<id>` under `LiveStreamBudget`.
- **Lazy Thread Sync (`apps/server/src/orchestration-v2/ThreadStream.ts`, `packages/client-runtime/src/state/threads.ts`):**
  - **Strictly on-demand:** Clients do *not* subscribe to threads unless a viewer opens them (`ThreadViewers.ts`). Background prefetch uses bounded HTTP snapshots (`saveLatestPage`) without subscribing.
  - **Bounded windows & gap paging:** `buildBoundedThreadStreamSnapshot` trims off-window messages, supports `detach` + `historyGapCursor` (jumping to old entries creates a gap instead of downloading intermediate pages), caps checkpoint file lists (`capProjectionCheckpointFilesForWire`), omits raw tool/command output bodies (`WireProjection.ts`), deduplicates shared bodies (`dedupeSnapshotBodies`), and supports compact ID tables (`orchestrationV2IdTable.ts`).
  - **Resume limits (`ThreadStream.ts:31-36`):** `THREAD_RESUME_MAX_REPLAY_EVENTS = 128`, `THREAD_RESUME_MAX_REPLAY_ENCODED_BYTES = 1 MiB`; beyond that, falls back to a bounded snapshot.
  - **Live event coalescing (`apps/server/src/orchestration-v2/ThreadLiveEventCoalescer.ts`):** `COALESCE_WINDOW = 50 ms`, `MAX_PENDING_UPDATES = 512`, coalescing streaming assistant messages, reasoning, and running tool items by entity key.
  - **Subscriber backpressure (`apps/server/src/orchestration-v2/LiveStreamBudget.ts`):** `LIVE_STREAM_MAX_ITEMS = 1_000`, `LIVE_STREAM_MAX_SERIALIZED_BYTES = 8 MiB`. Slow subscribers hit `LiveStreamBufferError` and must resume from their last sequence.
- **Plane-3-Style Out-of-Band Streams:**
  - **`CommandOutputHub` (`apps/server/src/orchestration-v2/CommandOutputHub.ts`):** Live command stdout/stderr completely bypasses SQLite and orchestration events. Streams only to clients that expand a command row, coalesced at `100 ms` intervals (`500 ms` replace cadence if subscriber overflows `16 KiB` pending append).
  - **PTY Terminal Output (`apps/server/src/terminal/OutputProtocol.ts`):**
    - `withOutputWindow` implements an **RTT-adaptive BDP sliding byte window** (`64 KiB` initial -> `1 MiB` max, bounded to `MAX_LINK_QUEUE_MS = 60 ms` of queueing so terminal bursts never head-of-line-block RPC responses on the same WebSocket).
    - `10 ms` burst coalescing (`OUTPUT_WINDOW_NANOS = 10_000_000n`) concatenates consecutive output events per terminal while keeping single keystroke echo immediate.
    - Count-windowed batched ACKs (`MAX_PENDING_CHUNKS = 8`) prevent 1-ACK-per-chunk stalls on high-RTT links for `subscribeShell`, `subscribeThread`, and `subscribeServerConfig`.

### 3.3 Cryptographic Identity, Auth, Multi-Environment & Peer Links

- **Cryptographic Environment Identity (`apps/server/src/cloud/environmentKeys.ts`):**
  - Every `t3code` environment *already* generates and persists a durable **Ed25519 keypair** (`EnvironmentSigningKey`, stored in `ServerSecretStore` under `cloud-link-ed25519-key-pair`) alongside a stable `EnvironmentId` (`ServerEnvironment.ts`).
  - `packages/shared/src/relayJwt.ts` signs/verifies Ed25519 JWTs and already supports verifying **ML-DSA-65** post-quantum relay signatures (`CloudMintKeys.ts` key manifest rotation).
- **Client Auth & Pairing (`apps/server/src/auth/`, `docs/internals/04_environment-auth.md`):**
  - Scoped sessions (`RpcAuthorization.ts`), **ES256 DPoP** proof-of-possession token binding (`dpop.ts`), short-lived WebSocket upgrade tickets (no long-lived tokens in WS URLs), one-time pairing links (`PairingGrantStore.ts`), optional `requireConnectDeviceApproval` (key-thumbprint approval gating), and direct-route key-bound pairing (`bindToSessionKey`).
- **Multi-Route Client Connection Engine (`packages/client-runtime/src/connection/`):**
  - `EnvironmentRegistry` + `EnvironmentSupervisor` + `ConnectionDriver` manage per-environment connections across `Primary`, `Bearer` (LAN / Tailnet / custom HTTPS), `Relay` (T3 Connect / `cloudflared`), and `Ssh` targets (`model.ts`, `routes.ts`).
  - **Direct route racing & seamless upgrade (`driver.ts`, `supervisor.ts`):** Gives direct LAN/Tailnet routes a `500 ms` head start (`ROUTE_CHECK_HEAD_START_MS`) over relay; if relay connects first, checks better routes every `60 s` (`BETTER_ROUTE_CHECK_INTERVAL_MS`) and connects the better route *beside* the live socket before switching.
  - **`PrivateNetworkListener` (`apps/server/src/environment/PrivateNetworkListener.ts`) & `DirectEndpoints.ts`:** Automatically opens private-network listeners on RFC 1918 LAN and Tailscale interfaces (suppressing LAN on Linux VMs / cloud metadata hosts `169.254.169.254`) and advertises `ServerDirectEndpoint`s to connected clients.
- **Server-to-Server `PeerLinks` (`apps/server/src/peer/`):**
  - `PeerLinks.ts` links one environment to another over `/mcp` using OAuth (`t3code-peer-link`), enforcing downward-only `T3-Mode-Limit` ceilings and immutable `linkOrigin` fencing (`apps/server/src/mcp/linkOrigin.ts`).
  - `PeerThreadRelay.ts` proxies a linked environment's thread stream read-only over SSE (`PEER_LINK_THREAD_STREAM_ROUTE`, `20 s` heartbeat, `75 s` silent timeout) plus on-demand history pages and turn-item detail fetches.
- **Always-On Uptime Scoring & Weighted Selection (Direct Seed for Preferred Anchor!):**
  - **`apps/server/src/cloud/alwaysOn.ts`:** Records 5-minute reachability slots over a 3-day rolling window (`SLOTS_PER_DAY = 288`, `HISTORY_DAYS = 3`). `classifyAlwaysOn` returns `true` if the node answered >= 22h/day in 2 of the last 3 days, `false` if missed in 2 of 3, and publishes `alwaysOn?: boolean` on `ExecutionEnvironmentDescriptor`.
  - **`packages/client-runtime/src/load-balancing.ts`:** `chooseLoadBalancedEnvironment` scores environments by `weight * cpuCount * (1 - cpuUtilization) * memoryAvailable` and strictly prefers `alwaysOn !== false` machines over portable laptops.

### 3.4 Git Checkpoints & Attachments

- **Checkpoints (`apps/server/src/checkpointing/CheckpointStore.ts`, `vcs/GitVcsDriver.ts`):**
  - Stored as **hidden Git refs** inside the local repo (never mutating user branches). Diffs (`diffCheckpoints`) are computed lazily on demand with `maxOutputBytes`, `numstat`/`patch`, and `filePaths` filtering.
  - Captures run post-turn via `EffectOutbox` (`CheckpointCaptureService.ts`), clean HEADs skip working-tree scans (`captureHeadCheckpoint`).
- **Attachments (`apps/server/src/attachmentStore.ts`, `assets/AttachmentUpload.ts`, `AssetAccess.ts`):**
  - Content-hashed deterministic IDs (`chatAttachmentStableKey`: `sha256(bytes)` + messageId/index).
  - Uploads travel over standalone HTTP requests (surviving WebSocket drops); reads use signed, device/inode-verified bearer asset URLs.

---

## 4. Concrete Discovery & Bandwidth Bottlenecks in Current Code

These are mechanisms in the audited code that may explain multi-machine pain points. Theo Browne's video raises the many-connections problem (row 2); the other rows are our own findings:

| Bottleneck | Exact Code Location & Mechanism | Real-World Impact |
| :--- | :--- | :--- |
| **1. No Serverless Discovery (Central Relay or Manual URLs)** | `packages/client-runtime/src/relay/discovery.ts`, `apps/server/src/cloud/ManagedEndpointRuntime.ts`, `apps/server/src/environment/RemoteOpenTargets.ts:39-118` | `RemoteOpenTargets.ts` only reads the OS hostname to format `<host>.local` hints for editor links; **zero mDNS/DNS-SD advertisement or browsing exists**. Without T3 Connect (`infra/relay` + Clerk + `cloudflared`), users must manually paste pairing links, set up Tailscale, or configure SSH. |
| **2. $O(C \times N)$ Persistent Client Sockets + Active Peer Probing** | `packages/client-runtime/src/connection/layer.ts:127-160` (`adoptDiscoveredEnvironments`), `supervisor.ts:103` (`BETTER_ROUTE_CHECK_INTERVAL_MS = 60_000`), `apps/server/src/peer/PeerLinks.ts:65-70` (`list` probes) | Every client opens a live WebSocket, runs `subscribeServerConfig` + `subscribeShell` + keepalive pings, and probes alternate routes for **every** saved environment. Every server `PeerLinks.list` actively HTTP-probes all peers (`3 s` timeout). On cellular/slow links with $N$ hosts, idle keepalives, reconnect storms, and parallel shell handshakes consume battery and bandwidth. |
| **3. No Node-to-Node Caching / Sleeping-Laptop Blackout** | `docs/internals/01_architecture.md:3-6`, `apps/server/src/peer/PeerThreadRelay.ts:43-46` | Execution *and* read authority live strictly on the owning host (`PeerThreadRelay` holds nothing once the client disconnects). When a laptop sleeps, mobile/web clients cannot pull missing thread deltas, checkpoints, or diffs from an always-on desktop/homelab anchor. |
| **4. Replay Cliffs Force Full Snapshot Transfers on Slow Links** | `ProjectionMaintenance.ts:71` (`RETAINED_EVENT_HISTORY = 1 day`), `ShellChangeLog.ts:12` (RAM-only, lost on restart), `ShellStream.ts:46-51` (`50` rows / `1,000` events / `8 MiB`), `ThreadStream.ts:31-36` (`128` events / `1 MiB`), `LiveStreamBudget.ts:19-20` (`1,000` items / `8 MiB`) | If a client on a slow/intermittent link disconnects >24h, reconnects after a server restart, falls behind `8 MiB`, or misses >128 thread events / >50 shell rows, the server falls back to sending a full bounded snapshot. Repeated disconnects on congested links re-trigger snapshot transfers and HTTP `ServerConfig` refreshes. |
| **5. Single-Stream WebSocket / Plain-HTTP LAN Trade-Offs** | `apps/server/src/server.ts:460`, `apps/server/src/peer/PeerLinks.ts:182-231`, `DirectEndpoints.ts:59-62` | Direct LAN routes run over plain HTTP (requiring `sendsInClear` / `bindToSessionKey` guards and IPv4-only binds) because self-signed TLS certs fail browser/OS trust. Remote WAN traffic without Tailscale requires `cloudflared` + Cloudflare edge termination rather than E2E-encrypted QUIC P2P with NAT hole-punching. |
| **6. No Content-Addressed Sync for Checkpoints / Blobs Across Peers** | `CheckpointStore.ts`, `attachmentStore.ts` | Git checkpoints live only in local hidden refs and attachments only in local `attachmentsDir` with thread-prefixed UUIDs; there is no Merkle/BLAKE3 content-addressed blob protocol (`iroh-blobs` / git packfile delta pull) to replicate or lazily fetch checkpoints/diffs across peers. |

---

## 5. Gap Analysis: Current `t3code` vs. 3-Plane Serverless Mesh Architecture

| Target Pillar | Exists Today in `t3code` | Missing / Gap to Build |
| :--- | :--- | :--- |
| **Layer-7 Identity & Transport (`iroh` / QUIC P2P)** | Durable per-env Ed25519 keypair (`EnvironmentSigningKey`), stable `EnvironmentId`, ES256 DPoP client keys, `requireConnectDeviceApproval` thumbprints, `PrivateNetworkListener`, Tailscale/SSH adapters. | **1)** `iroh` QUIC endpoint using/deriving from `EnvironmentSigningKey` (Ed25519 `NodeId`).<br>**2)** Root-signed device/node certificate chain (QR/invite pairing without Clerk/relay).<br>**3)** Automatic LAN mDNS discovery (`iroh` local swarm discovery) + WAN DHT/DNS + stateless encrypted relay fallback (no `cloudflared` or Tailscale required).<br>**4)** Browser bridge story (browsers lack raw UDP/QUIC P2P; desktop/mobile/server run native iroh, web connects via local/anchor server or WebTransport). |
| **Plane 1 — Tiny Gossip Digests (`iroh-gossip` / SWIM)** | `projectIdentitiesDigest`, `canonicalJsonDigest`, `eventLogId + sequence` watermarks, `alwaysOn` uptime classifier, `HostResourcesSnapshot` telemetry. | **1)** Signed per-node **Mesh Digest** frame (~200–500 bytes: `nodeId`, `envId`, `alwaysOn`, `uptimeScore`, `shellWatermark { eventLogId, seq }`, `threadDigestMerkleRoot`, `activeThreadCount`, `capabilities`, `timestamp`).<br>**2)** `iroh-gossip` topic scoped to the user's mesh root key (authenticated/encrypted).<br>**3)** Client/peer membership table fed by gossip instead of $O(C \times N)$ WS sockets and HTTP `PeerLinks.list` probes. |
| **Plane 2 — Lazy Content-Addressed Deltas + Preferred Anchor** | Bounded lazy `ThreadStream` / `threadHistoryPaging` / `detach` gaps, `ShellChangeLog`, `PeerThreadRelay` SSE proxy, `chooseLoadBalancedEnvironment` (`alwaysOn` + CPU/RAM scoring), `chatAttachmentStableKey` SHA-256 hashing. | **1)** Content-addressed, encrypted **Thread/Shell Delta Capsules** (immutable chunks keyed by hash: `(envId, threadId, seqRange)` + Git checkpoint packfile/diff blobs + attachments).<br>**2)** Deterministic **Preferred Anchor election** extending `alwaysOn.ts` + `chooseLoadBalancedEnvironment` (weighted score: `alwaysOn`, AC power/server class, uptime history, bandwidth/storage budget, tie-broken by `NodeId`).<br>**3)** Background push of encrypted delta capsules from portable nodes (laptops) to elected Anchor(s) *only when idle/on fast link*, so sleeping laptops remain readable offline/on mobile via Anchor lazy pull. |
| **Plane 3 — Direct Coalesced Live Streams** | **Largely solved!** `CommandOutputHub` (100 ms/500 ms), `ThreadLiveEventCoalescer` (50 ms), `terminal/OutputProtocol.ts` (`withOutputWindow` RTT-adaptive 64 KiB–1 MiB BDP window + 10 ms PTY coalescing), `LiveStreamBudget`. | **1)** Run Plane 3 over dedicated **direct QUIC streams** (one QUIC stream per terminal/command/live thread — eliminating WebSocket TCP head-of-line blocking!).<br>**2)** Optional Mosh-style terminal screen-state prediction/diffing (e.g., leveraging the already-vendored `native/libghostty-vt` terminal state engine!) for ultra-high-RTT/lossy cellular links. |
| **Trusted Computing / MicroVM Isolation** | `linkOrigin` fencing (`apps/server/src/mcp/linkOrigin.ts`), `T3-Mode-Limit` downward intersection, `TaskFolders` human approval checks, `GitVcsDriver.RepositoryHooks` digest-verified push hook approval, `secret-provider-*` references. | **1)** Hard boundary keeping coding-agent MicroVMs **off the iroh mesh** (no mesh private key inside VM; host supervisor owns `EnvironmentSigningKey` and emits signed digests/diff hashes).<br>**2)** Host-mediated approval & L7 outbound credential injection proxy so agents never hold raw API keys or mesh credentials. |

---

## 6. Concrete Integration Seams in `t3code`

A worker agent should **not** rewrite orchestration, SQLite projections, or React UI. Every required hook already has a clean Effect service or contract seam:

1. **Rust Sidecar Pattern (proven by `native/resource-monitor`):**
   - Add `native/mesh-transport/` (Cargo crate using `iroh`, `iroh-gossip`, `iroh-blobs` or framed QUIC ALPNs).
   - Follow `apps/server/src/resourceTelemetry/ResourceMonitorBinary.ts` + `apps/desktop/src/backend/DesktopBackendConfiguration.ts` for binary discovery, spawning, and Electron bundling.
   - Communicate between `apps/server` (Node/Effect) and `t3-mesh-transport` over local Unix domain socket / named pipe / loopback framed JSON-RPC or length-prefixed binary IPC (avoiding N-API ABI coupling across Node 26 / Electron / mobile).
   - For `apps/mobile` / `apps/mobile-nitro`, the same Rust core crate can later expose a thin UniFFI / Nitro C++ bridge.

2. **Contracts Seam (`packages/contracts/src/`):**
   - Extend `packages/contracts/src/environment.ts` (optional `meshNodeId`, `meshRole: "anchor" | "leaf"`, `anchorScore`) and `packages/contracts/src/peerLink.ts` (peer discovery / mesh transport address kind `iroh://<nodeId>` alongside `http`/`https`).
   - Add `packages/contracts/src/meshSync.ts` defining `MeshDigest`, `MeshAnchorClaim`, `MeshDeltaEnvelope`, and `MeshDeviceCertificate` via `Effect/Schema`.

3. **Server Identity & Discovery Seam (`apps/server/src/`):**
   - **Identity:** Reuse `EnvironmentSigningKey` (`apps/server/src/cloud/environmentKeys.ts`) — note: verify whether to derive a dedicated subkey via HKDF or share the Ed25519 keypair with explicit domain separation so T3 Connect JWT signing and iroh QUIC identity never cross-sign each other. **(Recommendation: derive a domain-separated Ed25519 mesh identity key from a persisted mesh seed in `ServerSecretStore`, signed by `EnvironmentSigningKey` or a user Mesh Root key.)**
   - **Peer discovery & resolution:** Plug a `MeshPeerResolver` Effect service into `apps/server/src/peer/PeerLinks.ts` (`resolve` and `list`) so linked peers resolve via local gossip cache + iroh QUIC ALPN without manual IPs or `LIST_PROBE_TIMEOUT` HTTP storms.
   - **Anchor election telemetry:** Read `readAlwaysOn` (`apps/server/src/cloud/alwaysOn.ts`) + `HostPowerMonitor` (`apps/server/src/background/HostPowerMonitor.ts`) + `ResourceTelemetry` (`apps/server/src/resourceTelemetry/`).

4. **Server Sync & Replication Seam (`apps/server/src/orchestration-v2/` & `apps/server/src/ws.ts`):**
   - **Plane 1 digest producer:** Subscribe to `OrchestrationEventStore.streamProjectedApplicationEvents` (or `EventSinkV2` post-commit hook) with a **1–5 s debounce** to publish updated `(eventLogId, headSequence, threadDigestRoot)` to the `iroh-gossip` mesh topic.
   - **Plane 2 delta exporter/importer:** Export per-thread encrypted delta capsules from `EventStoreV2.read` + `ProjectionStoreV2` + `CheckpointStore.diffCheckpoints` + `attachmentStore`; serve lazily over a dedicated iroh ALPN (`/t3/sync/1`) or via `PeerThreadRelay.ts`.
   - **Plane 3 transport:** Proxy/bridge existing `ws.ts` RPC & `OutputProtocol.ts` streams over multiplexed iroh QUIC streams (`/t3/rpc/1`, `/t3/pty/1`) — initially tunneling the existing Effect RPC protocol over a QUIC stream per channel before refactoring individual streams.

5. **Client Connection Runtime Seam (`packages/client-runtime/src/connection/`):**
   - `model.ts` (`ConnectionTarget` union): Add `MeshConnectionTarget` (`environmentId`, `nodeId`, `relayHints`, `label`).
   - `routes.ts` (`ConnectionRouteKind`): Add `"mesh"` with priority above `"relay"` (T3 Connect) and alongside/above `"tailnet"`, with `routeKeepsItsHost = true` (since iroh authenticates the Ed25519 `NodeId` end-to-end regardless of IP/network change!).
   - `layer.ts`: Feed `EnvironmentRegistry` from a new `MeshEnvironmentDiscovery` service (mirroring `RelayEnvironmentDiscovery` in `packages/client-runtime/src/relay/discovery.ts`) **without eagerly opening full WebSockets to idle/background environments** — populate sidebar shell summaries from Plane 1 gossip digests and open a Plane 2/3 connection lazily when the user interacts with a host or thread!

---

## 7. Upstream-Friendly Architectural Roadmap (PR 1 → PR 5)

To make this work reviewable and adoptable by `pingdotgg/t3code` maintainers—aligned with Theo's note in `AGENTS.md` ("complexity belongs at the adapter boundary; fight scope creep; smallest model that makes the correct behavior unsurprising")—every mesh capability is designed as an **opt-in Effect adapter** behind narrow, pure-TypeScript contracts rather than a rewrite of core orchestration or transport.

### 7.1 Upstreamability & Separation-of-Concerns Principles

1. **Zero hard dependency on Rust or `iroh` in core:**
   - All wire types (`MeshDigest`, `PeerDiscoveryRecord`, `AnchorDeltaEnvelope`, `SandboxApprovalDigest`) live as pure-TS `Effect/Schema` definitions in `packages/contracts`.
   - Core `apps/server` and `packages/client-runtime` depend *only* on narrow `Context.Service` interfaces (`PeerDiscoveryProvider`, `PeerDigestBus`, `AnchorSyncStore`, `SandboxApprovalBridge`), never on `iroh`, `mdns`, or any Cargo crate.
   - Isolated transport packages follow the exact workspace convention of `packages/tailscale` (`@t3tools/tailscale`) and `packages/ssh` (`@t3tools/ssh`), depending only on `@t3tools/contracts`, `@t3tools/shared`, and `effect`.
2. **Opt-in composition via Effect `Layer` + config flags (zero cost when off):**
   - Default runtime wiring provides no-op `Layer.succeed(...)` implementations for `PeerDiscoveryProvider`, `PeerDigestBus`, and `AnchorSyncStore`.
   - Single-node, local-only, and T3 Connect users incur **zero** startup cost, **zero** background traffic, **zero** spawned sidecars, and **zero** breaking changes to existing HTTP/WebSocket/Tailscale/SSH/T3 Connect routes.
   - Native sidecars follow the proven `native/resource-monitor` + `ResourceMonitorBinary.ts` + `DesktopBackendConfiguration.ts` pattern: dynamically located, lazily spawned only when enabled, and communicating over local IPC so Node 26 / Electron ABI compatibility is never coupled to native bindings.
3. **Graceful cross-surface fallback (`web` / `desktop` / `mobile` / `mobile-nitro`):**
   - Native surfaces (`apps/server`, `apps/desktop`, and later `apps/mobile` / `apps/mobile-nitro` via UniFFI/Nitro) can run the native `iroh` transport directly.
   - Browser surfaces (`apps/web`, `app.t3.codes`) cannot bind raw UDP/QUIC P2P sockets; they remain first-class citizens by falling back seamlessly to existing `Primary` / `Bearer` / `Relay` (T3 Connect) / `Tailscale` / `SSH` routes—or by reading Plane 1 gossip digests and Plane 2 anchor caches proxied through their local desktop or always-on anchor server.

### 7.2 Pluggable Architecture & Trust Boundaries

```mermaid
flowchart TB
  subgraph core["Core t3code (Pure TS, Zero Rust or iroh Dependency)"]
    contracts["packages/contracts (Effect/Schema Wire Contracts)"]
    server["apps/server (Orchestrator, EventSinkV2, ShellStream, ThreadStream, PeerLinks)"]
    runtime["packages/client-runtime (EnvironmentRegistry, Supervisor, ConnectionDriver)"]
    surfaces["Clients (apps/web, apps/desktop, apps/mobile, apps/mobile-nitro)"]
  end

  subgraph seams["Pluggable Effect Context.Service Interfaces (Default No-Op Layers)"]
    disc["PeerDiscoveryProvider"]
    digest["PeerDigestBus (Plane 1 Tiny Digests)"]
    anchor["AnchorSyncStore (Plane 2 Lazy Encrypted Deltas)"]
    sandbox["SandboxApprovalBridge (Host-Supervised MicroVM Boundary)"]
  end

  subgraph existing["Existing Transports (Unchanged and Always Available)"]
    direct["Direct LAN / Loopback (PrivateNetworkListener)"]
    ts["packages/tailscale"]
    ssh["packages/ssh"]
    relay["infra/relay (T3 Connect + cloudflared)"]
  end

  subgraph optional["Optional Opt-In Mesh Plugins (Layered Composition)"]
    lan["packages/discovery-lan (Pure TS mDNS / DNS-SD)"]
    irohPkg["packages/mesh-iroh (TS Adapter)"]
    irohBin["native/mesh-transport (Rust iroh + iroh-gossip Sidecar)"]
    anchorPkg["packages/anchor-sync (Weighted Anchor Election + Encrypted Delta Store)"]
    vmPkg["packages/sandbox-bridge (Untrusted MicroVM Supervisor + L7 Credential Proxy)"]
  end

  surfaces --> runtime
  runtime --> contracts
  server --> contracts

  runtime --> existing
  server --> existing

  server --> disc
  server --> digest
  server --> anchor
  server --> sandbox
  runtime --> disc
  runtime --> digest

  lan -. "Opt-In Layer" .-> disc
  irohPkg -. "Opt-In Layer" .-> disc
  irohPkg -. "Opt-In Layer" .-> digest
  irohPkg --> irohBin
  anchorPkg -. "Opt-In Layer" .-> anchor
  anchorPkg -. "Optional Blob Transport" .-> irohPkg
  vmPkg -. "Opt-In Layer" .-> sandbox
```

### 7.3 Incrementally Mergeable PR Roadmap

Every PR below is independently useful to upstream maintainers and ships behind safe defaults, even if subsequent PRs are deferred or kept out-of-tree.

---

#### PR 1 — Pluggable Discovery & Digest Seams + Optional LAN mDNS (Pure TS, Zero New Native Deps)
- **Touch points in core (kept minimal):**
  - `packages/contracts/src/peerDiscovery.ts` (new schema file: `PeerDiscoveryRecord`, `PeerDigest`, `PeerReachabilityHint`) + optional fields on `packages/contracts/src/peerLink.ts`.
  - `apps/server/src/peer/PeerDiscoveryProvider.ts` & `PeerDigestBus.ts` (narrow `Context.Service` definitions + default `Layer.succeed` no-op layers).
  - `apps/server/src/peer/PeerLinks.ts`: consult cached `PeerDigestBus` entries before falling back to active HTTP `LIST_PROBE_TIMEOUT` probing in `list` and `resolve`.
  - `apps/server/src/orchestration-v2/EventSink.ts` (or `OrchestrationEventStore.streamProjectedApplicationEvents` subscriber): emit debounced `(eventLogId, headSequence, activeThreadCount)` ticks to `PeerDigestBus`.
- **New isolated package/module:**
  - `packages/discovery-lan/` (`@t3tools/discovery-lan`, pure TS, zero Rust): optional mDNS / DNS-SD LAN advertisement & browsing implementing `PeerDiscoveryProvider` (gated by explicit config/flag, suppressed on cloud VMs using `DirectEndpoints.ts`'s existing VM/metadata guard).
- **Upstream value on its own:**
  - Immediately stops `PeerLinks.list` from issuing synchronous HTTP probe bursts against unreachable/sleeping peers.
  - Gives home/office LAN users automatic zero-config peer discovery without T3 Connect, Tailscale, or manual IP entry—replacing the hostname-only hint in `RemoteOpenTargets.ts`.
- **Non-goals / rollback safety:**
  - No WAN NAT traversal, no data replication, no changes to auth/DPoP/pairing security model (discovered LAN endpoints still undergo existing environment-ID verification and `PeerLinks` / DPoP auth).
  - Turning off the flag restores exact prior behavior with zero background sockets.
- **Acceptance check:**
  - `vp test run apps/server/src/peer/PeerLinks.test.ts packages/discovery-lan/` verifying (a) cached digest short-circuits HTTP probe in `PeerLinks.list`, (b) default no-op layer passes all existing tests unchanged, and (c) two local server instances discover each other over loopback/LAN fixture without manual URLs.
  - `vp run check:changed` passes cleanly.

---

#### PR 2 — Slow-Link Resilience & Client Connection Budgeting (Pure TS, Benefits All Transports)
- **Touch points in core (kept minimal):**
  - `packages/client-runtime/src/connection/layer.ts` & `supervisor.ts`: introduce a connection budget / lazy-standby mode so `adoptDiscoveredEnvironments` does not keep full eager WebSockets + `subscribeShell` + 60 s route probes open to idle/background `alwaysOn: false` or unviewed environments when passive metadata/digests are fresh.
  - `apps/server/src/orchestration-v2/ShellChangeLog.ts` & `ProjectionMaintenance.ts`: persist compact aggregate change watermarks in SQLite (surviving server restarts) and make event retention/replay budgets configurable for slow links (`RETAINED_EVENT_HISTORY`, `SHELL_RESUME_MAX_CHANGED_ROWS`, `THREAD_RESUME_MAX_REPLAY_EVENTS`) so intermittent clients stay on delta catch-up rather than repeatedly hitting full-snapshot fallback cliffs.
  - `apps/server/src/orchestration-v2/ThreadStream.ts`: optional lightweight delta-summary check before falling back to a full bounded snapshot.
- **New isolated package/module:**
  - None (pure improvements inside existing `packages/client-runtime` and `apps/server/src/orchestration-v2/`).
- **Upstream value on its own:**
  - Aims to reduce traffic on slow connections for **every existing transport** (T3 Connect, Tailscale, LAN, SSH) without introducing any new protocol or binary.
  - Cuts mobile battery drain and idle cellular RX/TX across multi-host setups with $N$ linked machines.
- **Non-goals / rollback safety:**
  - No wire-breaking schema changes; older clients and servers negotiate new resume hints via existing advertised capabilities (`docs/internals/05_remote.md`).
  - Guarded by capability flags so fallback to current eager WS + snapshot behavior is trivial.
- **Acceptance check:**
  - `vp run report:wire run --out /tmp/wire-pr2.json` and `vp run report:wire compare <baseline> /tmp/wire-pr2.json` demonstrating measurable RX+TX reduction across reconnects, server restarts, and multi-environment idle scenarios.
  - `vp test run apps/server/benchmarks/transferBudgetV2.integration.test.ts apps/server/benchmarks/wireTransferBenchmark.integration.test.ts packages/client-runtime/benchmarks/wireEfficiency.test.ts`.

---

#### PR 3 — Opt-In Serverless Layer-7 Transport & Plane 1 Gossip (`packages/mesh-iroh` + `native/mesh-transport`)
- **Touch points in core (kept minimal):**
  - `packages/contracts/src/meshSync.ts`: `MeshDeviceCert`, `MeshDigest` (<500 B signed payload), `MeshPeerStatus`.
  - `packages/client-runtime/src/connection/model.ts` & `routes.ts`: add optional `MeshConnectionTarget` and `"mesh"` route kind (`routeKeepsItsHost = true`, priority above `"relay"`).
  - `apps/server/src/server.ts` / bootstrap wiring: register `MeshIrohLive` layer *only* when mesh config is enabled and the `t3-mesh-transport` binary is present.
- **New isolated package/module:**
  - `native/mesh-transport/` (Cargo crate using `iroh` + `iroh-gossip`, packaged identically to `native/resource-monitor`).
  - `packages/mesh-iroh/` (`@t3tools/mesh-iroh`): Effect `Layer` implementing `PeerDiscoveryProvider` and `PeerDigestBus` over local IPC to `t3-mesh-transport`, deriving a domain-separated mesh Ed25519 identity signed by `EnvironmentSigningKey` (`apps/server/src/cloud/environmentKeys.ts`) and publishing `alwaysOn` (`apps/server/src/cloud/alwaysOn.ts`) + debounced `(eventLogId, headSequence)` digests.
- **Upstream value on its own:**
  - Enables true zero-config LAN (mDNS) + WAN (QUIC hole-punching + stateless encrypted relay) peer discovery and cryptographic Ed25519 device pairing **without** Clerk, `infra/relay`, `cloudflared`, or Tailscale.
  - Replaces $O(N^2)$ peer health polling with sub-1 KiB/min `iroh-gossip` digests.
- **Non-goals / rollback safety:**
  - Core builds (`vp run build`, `vp run check`) do **not** require Rust or `cargo` unless building the optional sidecar; missing binary cleanly falls back to no-op layers with a diagnostic log.
  - Does not alter T3 Connect, Tailscale, or SSH paths; browsers continue using existing WS/HTTPS or local-server proxying.
- **Acceptance check:**
  - `cargo test --locked --manifest-path native/mesh-transport/Cargo.toml` (unit + local 2-node QUIC/gossip convergence tests).
  - `vp test run packages/mesh-iroh/` spawning two isolated servers + sidecars proving mDNS/direct discovery, root-signed cert verification, invalid-cert rejection, and idle gossip overhead `< 1 KiB/min`.

---

#### PR 4 — Opt-In Preferred Anchor Election & Plane 2 Encrypted Delta Sync (`packages/anchor-sync`)
- **Touch points in core (kept minimal):**
  - `apps/server/src/peer/PeerThreadRelay.ts`: when the owning peer is unreachable, query the optional `AnchorSyncStore` service for cached encrypted delta capsules and decrypt locally with the user's mesh data key before streaming the standard `OrchestrationV2ThreadStreamItem` format.
  - `apps/server/src/orchestration-v2/EffectWorker.ts` (or post-turn hook): notify `AnchorSyncStore` when a turn/checkpoint settles so portable nodes (`alwaysOn !== true`) opportunistically upload dirty encrypted capsules when idle/on fast links.
- **New isolated package/module:**
  - `packages/anchor-sync/` (`@t3tools/anchor-sync`): deterministic Ruckus-style weighted **Preferred Anchor** election reusing `alwaysOn` (`alwaysOn.ts`), `HostPowerMonitor.ts`, and `chooseLoadBalancedEnvironment` (`packages/client-runtime/src/load-balancing.ts`) + content-addressed AEAD-encrypted delta capsules (thread sequence ranges, Git checkpoint diff/packfile blobs from `CheckpointStore`, and SHA-256 attachments from `attachmentStore`), transport-agnostic over `iroh-blobs` or HTTP blob endpoints.
- **Upstream value on its own:**
  - Solves the "sleeping laptop blackout": users can review recent threads, checkpoints, and diffs from mobile or desktop even when the executing laptop's lid is closed—without running a centralized cloud database or storing plaintext on any relay.
- **Non-goals / rollback safety:**
  - Read-only catch-up only (execution authority remains strictly on the owning host per `docs/internals/01_architecture.md`; no multi-writer CRDT conflicts).
  - Disabling `anchor-sync` simply reverts offline peers to today's "unreachable" behavior with zero schema impact on `statev2.sqlite`.
- **Acceptance check:**
  - `vp test run packages/anchor-sync/` verifying (a) deterministic Anchor election preferring `alwaysOn: true` + AC power over portable nodes, (b) ciphertext opacity (Anchor cannot decrypt capsules without user data key), (c) laptop-offline lazy delta pull serving exact missing sequence ranges + checkpoint diff bytes, and (d) zero delta upload during active streaming turns.

---

#### PR 5 — Opt-In Trusted-Computing / MicroVM Sandbox Bridge (`packages/sandbox-bridge`)
- **Touch points in core (kept minimal):**
  - `packages/contracts/src/sandboxBridge.ts`: `SandboxDiffDigest`, `SandboxApprovalRequest`, `SandboxPolicyCeiling`.
  - `apps/server/src/mcp/linkOrigin.ts` & `apps/server/src/workspace/TaskFolders.ts`: accept host-supervised sandbox principal markers so approvals reuse existing human-approval and `GitVcsDriver.RepositoryHooks` digest verification flows.
- **New isolated package/module:**
  - `packages/sandbox-bridge/` (`@t3tools/sandbox-bridge`): host-side supervisor implementing `SandboxApprovalBridge` for untrusted coding-agent MicroVMs—keeping `EnvironmentSigningKey`, `t3-mesh-transport`, and raw provider/API secrets strictly outside the VM, publishing only host-verified workspace diff hashes/digests to `PeerDigestBus`, and mediating outbound L7 credential injection + human approval gates.
- **Upstream value on its own:**
  - Gives security-conscious homelab and enterprise users a clean, auditable privilege boundary for autonomous coding agents without weakening `t3code`'s existing `linkOrigin` / `TaskFolders` / `RepositoryHooks` trust model.
- **Non-goals / rollback safety:**
  - Does not mandate a specific hypervisor (Firecracker, Apple Virtualization.framework, QEMU/Kata plug in via a small transport adapter); zero impact when running standard local provider processes.
- **Acceptance check:**
  - `vp test run packages/sandbox-bridge/` proving (a) sandbox process receives neither mesh keys nor raw provider credentials, (b) forged digest or unapproved push/layout command is rejected by the host supervisor, and (c) approved workspace diff hash matches `CheckpointStore.diffCheckpoints` output.

---

## 8. Worker-Agent Prototype Execution Checklist (Aligned with PR 1 → PR 5)

When starting implementation in a fresh checkout, follow the PR sequence above rather than building all planes in one branch:

1. **Start with PR 1 + PR 3 spike in parallel (or PR 1 first for pure-TS reviewability):**
   - Keep `packages/contracts` changes additive and optional so existing `transferBudgetV2` `Required<>` opt-in assertions stay green.
   - Verify domain separation for Ed25519 keys: derive a dedicated mesh keypair from a persisted seed in `ServerSecretStore`, signed by `EnvironmentSigningKey` (never reuse raw T3 Connect JWT signing contexts for QUIC handshakes).
2. **Prove bandwidth wins quantitatively in PR 2 & PR 3:**
   - Capture baseline `vp run report:wire run` before editing `client-runtime` / `ShellChangeLog` / `PeerLinks`, then compare after each PR.
3. **Preserve surface parity (`AGENTS.md`):**
   - Any user-visible peer status or pairing UI must respect `packages/client-runtime` ownership so web, desktop, `apps/mobile`, and `apps/mobile-nitro` stay aligned, while gracefully hiding native-only transport toggles on browser surfaces.

---

## 9. Validation, Benchmarks & Repo Rules for the Worker Agent

Per `AGENTS.md` and `docs/internals/15_testing.md` / `16_performance-regressions.md`:

- **Targeted tests (do NOT run full `vp run -r test` unless asked):**
  - `vp test run apps/server/src/peer/PeerLinks.test.ts apps/server/src/orchestration-v2/ShellStream.test.ts`
  - `vp test run packages/client-runtime/benchmarks/wireEfficiency.test.ts`
  - `cargo test --locked --manifest-path native/mesh-transport/Cargo.toml`
- **Typecheck + Effect lint + format:**
  - `vp run check <changed-paths>` (never plain `vp check` / `vp lint` — only `vp run check` loads `@effect/tsgo` / Oxlint rules)
  - `vp run check:changed` before finishing
- **Wire & bandwidth verification (essential for proving bandwidth reduction!):**
  - `vp run report:wire run --out /tmp/wire-after.json` and `vp run report:wire compare <before> <after>`
  - `vp test run apps/server/benchmarks/transferBudgetV2.integration.test.ts`
  - `vp test run apps/server/benchmarks/wireTransferBenchmark.integration.test.ts`
- **Safety rules from `AGENTS.md`:**
  - Never touch `~/.t3/userdata` (developer's live DB).
  - Never use `pkill -f` to kill test processes.
  - Shared non-rendering client logic belongs in `packages/client-runtime`, wire schemas in `packages/contracts`, and server features as Effect services (`Effect.fn("Service.op")`).
