# Block Source Plugin Design Document

## Purpose

Enable a Block Node (BN) to receive blocks from another BN in real time by
consuming a peer's `BlockStreamSubscribeService.subscribeBlockStream` RPC as
a long-lived open-ended stream that always starts at the next block the local
BN needs. This provides cross-BN replication for deployments where the
receiving BN is not directly connected to consensus node publishers.

**Naming.** The plugin is called `block-source` (class `BlockSourcePlugin`,
config `blockSource`, metrics `block_source_*`). It is a client of a peer's
`BlockStreamSubscribeService` and does not implement that service, so the
name avoids suggesting it exposes one. It is a source of blocks for the local
BN, in the same way `BackfillPlugin` is. The existing `BlockSource` enum
attributes where a block came from (`BlockSource.STREAM_SUBSCRIPTION` for this
plugin) and is a different thing. The enum value name is still open, see
Open Question #5.

This plugin is sufficient on its own for a Tier 2 BN. It can load from block
0, follow the peer forever and refill missing blocks without any other source
plugin installed. `BackfillPlugin` is not required and this design never
assumes it is present.

## Goals

1. Continuously stream blocks from a peer into the local BN, always starting
   from the next block the local BN needs, so the local history never gains
   a gap because of this plugin.
2. Work installed alone (Tier 2). With no other source plugin the BN can load
   from block 0 and keep following the peer, and a routine check refills any
   missing blocks.
3. Prefer higher-priority peers and fail over to lower-priority peers when
   the primary is unavailable or meaningfully delayed.
4. Deliver received blocks into the local ingestion pipeline through the
   new **Unvalidated Blocks ring buffer** introduced by Epic
   [#3612](https://github.com/hiero-ledger/hiero-block-node/issues/3612)
   (story [#3614](https://github.com/hiero-ledger/hiero-block-node/issues/3614)),
   keeping this path fully isolated from the live-publisher ring.
5. **Slow path for v1**: accumulate the peer's item sets into a complete
   `BlockUnparsed`, publish one notification per block onto the
   Unvalidated Blocks ring. Verification and downstream consumers see
   a shape identical to what Backfill produces today, so no new
   consumer code is required. A **fast path** that forwards each
   `BlockItemSetUnparsed` as it arrives (lower latency, latency-
   sensitive downstream observers) is explicitly out of scope for v1
   and tracked as a follow-up.
6. Reuse the shared BN-to-BN client stack
   (`BlockStreamSubscribeUnparsedClient` with a new streaming entry point,
   `BlockNodeSource` peer config, `PriorityHealthBasedStrategy`
   selection).
7. Provide operator instrumentation (metrics, logs) that make replication
   lag, reconnects, and failover visible.
8. Tag every plugin-injected notification with a `BlockSource` value
   (`STREAM_SUBSCRIPTION`) so downstream consumers can attribute the origin
   of each block for metrics, dashboards, and their own routing decisions.
   `BackfillPlugin` sets `BlockSource.BACKFILL` on the same ring when
   it migrates onto the Unvalidated Blocks ring buffer, so the
   `BlockSource` value on a ring notification is the plugin-injected
   attribution and consumers can distinguish producers without content
   inspection.

## Non-Goals

1. Depending on `BackfillPlugin`, the peer's tip or the peer's status. This
   plugin never calls `serverStatus` and never uses a peer tip to choose
   where to start. Every request starts at the local next block.
2. Filling history below the block the first run starts at, other than a
   configured start block (default 0). A future "fill gaps from 0" option
   that audits the whole local history against a peer may be offered in a
   later version and is not excluded by this design.
3. Reworking the `StreamPublisherPlugin`, `VerificationServicePlugin`, or
   the existing item ring. The design deliberately uses a separate ring
   buffer so the well-tested publisher path is untouched.
4. Multi-source aggregation. Only one peer streams to us at a time; the
   others are standby, and only one forwarder feeds a queue.
5. Fast-path (per-item-set) delivery in v1. V1 ships the slow path
   only; the fast path is a planned follow-up (see Future Work).
6. Running on the same BN as the `StreamPublisherPlugin`. The two must not be
   deployed together (see [Deployment Constraints](#deployment-constraints)).

## Terms

- **Block Source**: This plugin. Consumes a peer BN's
  `subscribeBlockStream` RPC as an open-ended stream
  (`end_block_number = uint64_max`) that starts at the local next block.
- **Peer BN**: Another Block Node instance that exposes
  `BlockStreamSubscribeService`. Described by a `BlockNodeSourceConfig`
  entry in the peer-sources JSON file.
- **Local Tip**: The last block the local BN has available, or, if the BN
  does not store blocks, the last block it knows it has received and
  forwarded. If the BN has no blocks the local tip is the configured start
  block minus one (block 0 is requested by default).
- **Next Block**: `local tip + 1`. Every subscribe request uses it as
  `start_block_number`. It is never `uint64_max` and never derived from a
  peer.
- **Open-Ended Stream**: The RPC mode where the client requests an
  `end_block_number` of `uint64_max`, signalling that the server should keep
  streaming new blocks as they become available. The start can be anywhere
  from the live tip to the very first block, so the same mode serves a "from
  0" load that continues forever as well as a node that is already at the
  live edge. The stream continues until the client half-closes or the
  connection breaks. If the peer does not have the requested start block it
  answers "not available" and the plugin tries again, it never skips ahead.
- **Missing Blocks Check**: A routine check of the local block ranges between
  the start block and the local tip that finds holes and refills each one
  with a bounded subscribe request to a peer.
- **Slow Path (v1)**: Delivery path shipped in v1. Item sets from the peer
  are accumulated by the `SubscribedBlockForwarder` until a complete block
  is assembled, then delivered as a single whole-block (`BlockUnparsed`)
  notification on the Unvalidated Blocks ring. Simplest downstream contract:
  the shape matches what Backfill produces today, verification needs no new
  session type. Trade-off: one block-assembly interval of extra latency vs.
  the peer's wire feed.
- **Fast Path / Immediate Streaming Mode (future)**: Future delivery path,
  not in v1. Each `BlockItemSetUnparsed` is forwarded onto a queue as it
  arrives, for latency-sensitive downstream consumers such as a Tier 2 RFH
  observer. Needs a forwarder that makes the same ordering guarantees as
  the publisher on a queue the verification plugin can consume, which is
  why it is sequenced after v1.
- **Unvalidated Blocks Ring**: The new ring buffer added by Epic #3612
  (story #3614) for full blocks that have not yet been verified locally.
  Sources include backfill, this plugin, and gossip. Isolated from the
  live-publisher item ring so this plugin cannot back-pressure the live
  path.
- **Meaningfully Delayed**: A peer that is still reachable but not
  delivering blocks at the expected cadence. Detected client-side by
  `time_since_last_BlockEnd > staleThresholdMs`. Triggers failover to a
  lower-priority peer, unless every peer is stalled (see Source Selection
  and Failover).
- **Active Peer**: The single peer the plugin is currently streaming from. At
  most one at any time.
- **Failover**: Terminating the current subscribe stream (marking the peer
  degraded in `SourceHealth`) and opening a new subscribe stream against the
  next selectable peer, again at the local next block.
- **SubscribedBlockNotification**: Ring message this plugin publishes. In v1
  it carries a complete `BlockUnparsed` (slow path) plus attribution
  metadata (`BlockSource.STREAM_SUBSCRIPTION`, peer `node_id`, and the
  assembled `block_number`). The future fast path will use a separate
  notification type for items, so a consumer handles only the notification
  it cares about and can subscribe to just one of them.

## Entities

- **`BlockSourcePlugin`** implements `BlockNodePlugin`. Registers itself,
  starts the streaming loop on `start()`, tears it down on `stop()`.
- **`BlockSourceConfiguration`** -- `@ConfigData("blockSource")`
  record with peer-sources file path, thresholds, tuning knobs. No
  delivery-mode toggle in v1 (slow path is the only mode shipped).
- **`BlockSourceConfigExtension`** implements
  `com.swirlds.config.api.ConfigurationExtension`, discovered via the JPMS
  `provides` clause in `module-info.java` (same pattern
  `BackfillConfigExtension` uses). Its sole job is to return
  `Set.of(BlockSourceConfiguration.class)` from `getConfigDataTypes()`,
  which makes the `@ConfigData("blockSource")` record visible to the
  platform config framework and its values injectable into the plugin.
- **`SubscribeSessionRunner`** -- long-lived loop that owns active peer
  selection, computes the local next block, opens one streaming subscribe
  call at a time, runs the stale watchdog and runs the missing blocks check.
  Runs on a virtual thread. It supervises the stream, it does not receive
  the frames: those arrive on the streaming client's receiver thread (see
  `SubscribedBlockForwarder`).
- **Streaming entry point on `BlockStreamSubscribeUnparsedClient`** (new,
  `block-node/base/src/main/java/org/hiero/block/node/base/client`). The
  client's only call today, `getBatchOfBlocks(start, end)`, cannot drive an
  open-ended stream: it rejects `end_block_number < 0` (`uint64_max` is `-1L`
  in Java), collects every block into a `List` that is only returned on
  `onComplete`, so an open-ended stream would grow without bound, and it
  enforces an overall timeout that would end a long-lived stream. This
  plugin needs a new entry point with a per-frame callback that runs on the
  receiver thread and may block, a cancel handle and no overall deadline.
  It is listed as its own work item so implementation stories size it.
  Backfill already uses this client for the same API, so v1 extends it
  rather than adding another client. A v1.1 task is to rework Backfill's
  use of the client so both plugins share one implementation of the
  streaming entry point.
- **`SubscribedBlockForwarder`** -- adapter that receives frames from
  the streaming callback and forwards `SubscribedBlockNotification`s
  onto the **Unvalidated Blocks ring buffer**. Naming follows the
  publisher plugin's convention: "streaming" means data coming in over a
  gRPC stream, "forwarding" means data pushed downstream. The forwarder
  **runs on the receiver thread** of the API client. When the ring buffer
  is full the forward call parks, and that park must pause the receiver
  thread of the PBJ client. A paused receiver stops reading from the HTTP/2
  connection, which causes HTTP/2 flow control backpressure so the peer
  (block node server) slows the stream to match what the local BN can
  absorb. The forwarder must never hand frames to another thread or an
  unbounded queue, because that would remove the backpressure. v1 ships one
  strategy:
  - **`FullBlockForwardingStrategy`** (slow path) -- buffers item sets
    keyed by block number, emits one notification per `BlockUnparsed`
    when the block is complete (signalled by the peer's `BlockEnd`).
  - *`ImmediateForwardingStrategy` (fast path, "immediate streaming mode")
    is explicitly deferred to a follow-up; the forwarder's internal
    strategy interface is designed so adding it later is a drop-in
    change.*
- **Failed verification handler** -- a `BlockNotificationHandler` the plugin
  registers for failed verification notifications. For a failure whose
  `source` is `STREAM_SUBSCRIPTION` it decrements the active peer's
  `SourceHealth`, so a peer that keeps serving bad blocks goes into backoff
  and the runner fails over (see [Security](#security)). Notifications from
  other sources are ignored. See Open Question #6 on whether to keep it.
- **`SourceHealth` / `PriorityHealthBasedStrategy`** -- reused from
  `backfill`. See Open Question #3 for shared-code location.
- **`BlockNodeSourceConfig`** (proto) -- reused as-is; peer's `subscribe_port`
  field is used to dial the subscribe endpoint.

## Design

### Peer Configuration

Peers are configured in an external JSON file whose path is set via
`blockSource.blockNodeSourcesPath`. The file is parsed into the shared
PBJ message `BlockNodeSource` (from
`protobuf-sources/src/main/proto/internal/block_node_source.proto`), which
wraps `repeated BlockNodeSourceConfig nodes`. Each entry carries:

- `address`, `port`, `subscribe_port`, `status_port`
- `priority` (lower = higher preference)
- `node_id`, `name`, `scheme`, `protocol`
- `grpc_webclient_tuning`

The plugin dials `subscribe_port` (falling back to `port`) for the subscribe
RPC. `status_port` is not used, because the plugin does not call
`serverStatus`.

Rationale for reusing `BlockNodeSource`: the proto already carries a
dedicated `subscribe_port` field designed for this use case, and the JSON
format is identical to what operators already maintain for Backfill.

### Source Selection and Failover

Selection reuses `PriorityHealthBasedStrategy` and reduces the peer list to
a single active peer in two steps:

1. Filter out peers currently in exponential backoff.
2. Sort by `(priority ASC, healthScore ASC)` and take the first.

There is no pre-flight call. The plugin simply opens the subscribe stream at
the local next block against the selected peer and receives either blocks or
a "not available" status. A peer that answers "not available" is treated like
any failed attempt: it is marked in `SourceHealth` and the next candidate is
tried at the same start block.

**Failover triggers:**

- **Unavailable** -- the subscribe RPC returns a terminal error status
  (`ERROR`, `NOT_AVAILABLE`, `INVALID_*`), or the transport fails (HTTP/2
  RST, connection close, gRPC deadline exceeded). Peer is marked failed in
  `SourceHealth`, backoff timer starts, next peer is selected.

- **Meaningfully delayed** -- the receiving side observes
  `time_since_last_BlockEnd > staleThresholdMs`. Current stream is
  cancelled, peer's `SourceHealth` is decremented (not fully failed -- it
  may recover), and the next peer is tried at the same next block. Because
  there is no status probe, the plugin cannot tell a slow peer from a
  network-wide stall (for example a consensus node freeze or upgrade, when
  every peer stops sending `BlockEnd`) by asking. Instead it counts
  consecutive stale rotations. When every peer has gone stale in a row with
  no block received from any of them, the stall is network-wide: the plugin
  stops degrading peers, keeps one stream open and only reports lag. The
  count resets on the next received block. Default threshold: 3x expected
  block interval (6000 ms for the current 2 s cadence).

Because every new session starts at the local next block, a failover never
skips blocks. Whatever the previous peer had partially sent is discarded and
requested again from the new peer.

Backoff is exponential per peer: `delay = initialRetryDelay x 2^(attempts-1)`,
capped at `maxBackoffMs`. Reset on successful reconnect.

### Delivery (v1 slow path)

V1 ships the **slow path** only: the plugin accumulates the peer's item
sets into a complete `BlockUnparsed` and publishes one notification per
block on the Unvalidated Blocks ring. The shape matches what Backfill
publishes today, so verification and all downstream consumers reuse the
same consumption code with no new session types.

|   Delivery   |                     Emits                      |       Latency        |               Downstream contract               |
|--------------|------------------------------------------------|----------------------|-------------------------------------------------|
| v1 slow path | one notification per assembled `BlockUnparsed` | + one block interval | Whole block, ready to verify (same as backfill) |

A future **fast path** adds a separate notification type for items
instead of extending this one, so consumers can handle (or subscribe to)
only one of the two. v1 has just this message:

```proto
message SubscribedBlockNotification {
  uint64 block_number = 1;
  BlockSource source = 2;      // STREAM_SUBSCRIPTION
  uint64 peer_node_id = 3;     // operator-assigned peer id
  BlockUnparsed full_block = 4;
}
```

**Fast path (future, not v1).** A follow-up adds an "immediate streaming
mode" that forwards each `BlockItemSetUnparsed` as it arrives, for
latency-sensitive downstream consumers (e.g. a Tier 2 RFH observer).
Verification sessions are a single type that already accept items as they
are received, so the work is not a new session type, and the complexity of
incomplete blocks does not move into verification. It stays in the plugin
that pushes the raw data, which is this plugin. It requires:

- a forwarder that gives the same guarantees as the publisher (a new
  block start before the previous `BlockEnd` means the partial block is
  dropped), on a messaging queue that verification subscribes to, so the
  existing session resolution, management and completion stay correct, and
- a no-gaps coordination between this plugin and any other source plugins
  (e.g. Backfill, Publisher, etc..) so item
  streams only start forwarding after prior blocks are fully accounted
  for and block item sets are never interleaved from multiple sources.

Both are called out in [Future Work](#future-work).

### Pipeline Integration

Injection is through the **Unvalidated Blocks ring buffer** (Epic #3612 /
story #3614), not the existing item ring. This is deliberate -- reworking
the publisher/verification hot path or contending on its single-producer
item ring would demand extensive testing and a longer development cycle.
The new ring exists specifically for full-block payloads from backfill,
this plugin, and future gossip, isolated from live-publisher back-pressure.

Flow per received frame (v1 slow path), all on the client's receiver thread:

1. The streaming client delivers a `BlockItemSetUnparsed` or `BlockEnd`
   from the peer subscribe stream to `SubscribedBlockForwarder`.
2. `SubscribedBlockForwarder` (via `FullBlockForwardingStrategy`) buffers
   item sets per block number. On `BlockEnd`, it assembles a
   `BlockUnparsed` for that block, builds a
   `SubscribedBlockNotification` with `source = STREAM_SUBSCRIPTION`,
   `peer_node_id` set, and `full_block` populated, and publishes it.
3. Notification is published on the Unvalidated Blocks ring buffer. If the
   ring is full the call parks the receiver thread, which pauses the PBJ
   client and applies HTTP/2 backpressure to the peer.

**Incomplete blocks and which block arrives next.** When truly subscribed to
another BN's live stream this plugin cannot assume which block comes next,
or that the current block will finish. The forwarder therefore enforces it
and nothing downstream has to:

- It tracks the next expected block number (starting at the local next
  block it requested). A block that starts with any other number, or a new
  block start before the previous `BlockEnd`, means the stream cannot be
  trusted to be contiguous. The partial block is discarded, the stream is
  cancelled and the runner opens a new session at the local next block.
  This is logged at DEBUG at most because it is an expected occurrence.
- Nothing is emitted for a partially assembled block, so verification and
  every other consumer only ever see complete blocks. The complexity of
  incomplete-block handling is entirely inside this plugin and is not moved
  into verification.
- If a stream fails mid-block, the local tip has not advanced past the last
  complete block, so the next session simply asks for that block again. There
  is no gap to wait for and verification cannot get stuck waiting at its
  high-water mark on a block this plugin skipped.

This plugin's contract ends at the ring publish call. Downstream
consumers subscribe per their own contract; this design does not
prescribe their behaviour. The one thing the plugin listens for is the
failed verification notification of a block it published (see
[Security](#security)), used only to degrade the peer in `SourceHealth`.

Known and expected consumers of the ring today:

- **`VerificationServicePlugin`** consumes
  `SubscribedBlockNotification` the same way it consumes Backfill's
  full-block notifications: pulls `full_block`, verifies, and sends the
  verified block onto the new verified block ring (#3613). No new
  session type is required.
- Persistence tiers, archive, subscriber fan-out, and notifier sit
  downstream of verification. They consume that verified block ring,
  while persistence results keep travelling on the existing notification
  queue. These are two separate paths, and this plugin adds no
  subscriptions on either for them.

**Provenance -- `BlockSource.STREAM_SUBSCRIPTION`.** Every
`SubscribedBlockNotification` published by this plugin carries a
`BlockSource` value that resolves to a new `STREAM_SUBSCRIPTION` entry on the
existing `BlockSource` enum (currently `UNKNOWN`, `PUBLISHER`,
`BACKFILL`, `HISTORY`). This is a one-line addition to
`BlockSource.java`. `BlockSource` is set on the ring notification
itself; downstream messages (`VerificationNotification`,
`PersistedNotification`) may propagate the value if their owners choose
to, but this plugin does not depend on any particular propagation and
does not prescribe consumer behaviour.

`BackfillPlugin` will do the same when it migrates onto the Unvalidated
Blocks ring: notifications it publishes will carry `BlockSource.BACKFILL`.
Coordinating the two migrations means the ring's producer set is
uniformly attributed from day one, no orphan producers without a source
tag.

**Ordering guarantees.**

- **Per-stream:** there is one active peer and one open subscribe RPC, and
  its frames are processed one at a time on the client's receiver thread.
  Frames from the peer arrive in wire order -- items ascending within a
  block, `BlockEnd` marking each block boundary, blocks ascending by block
  number. The forwarder verifies this (see above) rather than assuming it.
- **Per-block (v1 slow path):** trivially ordered -- one notification
  per assembled block, emitted only on `BlockEnd`, in ascending block
  number. The per-block buffer is only touched by the receiver thread.
- **Failover:** on a peer switch mid-stream, the new session opens with
  `start_block_number = local next block`. The new stream therefore begins
  exactly where the previous session left off, and every
  `SubscribedBlockNotification` carries an explicit `block_number`.
  Verification already tolerates a block arriving twice, so an overlap with
  another source is harmless as long as it is not overly frequent.

### Missing Blocks Check

There is no periodic peer-tip poll and no process that forces the stream to
a new position. Gaps cannot be created by this plugin because every request
starts at the local next block. Holes can still exist for other reasons, for
example blocks that were deleted, a peer that could not serve part of a range,
or a start block above 0 on the first run.

Instead the runner performs a routine **missing blocks check**: every
`missingBlocksCheckInterval`, and once at each session open, it compares the
local available block ranges with the range from the configured start block
to the local tip. For each hole it opens a bounded `subscribeBlockStream`
(`start = hole start`, `end = hole end`) against the selected peer, through
the same forwarder, and then resumes the open-ended stream at the local next
block. Refilling is done by the single runner one stream at a time, so only
one source ever feeds the forwarder and item sets are never interleaved. A
check that finds nothing missing does nothing.

This keeps the plugin simple, avoids timing races with other plugins, and
means a node running only this plugin never needs Backfill to repair holes.
Filling history below the first-run start block is not done in v1 (see
Non-Goals).

### Relationship to Backfill

Distinct plugins, distinct responsibilities, distinct data paths on the
same new ring buffer. Block Source never requires Backfill.

|    Concern     |                          Block Source                          |                                   Backfill                                    |
|----------------|----------------------------------------------------------------|-------------------------------------------------------------------------------|
| Time horizon   | Local tip -> ∞ _and_ cold-start catchup                        | Historical gaps and cold-start catchup                                        |
| Trigger        | Continuous open-ended stream plus routine missing blocks check | Gap detection + periodic sweep                                                |
| RPC            | `subscribeBlockStream` (open-ended, plus bounded refills)      | `subscribeBlockStream` (bounded ranges)                                       |
| Injection ring | Unvalidated Blocks (#3614)                                     | Unvalidated Blocks (#3614) -- migrated from `sendBackfilledBlockNotification` |
| Required?      | Yes for a Tier 2 BN, works alone                               | No                                                                            |

A Tier 2 BN with only Block Source installed starts at the configured start
block (default 0), streams forward until it reaches the live edge, and keeps
following the peer forever. It does not skip blocks. It may not obtain
history below its first-run start block or fill gaps the peer cannot serve,
which is acceptable for that install.

If Backfill is also installed the two have some overlap, and that is
acceptable. A block can reach verification twice. Verification is idempotent
by block number and the duplicates are not overly frequent, so there is no
coordination protocol between the two plugins. Backfill owns historical
ranges and gap fills when it is present, Block Source owns the continuous
stream from the local tip. The long-term direction is to discourage Backfill
for Tier 2 BNs, since this plugin handles everything needed there, which
lets Backfill shed code that was added for other functions.

### Deployment Constraints

The Block Source Plugin and the Stream Publisher Plugin should not ever be
deployed in the same system.

This configuration is not tested, not supported, and may result in
unexpected interference or failure.

Typical deployments:

- **Tier 1 BN (primary)** -- `StreamPublisherPlugin` deployed,
  `BlockSourcePlugin` not deployed. Receives directly from consensus.
- **Tier 2 BN (replica)** -- `BlockSourcePlugin` deployed,
  `StreamPublisherPlugin` not deployed. Mirrors a Tier 1 BN. `BackfillPlugin`
  is optional.

### Startup and Reconnection

Plugin lifecycle follows the standard `BlockNodePlugin` split:

- **`init()`** -- parse and validate the peer-sources JSON file, register
  the config-data type via `BlockSourceConfigExtension`, and prepare
  the `SubscribeSessionRunner` (but do not start it). Fail-fast on any
  validation error before the plugin transitions to running.
- **`start()`** -- launch the `SubscribeSessionRunner` on a virtual thread.
  This is where the subscribe RPC is actually opened.
- **`stop()`** -- signal the runner to shut down, cancel the active stream,
  and release the `BlockNodeClient`.

Per session (one iteration of the streaming loop, driven inside `start()`):

1. Select the active peer via `PriorityHealthBasedStrategy`.
2. Compute the local next block: the last block locally available (or
   locally known when blocks are not stored) plus one, or the configured
   start block if there is none.
3. Run the missing blocks check if it is due, refilling holes with bounded
   requests (see above).
4. Open `subscribeBlockStream` with `start_block_number = local next block`
   and `end_block_number = uint64_max`. No `serverStatus` call is made.
5. Frames are delivered to `SubscribedBlockForwarder` on the receiver
   thread. The runner supervises:
   - `BlockEnd` -> the forwarder emits the notification, the runner's
     stale-watchdog timer is reset.
   - "not available" or any terminal `Code` -> mark peer per code; fall
     through to reconnect.
   - Stale watchdog fires -> cancel, degrade, fall through to reconnect.
6. On any stream termination: sleep `reconnectMinDelayMs`, loop back to
   step 1.

## Diagram

```mermaid
flowchart TB
  subgraph Peer["Peer Block Node"]
    PSS["BlockStreamSubscribeService"]
  end

  subgraph Local["Local Block Node"]
    subgraph Plugin["BlockSourcePlugin"]
      SSR["SubscribeSessionRunner<br/>(virtual thread)"]
      SBP["SubscribedBlockForwarder<br/>(FullBlock strategy, v1)<br/>runs on client receiver thread"]
      SEL["PriorityHealthBasedStrategy"]
      SH["SourceHealth"]
    end

    subgraph Facility["BlockMessagingFacility"]
      IR[("Item ring<br/>(live publisher)")]
      NR[("Notification ring")]
      VR[("Block Validations ring<br/>#3613")]
      UR[("Unvalidated Blocks ring<br/>#3614")]
    end

    SPP["StreamPublisherPlugin<br/>(never deployed with BlockSourcePlugin)"]
    BFP["BackfillPlugin<br/>(optional)"]

    VER["VerificationServicePlugin<br/>(consumes SubscribedBlockNotification.full_block)"]

    subgraph Downstream["Existing downstream (unchanged)"]
      SUB["Subscriber sessions"]
      NOT["Notifier"]
      PER["Persistence tiers"]
      ARC["Archive"]
    end
  end

  SSR -->|"subscribeBlockStream<br/>start=local next block, end=uint64_max"| PSS
  PSS -->|"BlockItemSet / BlockEnd / Code"| SBP
  SSR -.->|"open / cancel"| SBP
  SBP -->|"SubscribedBlockNotification<br/>(full_block, v1)<br/>parks when ring full"| UR
  BFP -.->|"migrating from<br/>sendBackfilledBlockNotification"| UR
  SPP --> IR
  IR --> VER
  UR --> VER
  VER --> VR
  VR --> PER
  VR --> ARC
  VR --> NOT
  IR --> SUB

  SEL <--> SH
  SSR --> SEL
  SSR -.->|"failure / stale"| SH
```

Sequence for a healthy stream with mid-stream failover (v1 slow path):

```mermaid
sequenceDiagram
    participant SC as BlockSourcePlugin
    participant P1 as Peer A (priority 1)
    participant P2 as Peer B (priority 2)
    participant UR as Unvalidated Blocks ring
    participant VER as VerificationServicePlugin

    SC->>P1: subscribeBlockStream(local_next=N, ∞)
    P1-->>SC: BlockItemSet(N)
    P1-->>SC: BlockEnd(N)
    SC->>UR: SubscribedBlockNotification(N, full_block)
    UR->>VER: consume
    P1-->>SC: BlockItemSet(N+1)
    Note over SC: staleThresholdMs elapses<br/>with no BlockEnd
    SC-x P1: cancel + mark degraded, discard partial N+1
    SC->>P2: subscribeBlockStream(local_next=N+1, ∞)
    P2-->>SC: BlockItemSet(N+1)
    P2-->>SC: BlockEnd(N+1)
    SC->>UR: SubscribedBlockNotification(N+1, full_block)
    Note over SC,UR: No gap, the new session starts at the local next block
    UR->>VER: consume
```

## Configuration

`@ConfigData("blockSource")` record:

|            Field             |   Type   |  Default  |                                                     Purpose                                                      |
|------------------------------|----------|-----------|------------------------------------------------------------------------------------------------------------------|
| `blockNodeSourcesPath`       | String   | `""`      | Path to peer-sources JSON (parsed as PBJ `BlockNodeSource`).                                                     |
| `startBlockNumber`           | long     | `0`       | First block to request when the local BN has no blocks. Default 0 gives a "from 0" load.                         |
| `staleThresholdMs`           | long     | `6000`    | Time since last `BlockEnd` before failing over (unless every peer is stalled).                                   |
| `initialRetryDelayMs`        | long     | `500`     | Base for exponential per-peer backoff.                                                                           |
| `maxBackoffMs`               | long     | `60000`   | Cap on per-peer backoff.                                                                                         |
| `reconnectMinDelayMs`        | long     | `250`     | Minimum sleep between session iterations.                                                                        |
| `missingBlocksCheckInterval` | Duration | `5m`      | Cadence of the routine check that finds and refills missing blocks between `startBlockNumber` and the local tip. |
| `connectTimeout`             | Duration | `30s`     | Deadline for establishing the subscribe stream. It does not limit the life of an open stream.                    |
| `enableTLS`                  | boolean  | `false`   | TLS toggle. Follows Backfill's convention.                                                                       |
| `maxIncomingBufferSize`      | int      | `4194304` | Helidon client incoming buffer.                                                                                  |

There is no pre-flight call and no peer-tip setting: the plugin never calls
`serverStatus` and never reads a peer tip.

Peer JSON file: identical schema to Backfill's `block-nodes.json`, reused
via the shared `BlockNodeSource` PBJ message. `subscribe_port` field is
used for the subscribe stream.

## Metrics

Category: `blocknode`. All names use snake_case. Trimmed to the metrics
with a concrete operator use case; anything the caller can already infer
from the ones below is omitted.

|               Metric               |      Type       |                                                                                                             Meaning                                                                                                             |
|------------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `block_source_active_peer`         | ObservableGauge | `node_id` of the currently-active peer (or `-1` if none). Value comes from `BlockNodeSourceConfig.node_id` in the peer-sources JSON, which is operator-assigned and stable across upgrades. Answers "which peer are we on now". |
| `block_source_blocks_received`     | LongCounter     | Blocks with a `BlockEnd` received from the peer. Throughput signal.                                                                                                                                                             |
| `block_source_stream_terminations` | LongCounter     | All stream ends, labeled by cause (`clean`, `error`, `transport`, `stale`). One metric covers both "how many streams ended" and "why" -- subsumes a separate failovers counter.                                                 |
| `block_source_lag_ms`              | ObservableGauge | `now - lastBlockEndReceivedAt`. Primary operator health signal: rising lag = peer or transport in trouble.                                                                                                                      |
| `block_source_last_block_number`   | ObservableGauge | Highest block number for which a notification was emitted. Cross-check with the local BN's tip and (optionally) a peer's status to see how far behind consensus we are.                                                         |

## Exceptions

|                                            Situation                                             |                                                                                                                         Handling                                                                                                                         |
|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Peer returns terminal `Code != SUCCESS`                                                          | Mark peer failed in `SourceHealth`, log at WARN with code + peer id, start backoff, reconnect.                                                                                                                                                           |
| Peer answers "not available" for the local next block                                            | Treat as a failed attempt for that peer, try the next peer at the same start block. Never skip ahead to a later block. If no peer has it, back off and retry.                                                                                            |
| Stream ends or breaks mid-block                                                                  | Discard the partial block, log at DEBUG at most, reconnect at the local next block.                                                                                                                                                                      |
| Block arrives out of the expected order                                                          | Discard the partial block, cancel the stream, reconnect at the local next block. Log at DEBUG at most.                                                                                                                                                   |
| HTTP/2 transport failure (RST, connection reset, timeout)                                        | Same as terminal `Code`; wrapped as failure in the streaming callback.                                                                                                                                                                                   |
| Ring buffer full                                                                                 | The forwarder parks the receiver thread, which pauses the PBJ client and applies HTTP/2 backpressure. Not an error.                                                                                                                                      |
| Ring-buffer publish throws                                                                       | Log at ERROR, cancel stream, mark peer failed (defensively), backoff, reconnect. Do NOT swallow silently.                                                                                                                                                |
| No peer selectable (all in backoff, or empty file)                                               | Sleep `reconnectMinDelayMs x factor`, retry selection. Log at WARN with a rate-limited cadence.                                                                                                                                                          |
| Config validation: `blockNodeSourcesPath` missing / unreadable / malformed                       | Fail-fast at `init()`.                                                                                                                                                                                                                                   |
| Config validation: peer JSON file has zero entries and plugin enabled                            | Fail-fast at `init()` -- misconfiguration.                                                                                                                                                                                                               |
| Plugin never reaches a healthy state (init failure, or every peer stays in backoff indefinitely) | Reported via the block-node health plugin once its API is finalised. A plugin that cannot make progress must surface as unhealthy rather than silently no-op. Wiring is out of scope for this design and lands with the health-plugin integration story. |

## Security

- Peer authentication and transport encryption follow the same pattern as
  Backfill (`enableTLS` toggle). No new key material is introduced.
- Every block from a peer is verified locally by
  `VerificationServicePlugin` on the Unvalidated Blocks ring -- this is a
  general BN invariant, not a peer-specific mitigation. Local state is
  not corruptible via this path. To stop a bad peer from staying active
  forever while every block fails, the plugin registers a block
  notification handler for failed verification notifications. For a
  failure whose `source` is `STREAM_SUBSCRIPTION`, it decrements the active
  peer's `SourceHealth`; repeated failures put the peer in backoff and
  trigger failover to the next candidate.
- The peer-sources JSON file contains hostnames and ports; not secret, but
  its integrity matters. Same operational posture as Backfill's peer file.

## Dependencies

This plugin depends on Epic **#3612 -- Expand Ring Buffer Architecture in
Block Messaging Facility**:

- **#3614** (required) -- new **Unvalidated Blocks ring buffer**. Injection
  point for this plugin. Must merge before this plugin can be implemented.
- **#3615** (recommended) -- ring-buffer sizing/back-pressure tuning across
  all four rings. This plugin's realistic throughput ceiling should be
  informed by whatever size/wait strategy #3615 lands on.
- [#3613](https://github.com/hiero-ledger/hiero-block-node/issues/3613)
  (indirect) -- new **Block Validations ring buffer** for verified
  blocks that reach persistence, archive, subscriber fan-out, and
  notifier. This plugin does not read or write it, but the `full_block`
  variant of `SubscribedBlockNotification` reaches that ring after
  `VerificationServicePlugin` finishes verification, so
  [#3613](https://github.com/hiero-ledger/hiero-block-node/issues/3613)
  is on the downstream path even though this plugin is oblivious to it.

This plugin also needs a **streaming entry point on
`BlockStreamSubscribeUnparsedClient`** (`block-node/base/.../client`): a
per-frame callback on the receiver thread, a cancel handle and no overall
deadline. The existing `getBatchOfBlocks` cannot drive an open-ended stream
(see Entities). It must exist before `SubscribeSessionRunner` can be
implemented, so it is sized as its own story.

`BackfillPlugin` will migrate `sendBackfilledBlockNotification` onto the
Unvalidated Blocks ring as part of #3614. This plugin does not depend on that
migration to work, it only shares the ring.

## Acceptance Tests

**Unit:**

1. `SubscribeSessionRunner` selects the highest-priority non-backoff peer
   on startup; on peer failure, selects the next by priority.
2. Every subscribe request uses the local next block as
   `start_block_number` (never `uint64_max`, never a peer value), including
   after failover and reconnect, and `serverStatus` is never called.
3. `SubscribedBlockForwarder` (FullBlockForwardingStrategy) buffers item
   sets per block and emits exactly one `SubscribedBlockNotification`
   per complete block with `full_block` populated, keyed on `BlockEnd`.
4. Forwarder enforcement: a block with an unexpected number, or a new
   block start before the previous `BlockEnd`, discards the partial block
   and cancels the stream, and nothing is published for it.
5. Backpressure: with a full ring the forwarder parks the receiver thread
   and does not buffer further frames on another thread.
6. Stale watchdog fires: given a stream that stops sending `BlockEnd`
   for longer than `staleThresholdMs`, the current stream is cancelled
   and a failover happens. When every peer goes stale in a row, peers stop
   being degraded.
7. Terminal `Code != SUCCESS` and "not available" trigger peer failure
   marking + backoff and never advance the start block.
8. Backoff is exponential per peer and resets on successful reconnect.
9. Config validation: missing peer file fails `init()`; zero-entry peer
   file fails `init()`.
10. Peer eviction: a failed verification notification with source
    `STREAM_SUBSCRIPTION` decrements the active peer's `SourceHealth`, and
    repeated failures put the peer in backoff and trigger failover. A
    notification from any other source is ignored.
11. Missing blocks check: given a local range with holes, bounded requests
    are issued for exactly the missing ranges, one at a time, before the
    open-ended stream resumes at the local next block.

**Integration** (uses the Solo-based harness under
`tools-and-tests/scripts/solo-e2e-test/`, which deploys multi-BN
topologies from the block node chart and supports pod restarts and
NetworkChaos latency injection):

1. **Tier 1 -> Tier 2, slow path.** One Tier 1 BN (publisher-enabled)
   and one Tier 2 BN (block-source-enabled, no Backfill). Blocks pushed to
   Tier 1 appear on Tier 2 through the Unvalidated Blocks -> Verification
   path with lag under threshold.
2. **Cold start from 0, plugin alone.** Tier 2 with only this plugin and
   an empty store loads from block 0, reaches the live edge and keeps
   following, with no gaps and without Backfill installed.
3. **Mid-stream Tier 1 death.** Kill the Tier 1 peer mid-stream. Tier 2
   logs failover, holds at last block, and once the peer is back the
   next session opens at the local next block and the local BN ends with
   no missing blocks.
4. **Two Tier 1 peers, one dies.** Tier 2 configured with two Tier 1
   peers. Kill the active one. Tier 2 fails over to the second within
   `staleThresholdMs` and the local BN has no gap.
5. **Network-wide stall.** All peers stop sending `BlockEnd` (for example
   during a consensus node freeze). Tier 2 keeps a stream, reports lag
   and does not cycle through or degrade the peers.
6. **Bad peer.** A peer serves blocks that fail verification. Tier 2
   degrades it in `SourceHealth` and fails over to the next candidate.
7. **Restart resumes at local tip.** Restart the Tier 2 BN. The first
   request after restart starts at its local next block and no block is
   skipped.
8. **Missing blocks refill.** Remove a range of blocks from the Tier 2
   store. The routine check refills exactly that range and the stream
   continues at the local next block.
9. **Mid-block stream drop.** Peer stops sending mid-block after
   emitting one or two `BlockItemSet`s. Tier 2 discards the partial
   in-flight buffer (nothing published), fails over, and the next
   session starts at the same block, with no gap.
10. **Backfill present, overlap.** Backfill and Block Source both
    deliver the same block briefly. Verification dedupes, persistence writes
    each block once, and no gap results.

## Future Work

**Fast path (future, not v1).** The current design ships the slow path
only: this plugin accumulates item sets into a complete `BlockUnparsed`
and publishes one notification per block. A **fast path** that forwards
each `BlockItemSetUnparsed` as it arrives, for latency-sensitive
downstream consumers such as a Tier 2 RFH observer, is explicitly
sequenced after v1.

Why not v1:

- Verification already accepts items as they are received, but only from
  the publisher's queue. Forwarding items from this plugin needs a queue
  that makes the same ordering guarantees as the publisher, and small
  additions in verification to subscribe to it and route the items
  through the same session resolution code. All incomplete-block handling
  stays in this plugin, as the forwarder of the raw data.
- The no-gaps invariant that `BlockStreamSubscriberSession` depends on
  requires that item streams only start publishing after prior blocks are
  fully accounted for, and that item sets from multiple sources are never
  interleaved on one queue. Easier to design once the slow path is live and
  we can observe real behaviour.
- Operator value of v1 (replication at block granularity) does not
  require per-item latency; v1 already matches what Backfill delivers,
  so operators gain a working replica BN without the extra engineering.

What the fast-path addition looks like once we get there:

- Add a separate notification type for `BlockItems` (not a
  variant of `SubscribedBlockNotification`).
- Add `ImmediateForwardingStrategy` to `SubscribedBlockForwarder`
  (drop-in alongside `FullBlockForwardingStrategy`).
- Add `deliveryMode` config toggle to pick between the two.
- Add downstream handler(s) for the items notification.
- Add immediate-mode tests to the integration suite.

**Other follow-ups.**

- **v1.1:** rework Backfill's use of the subscribe client so Backfill and
  this plugin share one implementation of the streaming entry point.
- **v2:** an optional "fill gaps from 0" mode that audits the whole local
  history against a peer, not only the range from the first-run start block.
- **Rename:** `SubscribedBlockNotification` may later be renamed to, or
  replaced by a new class named, `UnvalidatedBlockEvent`. This is a future
  change and not part of v1.

Tracked as a follow-up ticket under epic #3597; not required for
`#3675`..`#3680` to land.

## Open Questions

1. **Persistence of already-verified blocks.** Backfill re-verifies
   fetched blocks locally. This plugin's flow does the same via the
   shared verification hook on the Unvalidated Blocks ring. Verification
   already runs at most once per block (idempotent by block number), so
   there is no double-verification in flight even when Backfill and
   Block Source both target the same range briefly. A trusts-the-peer
   fast-path is not proposed; the value of `BlockSource.STREAM_SUBSCRIPTION`
   is pipeline-attribution and downstream prioritisation, not skipping
   verification.

2. **A far-behind Tier 2 that wants the live tail now.** Starting every
   request at the local next block means a BN that is far behind first
   streams through history, in order, before it reaches the live edge.
   Operators who instead want live blocks immediately and history filled
   in parallel (for example an aggressive Tier 2 RFH) would need an
   explicit start block override plus Backfill. Whether v1 offers that is
   to be decided.

3. **Plugin location for shared selection logic.** Resolved: move
   `SourceHealth` and `PriorityHealthBasedStrategy` out of
   `block-node/backfill/` into
   `block-node/base/src/main/java/org/hiero/block/node/base/client`,
   coordinating with Backfill owners. Both plugins depend on the shared
   package at that path.

4. **`GrpcWebClientTuning` fallback.** The `GrpcWebClientTuning` proto
   (`internal/block_node_source.proto:77`) documents that unset timeout
   fields fall back to `backfill.grpcOverallTimeout`. Needs verification:
   this comment may pre-date the introduction of a shared
   `BlockNodeClient` and reflect a Backfill-specific behaviour rather
   than a hard coupling. Action: audit the current `BlockNodeClient`
   construction path and, if the fallback is real, tighten it to
   read from the calling plugin's own timeout
   (`blockSource.connectTimeout` is already in the Config table). If it is
   only a stale comment, update the proto docstring.

5. **`BlockSource` enum value name.** `STREAM_SOURCE` or
   `STREAM_SUBSCRIPTION`. This document uses `STREAM_SUBSCRIPTION` pending a
   decision. Either way the plugin tags its notifications with it.

6. **Peer eviction on failed verification.** The handler adds a
   notification subscription whose only job is to degrade a bad peer. A
   simpler option is to rely on the missing blocks check and ordinary
   failover instead. To be decided.
