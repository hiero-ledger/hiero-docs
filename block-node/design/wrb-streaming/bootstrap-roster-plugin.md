# Bootstrap RSA Roster Plugin — Design Document

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Goals](#2-goals)
3. [Terms](#3-terms)
4. [Design](#4-design)
   - 4.1 [Plugin Structure](#41-plugin-structure)
   - 4.2 [Bootstrap File Format](#42-bootstrap-file-format)
   - 4.3 [Peer Block Node Query](#43-peer-block-node-query)
   - 4.4 [Mirror Node Fetch](#44-mirror-node-fetch)
   - 4.5 [Startup Sequence & Address Book Lifecycle](#45-startup-sequence--address-book-lifecycle)
   - 4.6 [RSA Signature Verification](#46-rsa-signature-verification)
   - 4.7 [Phase 2b Transition](#47-phase-2b-transition)
5. [Diagram](#5-diagram)
6. [Configuration](#6-configuration)
7. [Metrics](#7-metrics)
8. [Security](#8-security)
   - 8.1 [Bootstrap File Integrity](#81-bootstrap-file-integrity)
9. [Operator Tooling](#9-operator-tooling)
10. [Acceptance Tests](#10-acceptance-tests)
11. [Follow-on Ticket Mapping](#11-follow-on-ticket-mapping)
12. [Open Questions and Deferred Items](#12-open-questions-and-deferred-items)

**Issue:** [#2560](https://github.com/hiero-ledger/hiero-block-node/issues/2560),
[#2682](https://github.com/hiero-ledger/hiero-block-node/issues/2682)
**Informs:** [#2561](https://github.com/hiero-ledger/hiero-block-node/issues/2561), [#2562](https://github.com/hiero-ledger/hiero-block-node/issues/2562), [#2563](https://github.com/hiero-ledger/hiero-block-node/issues/2563)

---

## 1. Purpose

Phase 2a of the Hiero network upgrade introduces **Wrapped Record Blocks (WRBs)** — Block Stream blocks whose proof is
a `SignedRecordFileProof` containing RSA signatures from every Consensus Node in the current roster. Before the Block
Node (BN) can verify these proofs it must know the current address books: specifically the mapping of
`node_id → RSA public key` for every active Consensus Node.

This design document specifies the **Bootstrap RSA Roster Plugin** (roster-bootstrap-rsa) — a `BlockNodePlugin` that
loads this mapping at BN startup and makes it available to the proof verification layer via `ApplicationStateFacility`.
It follows the same structural pattern as the `TssBootstrapPlugin`.

The BN automatically determines which proof type to verify based on the proof present in each incoming block
(`SignedRecordFileProof`, `StateProof`, or `TssSignedBlockProof`). No operator-configured proof mode is required.

---

## 2. Goals

**In scope:**

- Load the latest reference Consensus Node address book (node IDs + RSA public keys) from disk at BN startup.
- Query a configured peer block node via gRPC `getAddressBook` when no local bootstrap file is present, before
  falling back to the Mirror Node. This reduces external dependency at startup time.
- Fetch the roster from the Hedera Mirror Node `GET /api/v1/network/nodes` API when no local bootstrap file or
  usable peer response is available.
- Persist the loaded roster to a local bootstrap file via `ApplicationStateFacility` so subsequent restarts do not
  require network calls.
- Expose the loaded roster to all BN plugins via `ApplicationStateFacility.updateAddressBookHistory()`, which sends an
  `AddressBookHistoryNotification` to all registered `ApplicationStateNotificationHandler` instances.
- Periodically refresh the address book from both the peer BN and Mirror Node while running.
- Define the RSA signature verification algorithm precisely enough to be implemented from this document. All record
  file format versions ever used by a production network's record stream (v2, v5 and v6) are supported; v2/v5 support
  was added by #3640. Earlier format versions (v1 and v3) existed but were never used on a current production network
  and are not supported.
- Support verification of `SignedRecordFileProof`, `StateProof`, and `TssSignedBlockProof` — the BN determines which
  verification path to invoke based on the proof type present in the block.

**Out of scope (deferred to follow-on tickets):**

- Mid-instance address book reload without restart — not required for Phase 2a. (#2563)
- On-chain address book tracking via record file parsing — deferred to a future plugin iteration.
- Cloud upload of individual WRBs — handled separately.
- Block simulator support for generating valid `SignedRecordFileProof` blocks — flagged as a testing gap; delayed and
  hopefully not needed.

---

## 3. Terms

<dl>
  <dt>WRB (Wrapped Record Block)</dt>
  <dd>A block in the Hiero Block Stream format whose content is a wrapped record file. Produced by a Consensus Node
    wrapping a record file it has already generated. Identified by a <code>SignedRecordFileProof</code> block proof.
  </dd>

  <dt>SignedRecordFileProof</dt>
  <dd>The block proof type used in Phase 2a WRBs. Contains one RSA signature per Consensus Node in the current roster,
    produced over a deterministic payload derived from the record file.
  </dd>

  <dt>StateProof</dt>
  <dd>A block proof type supported in both Phase 2a and Phase 2b. Contains a state-based proof attesting to the
    validity of the block. The BN handles <code>StateProof</code> verification independently of the RSA roster.
  </dd>

  <dt>Roster</dt>
  <dd>The set of active Consensus Nodes contributing to consensus at a given point in time. Represented in this plugin as a
    <code>NodeAddressBook</code> protobuf message in which each <code>NodeAddress</code> entry carries the node's
    <code>nodeId</code> and <code>RSA_PubKey</code>.
  </dd>

  <dt>NodeAddressBook / NodeAddress</dt>
  <dd>Protobuf messages defined in <code>basic_types.proto</code> of the Hedera services API
    (<a href="https://github.com/hiero-ledger/hiero-consensus-node/blob/main/hapi/hedera-protobuf-java-api/src/main/proto/services/basic_types.proto">hiero-consensus-node</a>).
    <code>NodeAddressBook</code> is a container of <code>repeated NodeAddress</code> entries. <code>NodeAddress</code>
    carries several fields; this plugin uses only <code>nodeId</code> (field 5) and <code>RSA_PubKey</code> (field 4).
  </dd>

  <dt>Bootstrap File</dt>
  <dd>A binary protobuf file (serialized <code>NodeAddressBook</code>) persisted locally at the configured path. Used to
    avoid a network call on every restart.
  </dd>

  <dt>ApplicationStateFacility</dt>
  <dd>An interface (implemented by <code>ApplicationStateFacilityPlugin</code>) through which plugins notify the application of state
    changes. For the RSA roster plugin, it exposes <code>updateAddressBookHistory(RangedAddressBookHistory)</code>, which writes the
    bootstrap file and sends an <code>AddressBookHistoryNotification</code> to all registered
    <code>ApplicationStateNotificationHandler</code> instances.
  </dd>

  <dt>AddressBookFetcher</dt>
  <dd>A helper class that queries configured peer block nodes via gRPC <code>getAddressBook</code> (falling back to
    <code>serverStatusDetail</code> for peers on an older version) and returns the first valid
    <code>NodeAddressBook</code> found. Pools <code>BlockNodeClient</code> instances for reuse across scheduled ticks.
  </dd>

  <dt>Phase 2a</dt>
  <dd>The cutover at which Consensus Nodes begin streaming WRBs to Block Nodes. RSA proofs are used.</dd>

  <dt>Phase 2b</dt>
  <dd>The subsequent cutover at which Consensus Nodes switch to full Block Streams with TSS/hinTS proofs. Record file
    production ceases.</dd>
</dl>

---

## 4. Design

### 4.1 Plugin Structure

The `RsaRosterBootstrapPlugin` follows the same structure as `TssBootstrapPlugin`:

- Implements `BlockNodePlugin` (registered via Java SPI).
- Declares a config record (`RsaRosterBootstrapConfig`) via `configDataTypes()`.
- Performs roster loading in `start()` via scheduled background executors (one for peer BN, one for Mirror Node).
- Stores the `ApplicationStateFacility` reference during `init()` for use in `start()`.
- Optionally creates an `AddressBookFetcher` during `init()` when `blockNodeSourcesPath` is configured.
- Makes the loaded address book history available to the rest of the BN by calling
  `applicationStateFacility.updateAddressBookHistory(history)`.

**Module declaration:**

```java
module org.hiero.block.node.roster.bootstrap.rsa {
    exports org.hiero.block.node.roster.bootstrap.rsa to
            com.swirlds.config.impl,
            com.swirlds.config.extensions,
            org.hiero.block.node.app;

    requires transitive com.swirlds.config.api;
    requires transitive org.hiero.block.node.base;   // BlockNodeClient, BlockNodeSourceConfig
    requires transitive org.hiero.block.node.spi;
    requires transitive org.hiero.block.protobuf.pbj; // BlockNodeSource, MirrorNodeNodesResponse
    requires transitive org.hiero.metrics;
    requires com.hedera.pbj.runtime;
    requires java.net.http;

    provides org.hiero.block.node.spi.BlockNodePlugin with
            RsaRosterBootstrapPlugin;
}
```

**Plugin skeleton:**

```java
public class RsaRosterBootstrapPlugin implements BlockNodePlugin {

    private ApplicationStateFacility applicationStateFacility;
    private RsaRosterBootstrapConfig config;
    private AddressBookFetcher addressBookFetcher;  // null if blockNodeSourcesPath not configured

    @Override
    public List<Class<? extends Record>> configDataTypes() {
        return List.of(RsaRosterBootstrapConfig.class);
    }

    @Override
    public void init(BlockNodeContext context, ServiceBuilder serviceBuilder) {
        this.applicationStateFacility = context.applicationStateFacility();
        this.config = context.configuration().getConfigData(RsaRosterBootstrapConfig.class);
        // Parse peer sources file if configured
        if (!config.blockNodeSourcesPath().isBlank()) {
            BlockNodeSource src = BlockNodeSource.JSON.parse(...);
            addressBookFetcher = new AddressBookFetcher(src, config, MetricsHolder.create(...));
        }
    }

    @Override
    public void start() {
        long startTimeMillis = System.currentTimeMillis();
        RangedAddressBookHistory history = applicationStateFacility.rangedAddressBookHistory();
        if (history != null) {
            // File pre-loaded by ApplicationStateFacilityPlugin — record metrics; no periodic refresh
            recordHistoryMetrics(history, startTimeMillis);
            return;
        }
        // No file — start both sources concurrently
        startBlockNodeFallback();
        startMirrorNodeFallback();
    }
}
```

**Address book through `getAddressBook`:** Once the history is loaded it is returned by
`BlockNodeService.getAddressBook()` as the latest era's `NodeAddressBook` and, unless the request sets
`exclude_history`, the `RangedAddressBookHistory`, allowing peer BNs to bootstrap from it:

```protobuf
message AddressBookResponse {
    NodeAddressBook node_address_book = 1;
    RangedAddressBookHistory ranged_address_book_history = 2;
}
```

`ServerStatusDetailResponse` carries the same data in the deprecated fields `node_address_book` (4) and
`ranged_address_book_history` (6) until release 0.49.

**`ApplicationStateFacility` extension:** The `updateAddressBookHistory(RangedAddressBookHistory)` method:
- Merges adjacent eras with the same address book into one era. Histories built from Mirror Node data (the cloud bucket
export behind bootstrap files, or the REST API refresh) start a new era whenever any node entry changes but keep only
node IDs and RSA keys, so most eras repeat the previous one. Every block keeps the same address book, but the stored,
persisted and `getAddressBook` history shrinks (mainnet: 238 eras, 12 MB to 69 eras, 3 MB).
- Ignores a merged history equal to the one already stored (returns `false`).
- Writes the bootstrap file atomically (`.tmp`-then-rename).
- Sends an `AddressBookHistoryNotification` through `BlockMessagingFacility` to each registered
`ApplicationStateNotificationHandler`.

---

### 4.2 Bootstrap File Format

The bootstrap file is a **JSON serialization** of the `RangedAddressBookHistory` protobuf message, written and read
via PBJ's `RangedAddressBookHistory.JSON` codec. Each `RangedNodeAddressBook` entry holds a `NodeAddressBook` (from
`basic_types.proto`) and the `[start_block, end_block]` range it applies to; the last entry is open-ended
(`end_block = -1`).

For backward compatibility, a file containing a single `NodeAddressBook` (the earlier format) is still accepted and
wrapped into one open-ended era starting at block 0.

**`NodeAddress` fields used by this plugin:**

| `NodeAddress` field | Field # |   Type   |                                                           Purpose                                                            |
|---------------------|---------|----------|------------------------------------------------------------------------------------------------------------------------------|
| `RSA_PubKey`        | 4       | `string` | Hex-encoded DER X.509 SubjectPublicKeyInfo RSA public key. Used to construct the `PublicKey` for RSA signature verification. |
| `nodeId`            | 5       | `int64`  | Numeric node identifier. Used as the lookup key when verifying a signature from a specific node.                             |

**Serialization and deserialization (PBJ):**

```java
// Write (via ApplicationStateFacilityPlugin.persistNodeAddressBookHistory)
final Bytes encoded = RangedAddressBookHistory.JSON.toBytes(history);
Files.write(filePath, encoded.toByteArray());

// Read (via ApplicationStateFacilityPlugin.loadApplicationState)
final RangedAddressBookHistory history =
        RangedAddressBookHistory.JSON.parse(Bytes.wrap(Files.readAllBytes(filePath)));
```

**Default file path:** `/opt/hiero/block-node/application-state/rsa-bootstrap-roster.json`
(Configured via `app.state.rsaBootstrapFilePath`.)

---

### 4.3 Peer Block Node Query

When no bootstrap file is present, the plugin can query one or more configured peer block nodes via the gRPC
`getAddressBook` RPC. This propagation model mirrors the `TssBootstrapPlugin` (issue #2296): each BN bootstraps
from a peer, then exposes the data for others via its own `getAddressBook`. A peer on an older version answers
`NOT_FOUND` (`UNIMPLEMENTED` from a non-PBJ server); the plugin then reads the deprecated fields of `serverStatusDetail`.

**How it works:**

The `AddressBookFetcher` class manages the peer query lifecycle:

1. At `init()` time, the plugin parses `blockNodeSourcesPath` — a JSON file containing a list of peer block nodes
   in `BlockNodeSource` / `BlockNodeSourceConfig` format (defined in
   `protobuf-sources/src/main/proto/internal/block_node_source.proto`):

   ```json
   {
     "nodes": [
       { "address": "10.0.0.1", "port": 8080, "priority": 1, "name": "peer-bn-1" },
       { "address": "10.0.0.2", "port": 8080, "priority": 2, "name": "peer-bn-2" }
     ]
   }
   ```
2. At each scheduled tick `AddressBookFetcher.getRangedNodeAddressBookHistory()` iterates the peer list in order,
   issuing a gRPC `getAddressBook` call and extracting the `RangedAddressBookHistory` from the response (or, for a
   peer that answers `NOT_FOUND` or `UNIMPLEMENTED`, from field 6 of the `serverStatusDetail` response).
3. Validation: a history is accepted if it contains **at least one era, and every `NodeAddress` entry in every era has
   a non-blank RSA public key**.
4. The first peer returning a valid history wins; remaining peers are not queried for that tick.
5. On exception, the error metric is incremented and the `BlockNodeClient` for that peer is evicted from the pool so
   a fresh connection is attempted on the next tick.

**Connection pooling:** `AddressBookFetcher` maintains a `ConcurrentHashMap<BlockNodeSourceConfig, BlockNodeClient>`.
Unreachable clients are removed so they are recreated on the next attempt.

**Peer configuration file format** (`BlockNodeSourceConfig` fields):

|          Field          |   Type   |                     Description                     |
|-------------------------|----------|-----------------------------------------------------|
| `address`               | `string` | Peer hostname or IP address                         |
| `port`                  | `uint32` | gRPC port                                           |
| `priority`              | `uint32` | Query priority — lower = queried first              |
| `node_id`               | `uint32` | Optional; 0 = not specified                         |
| `name`                  | `string` | Human-readable label for logging                    |
| `grpc_webclient_tuning` | message  | Optional per-peer Helidon WebClient tuning (see §6) |

---

### 4.4 Mirror Node Fetch

When no local bootstrap file is present, the plugin concurrently queries the Mirror Node REST API endpoint:

```
GET {mirrorNodeBaseUrl}/api/v1/network/nodes?limit={mirrorNodePageSize}&order=desc
```

and builds a `RangedAddressBookHistory` from the response: one `RangedNodeAddressBook` era per distinct
`timestamp.from`/`timestamp.to` pair, each holding a `NodeAddressBook` of the nodes valid in that time window.

**Pagination:** The implementation follows `links.next` until it is `null` (or until the early stop described under
*Incremental update* below). A relative `links.next` is resolved against `mirrorNodeBaseUrl`.

**Field mapping:**

| Mirror Node JSON field | `NodeAddress` protobuf field |               Notes               |
|------------------------|------------------------------|-----------------------------------|
| `node_id`              | `nodeId` (field 5)           | Direct mapping (int64)            |
| `public_key`           | `RSA_PubKey` (field 4)       | Strip leading `0x` before storing |

**Filtering:** Only include nodes where `public_key` is non-blank. Nodes without a public key are not eligible for
RSA verification; they are excluded and a WARNING is logged.

**Era to block range:** Each era's timestamp window is converted to a `[startBlock, endBlock]` range with the Mirror
Node blocks API. This is done once per era, the first time it is seen:

|               Era `timestamp`                |                                                Resolution                                                 |
|----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `from` blank or below 1 s (genesis sentinel) | `startBlock = 0`, `endBlock = -1`; no blocks API call                                                     |
| `to` blank (current era)                     | `GET /api/v1/blocks?timestamp=gte:{from}&order=asc&limit=1`; first block is `startBlock`, `endBlock = -1` |
| `from` and `to` set (closed era)             | `GET /api/v1/blocks?timestamp=gte:{from}&timestamp=lte:{to}&order=asc`; first and last block numbers      |

The genesis shortcut is needed on networks (e.g. Solo) where the Mirror Node has no blocks until the Block Node, which
needs this roster to verify them, starts storing them. An era whose block range cannot be resolved (HTTP error or no
blocks returned) is skipped. The resulting eras are sorted by `startBlock`.

**Full build vs. incremental update:**

- *Full build* — when the `ApplicationStateFacility` holds no history, all pages are fetched and every era is resolved.
- *Incremental update* — on a periodic refresh after a history exists, pagination stops at the first era whose
  `startBlock` is not after the current last era's `startBlock`. If no new eras were found nothing is sent.
  Otherwise the previously open-ended last era is closed (`endBlock = newStartBlock - 1`) and the new eras are appended.

**HTTP clients:** Two separate `HttpClient` instances are used, one for `/network/nodes` and one for `/blocks`. Some
Mirror Node deployments (e.g. Solo's) route the two endpoint families to different backends behind one ingress, and a
reused keep-alive connection stays pinned to the first backend it reached, making the second family's calls fail
with 404.

---

### 4.5 Startup Sequence & Address Book Lifecycle

The plugin implements a **three-source strategy**. Sources are tried in priority order, but the peer BN and Mirror
Node queries run **concurrently** (each on its own scheduled executor) when no bootstrap file is found. Whichever
source returns a valid history first calls `updateAddressBookHistory`; the other continues its periodic refresh in the
background.

```
ApplicationStateFacilityPlugin.start() [after every plugin's init(), before the other plugins are started]
   │
   ├─ rsa-bootstrap-roster.json exists at app.state.rsaBootstrapFilePath?
   │       │
   │       YES ──► RangedAddressBookHistory.JSON.parse()
   │       │        │  (empty history → re-parse as legacy NodeAddressBook, wrap into one open-ended era)
   │       │        │
   │       │        ├─ On parse error or invalid book: FAIL FAST (throw IllegalStateException)
   │       │        │
   │       │        └─ updateAddressBookHistory(history)
   │       │
   │       NO ──► (no-op; rangedAddressBookHistory() will be null when plugins start)
   │
RsaRosterBootstrapPlugin.start() called
   │
   ├─ applicationStateFacility.rangedAddressBookHistory() != null?  [file was pre-loaded]
   │       │
   │       YES ──► record metrics
   │               return (no periodic refresh)
   │
   └─ No bootstrap file — start concurrent queries:
           │
           ├─ [BN query — if blockNodeSourcesPath configured]
           │       Executor: queryBnExecutor (virtual thread)
           │       Initial interval: bnInitialQueryIntervalMillis (default 5 s)
           │       AddressBookFetcher.getRangedNodeAddressBookHistory()
           │         │
           │         ├─ SUCCESS: applicationStateFacility.updateAddressBookHistory(history)
           │         │           cancel initial-rate future
           │         │           reschedule at bnSubsequentQueryIntervalMillis (default 60 s)
           │         │
           │         └─ FAILURE (all peers unreachable or empty books): log WARNING, retry next tick
           │
           └─ [MN query — if mirrorNodeBaseUrl configured]
                   Executor: queryMnExecutor (virtual thread)
                   Initial interval: mnInitialQueryIntervalMillis (default 5 s)
                   GET /api/v1/network/nodes (paginated, order=desc)
                     │
                     ├─ SUCCESS: applicationStateFacility.updateAddressBookHistory(history)
                     │           cancel initial-rate future
                     │           reschedule at mnSubsequentQueryIntervalMillis (default 60 s)
                     │
                     └─ FAILURE (HTTP error / parse error): log ERROR, retry next tick
```

**Concurrent-source note:** Both `queryBnExecutor` and `queryMnExecutor` run in parallel when no file is present.
Each `updateAddressBookHistory` call that changes the history is persisted and sent as an
`AddressBookHistoryNotification`; a history equal to the stored one is ignored. Both executors continue their periodic
refresh even after the initial history is obtained, keeping the address book current over the life of the instance.

**Mirror Node unreachable — retry rationale:** When a local file exists, the BN proceeds with the cached history and
does not query the MN. When no file exists, the BN retries indefinitely
rather than shutting down, since a transient network outage should not force a full restart. Once plugin health
reporting is available, the plugin should surface its unhealthy state through that mechanism instead of failing fast.
See §12 #1.

**Peer BN unreachable — retry rationale:** When a local file exists, the BN proceeds with the cached history and
does not query the peer BN. When no file exists, the BN retries indefinitely.

**Nodes with no public key:** Mirror Node entries with a blank `public_key` are excluded from the history and a
WARNING is logged. A peer BN history containing such an entry is rejected as a whole (see §4.3).

---

### 4.6 RSA Signature Verification

This section specifies the verification algorithm precisely enough to be implemented without reference to external code.
The algorithm is derived from the existing `SignatureValidation`, `SignatureDataExtractor`, and `SigFileUtils` classes
in `tools-and-tests/tools`, which in turn match the verification logic used by Hedera Mirror Node.

> **Proof type routing:** The BN determines which verification path to invoke based on the proof type present in each
> block. No configuration flag is required:
>
> |    Block proof type     |             Verification path              |
> |-------------------------|--------------------------------------------|
> | `SignedRecordFileProof` | RSA roster verification (this plugin)      |
> | `StateProof`            | State proof verification (Phase 2a and 2b) |
> | `TssSignedBlockProof`   | TSS verification (`TssBootstrapPlugin`)    |

#### 4.6.1 Identifying a WRB

A block is a WRB if its `BlockProof` contains a `SignedRecordFileProof`.

#### 4.6.2 Building the Verification Key Map

The address book is resolved per block from the history: the era whose block range covers the block being verified.
If no era covers it, the key map is empty and the block fails with `MISSING_VERIFICATION_DATA`.

```java
NodeAddressBook book = context.applicationStateFacility().getAddressBookForBlock(blockNumber);
Map<Long, PublicKey> keyByNodeId = new HashMap<>();
for (NodeAddress addr : book.nodeAddress()) {
    if (addr.rsaPubKey().isBlank()) continue;
    keyByNodeId.put(addr.nodeId(), SigFileUtils.decodePublicKey(addr.rsaPubKey()));
}
```

#### 4.6.3 Signed Payload Computation

| Version |                                         Payload computation                                         |
|---------|-----------------------------------------------------------------------------------------------------|
| **v6**  | `SHA-384( int32(6) \|\| rawRecordStreamFileBytes )`                                                 |
| **v5**  | Reconstruct the v5 binary record file from parsed items, then `SHA-384(v5Bytes)`                    |
| **v2**  | Reconstruct v2 binary record, compute `SHA-384` of reconstructed bytes, then `SHA-384` of that hash |

All three constructions are implemented by `RecordFileSignedPayload`, internal to the `block-verification` module,
invoked by `RSAProofVerifier` which computes the signed payload from the block's `RECORD_FILE` item.

#### 4.6.4 RSA Signature Verification Steps

For each signature in the `SignedRecordFileProof`:

1. Extract the signing `node_id` and the raw RSA signature bytes.
2. Look up the `PublicKey` for `node_id` in the map. If absent, skip and increment `roster_mismatch_total`.
3. Verify using `SHA384withRSA`.
4. If `valid`, add `1` to `validatedCount`.

#### 4.6.5 Threshold Requirements

A WRB proof is **accepted** when:

```
validatedCount >= 2 * ceil(rosterSize / 3) + 1
```

#### 4.6.6 Failure Modes

|                Condition                 |                                        Action                                         |
|------------------------------------------|---------------------------------------------------------------------------------------|
| Zero valid signatures                    | Reject block; increment `verification_proof_total{proof_type="rsa",result="failure"}` |
| `validatedCount < threshold`             | Reject block; increment `verification_proof_total{proof_type="rsa",result="failure"}` |
| `node_id` not in `NodeAddressBook`       | Skip signature; increment `roster_mismatch_total`                                     |
| Zeroed signature bytes (all 0x00)        | Skip signature; log at DEBUG level                                                    |
| Malformed DER public key in `RSA_PubKey` | Skip signature; log at WARN level                                                     |

---

### 4.7 Phase 2b Transition

When the network transitions from Phase 2a to Phase 2b:

1. Consensus nodes stop emitting WRBs and emit full Block Stream blocks with `TssSignedBlockProof`.
2. The BN automatically routes `TssSignedBlockProof` blocks to the TSS verification path — no configuration change is
   required. The `RsaRosterBootstrapPlugin` remains loaded and the address book history remains in the
   `ApplicationStateFacility` but the verification layer stops using it for new blocks.
3. WRBs stored during Phase 2a remain fully queryable — they are stored as regular `.blk` files.

---

## 5. Diagram

### Startup sequence

```mermaid
sequenceDiagram
    participant App as BlockNodeApp
    participant Plugin as RsaRosterBootstrapPlugin
    participant Fetcher as AddressBookFetcher
    participant PeerBN as Peer Block Node (gRPC)
    participant Facility as ApplicationStateFacility
    participant File as rsa-bootstrap-roster.json
    participant MN as Mirror Node API
    participant Plugins as Registered Handlers

    App->>Plugin: init(context, serviceBuilder)
    Plugin->>Plugin: store applicationStateFacility, config
    opt blockNodeSourcesPath configured
        Plugin->>Fetcher: new AddressBookFetcher(peers, config, metrics)
    end
    App->>File: loadApplicationState() — exists?
    alt file found
        File-->>App: raw bytes
        App->>App: RangedAddressBookHistory.JSON.parse(bytes) (legacy NodeAddressBook fallback)
        App->>Facility: updateAddressBookHistory(history)
    end
    App->>Plugin: start()

    alt applicationStateFacility.rangedAddressBookHistory() != null (file pre-loaded)
        Plugin->>Plugin: recordHistoryMetrics() (no periodic refresh)
    else no file — start concurrent queries
        par BN query (if blockNodeSourcesPath configured)
            loop every bnInitialQueryIntervalMillis until success
                Plugin->>Fetcher: getRangedNodeAddressBookHistory()
                Fetcher->>PeerBN: getAddressBook(AddressBookRequest)
                PeerBN-->>Fetcher: AddressBookResponse.rangedAddressBookHistory
                alt valid history (every NodeAddress has a non-blank RSA key)
                    Fetcher-->>Plugin: RangedAddressBookHistory
                    Plugin->>Facility: updateAddressBookHistory(history)
                    Facility->>File: JSON.toBytes() → atomic write
                    Facility-->>Plugins: AddressBookHistoryNotification (registered handlers)
                    Plugin->>Plugin: reschedule at bnSubsequentQueryIntervalMillis
                else no valid book
                    Fetcher-->>Plugin: null
                    Plugin->>Plugin: log WARNING, retry next tick
                end
            end
        and MN query (if mirrorNodeBaseUrl configured)
            loop every mnInitialQueryIntervalMillis until success
                Plugin->>MN: GET /api/v1/network/nodes (paginated, order=desc)
                alt MN reachable
                    MN-->>Plugin: node list (node_id, public_key, timestamp)
                    Plugin->>Plugin: build RangedAddressBookHistory
                    Plugin->>Facility: updateAddressBookHistory(history)
                    Facility->>File: JSON.toBytes() → atomic write
                    Facility-->>Plugins: AddressBookHistoryNotification (registered handlers)
                    Plugin->>Plugin: reschedule at mnSubsequentQueryIntervalMillis
                else MN unreachable
                    Plugin->>Plugin: log ERROR, retry next tick
                end
            end
        end
    end
    App->>App: continue startup
```

### WRB verification (Phase 2a)

```mermaid
sequenceDiagram
    participant Pub as Publisher (CN)
    participant Handler as PublishStreamHandler
    participant Verifier as BlockVerificationService
    participant Facility as ApplicationStateFacility
    participant Store as Block Storage

    Pub->>Handler: publishBlockStream(WRB items)
    Handler->>Handler: collect full block
    Handler->>Verifier: verifyBlock(block)
    Verifier->>Verifier: inspect block proof type
    alt SignedRecordFileProof
        Verifier->>Facility: getAddressBookForBlock(blockNumber)
        Facility-->>Verifier: NodeAddressBook of the era covering the block
        Verifier->>Verifier: build node_id → PublicKey map (cached)
        Verifier->>Verifier: computeSignedPayload(recordFormatVersion)
        loop per signature in proof
            Verifier->>Verifier: SHA384withRSA.verify(pubKey, payload, sigBytes)
        end
        Verifier->>Verifier: validatedCount >= supermajority threshold?
    else StateProof
        Verifier->>Verifier: state proof verification path
    else TssSignedBlockProof
        Verifier->>Verifier: TSS verification path
    end
    alt verified
        Verifier-->>Handler: VERIFIED
        Handler->>Store: persist block
        Handler-->>Pub: BLOCK_ACKNOWLEDGED
    else failed
        Verifier-->>Handler: VERIFICATION_FAILED
        Handler-->>Pub: VERIFICATION_FAILED response
    end
```

---

## 6. Configuration

Bootstrap file path is in the `app.state` namespace (shared application state config):

|             Property             |  Type  |                               Default                               |                          Description                          |
|----------------------------------|--------|---------------------------------------------------------------------|---------------------------------------------------------------|
| `app.state.rsaBootstrapFilePath` | string | `/opt/hiero/block-node/application-state/rsa-bootstrap-roster.json` | Path to the JSON-serialized `NodeAddressBook` bootstrap file. |

All plugin properties are in the `roster.bootstrap.rsa` namespace:

**Mirror Node settings:**

|                        Property                        |  Type   |  Default  |                                 Description                                  |
|--------------------------------------------------------|---------|-----------|------------------------------------------------------------------------------|
| `roster.bootstrap.rsa.mirrorNodeBaseUrl`               | string  | *(blank)* | Base URL for Mirror Node REST API calls. Blank disables Mirror Node queries. |
| `roster.bootstrap.rsa.mnInitialQueryIntervalMillis`    | integer | `5000`    | Interval between Mirror Node queries until the first address book is found.  |
| `roster.bootstrap.rsa.mnSubsequentQueryIntervalMillis` | integer | `60000`   | Interval between Mirror Node queries after the first address book is found.  |
| `roster.bootstrap.rsa.mirrorNodeConnectTimeoutSeconds` | integer | `5`       | TCP connect timeout for Mirror Node HTTP calls.                              |
| `roster.bootstrap.rsa.mirrorNodeReadTimeoutSeconds`    | integer | `10`      | Read timeout for Mirror Node HTTP calls.                                     |
| `roster.bootstrap.rsa.mirrorNodePageSize`              | integer | `100`     | Items per page for paginated Mirror Node calls. Max 100.                     |

**Peer block node settings:**

|                        Property                        |  Type   |   Default   |                                  Description                                   |
|--------------------------------------------------------|---------|-------------|--------------------------------------------------------------------------------|
| `roster.bootstrap.rsa.blockNodeSourcesPath`            | string  | *(blank)*   | Path to a JSON file listing peer BNs to query. Blank disables peer BN queries. |
| `roster.bootstrap.rsa.bnInitialQueryIntervalMillis`    | integer | `5000`      | Interval between peer BN queries until the first address book is found.        |
| `roster.bootstrap.rsa.bnSubsequentQueryIntervalMillis` | integer | `60000`     | Interval between peer BN queries after the first address book is found.        |
| `roster.bootstrap.rsa.enableTLS`                       | boolean | `false`     | Enable TLS for peer gRPC connections.                                          |
| `roster.bootstrap.rsa.grpcOverallTimeout`              | integer | `60000`     | Overall gRPC call timeout in milliseconds for peer BN connections.             |
| `roster.bootstrap.rsa.maxIncomingBufferSize`           | integer | `104857600` | Maximum incoming gRPC message buffer size in bytes (default 100 MB).           |

**Environment variable overrides** follow the standard Swirlds Config pattern (uppercase, `_` for `.` and `-`):

```
ROSTER_BOOTSTRAP_RSA_MIRROR_NODE_BASE_URL=https://testnet.mirrornode.hedera.com
ROSTER_BOOTSTRAP_RSA_BLOCK_NODE_SOURCES_PATH=/opt/hiero/block-node/config/bn-sources.json
```

**Example `bn-sources.json`:**

```json
{
  "nodes": [
    { "address": "10.0.0.1", "port": 8080, "priority": 1, "name": "peer-bn-1" },
    { "address": "10.0.0.2", "port": 8080, "priority": 2, "name": "peer-bn-2" }
  ]
}
```

---

## 7. Metrics

All metrics use the BN-standard category `blocknode` and must follow existing naming conventions.

**Plugin metrics** (`RsaRosterBootstrapPlugin` — category `blocknode`):

|             Metric name              |  Type   | Labels |                                         Description                                          |
|--------------------------------------|---------|--------|----------------------------------------------------------------------------------------------|
| `blocknode_roster_entries_loaded`    | Gauge   | —      | Number of `NodeAddress` entries loaded at startup.                                           |
| `blocknode_roster_load_duration_ms`  | Gauge   | —      | Time to load the RSA roster at startup in milliseconds.                                      |
| `blocknode_rsa_roster_peer_requests` | Counter | —      | Number of gRPC `getAddressBook` requests made to peer block nodes by `AddressBookFetcher`.   |
| `blocknode_rsa_roster_peer_errors`   | Counter | —      | Number of failed gRPC requests to peer block nodes (exception thrown or connection refused). |

**Verification service metrics** (`BlockVerificationService` — category `blocknode`):

|                 Metric name                  |   Type    |                             Labels                             |                                         Description                                          |
|----------------------------------------------|-----------|----------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `blocknode_verification_proof_total`         | Counter   | `proof_type={rsa,state_proof,tss}`, `result={success,failure}` | Count of block proof verifications, broken down by proof type and result.                    |
| `blocknode_rsa_verification_latency_seconds` | Histogram | —                                                              | Latency of the full RSA verification step per block (p50, p95, p99 buckets).                 |
| `blocknode_rsa_roster_mismatch_total`        | Counter   | —                                                              | Count of signatures where the signing node ID was not found in the loaded `NodeAddressBook`. |

---

## 8. Security

### 8.1 Bootstrap file integrity

The `rsa-bootstrap-roster.json` file contains the public keys used for proof verification. Tampering requires
filesystem access to the BN host. The practical mitigation is to restrict file access at the OS level:

- **File permissions:** `rsa-bootstrap-roster.json` should be readable only by the BN process user (`chmod 600`).
  Document this in the operator guide.
- **Mirror Node TLS:** Mirror Node queries use HTTPS. Operators deploying a private Mirror Node should ensure TLS is
  configured.
- **Peer BN TLS:** Set `roster.bootstrap.rsa.enableTLS=true` when querying peer BNs over an untrusted network.

---

## 9. Operator Tooling

A script `tools-and-tests/scripts/node-operations/generate-roster-rsa-bootstrap.sh` should be provided. Its responsibilities:

1. Accept `--network <mainnet|testnet|previewnet>` and optionally `--mirror-node-url <url>`.
2. Query `GET /api/v1/network/nodes` (with pagination) to collect all nodes with non-empty `public_key`.
3. Build a `NodeAddressBook` protobuf, setting only `nodeId` and `RSA_PubKey` per `NodeAddress` entry.
4. Serialize with `NodeAddressBook.JSON.toBytes()` and write to `rsa-bootstrap-roster.json`.
5. Print a summary: number of entries written, file path, file size.

**Expected usage before a Phase 2a cutover:**

```bash
generate-rsa-roster-bootstrap.sh --network mainnet --output /opt/hiero/block-node/application-state/rsa-bootstrap-roster.json
```

Because the plugin polls both the peer BN and Mirror Node at configurable intervals and updates the address book in
place, operators do **not** need to regenerate the bootstrap file or restart the BN when nodes are added or removed.
The pre-generated file serves only as a fast-start seed.

The `blocknode_roster_entries_loaded` gauge metric provides a quick sanity check that the expected number of nodes was
loaded at startup.

---

## 10. Acceptance Tests

- [x] Plugin parses a valid `rsa-bootstrap-roster.json`; `blocknode_roster_entries_loaded` gauge equals expected entry
  count; all registered `ApplicationStateNotificationHandler` instances receive an `AddressBookHistoryNotification`.
- [x] Plugin fetches from Mirror Node when no bootstrap file is present; `applicationStateFacility.updateAddressBookHistory()`
  is called; `rsa-bootstrap-roster.json` is written; gauge reflects the loaded count.
- [x] Plugin queries Mirror Node even when a bootstrap file already exists (periodic refresh).
- [x] `AddressBookFetcher` returns the first valid `NodeAddressBook` from a configured peer BN.
- [x] `AddressBookFetcher` falls over to the next peer when the first peer throws an exception.
- [x] `AddressBookFetcher` returns `null` when all peers return an empty or key-less address book.
- [x] `rsa_roster_peer_requests` increments on each successful gRPC call.
- [x] `rsa_roster_peer_errors` increments and the client is evicted on a gRPC exception.
- [ ] Deserializing the written `rsa-bootstrap-roster.json` produces the same `NodeAddressBook` as was fetched.
- [ ] When Mirror Node is unreachable and no bootstrap file exists, the BN retries indefinitely and does not shut down.
- [ ] When Mirror Node is unreachable but a bootstrap file exists, the BN continues on the cached book and logs a WARNING.
- [ ] A Mirror Node response containing a node with a blank `public_key` logs a WARNING and skips the node.
- [x] A WRB block with a passing RSA proof (supermajority count) is accepted and persisted.
- [x] A WRB block with an insufficient RSA proof (below threshold) is rejected.
- [ ] `generate-roster-bootstrap.sh` produces a file that the plugin loads without errors.
- [ ] Testnet `rsa-bootstrap-roster.json` generated from `testnet.mirrornode.hedera.com` loads without errors.

---

## 11. Follow-on Ticket Mapping

|                                Ticket                                 |                                                                                                                                      Scope                                                                                                                                       |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [#2561](https://github.com/hiero-ledger/hiero-block-node/issues/2561) | Implement `RsaRosterBootstrapPlugin` per this design. Includes extending `ApplicationStateFacility` with `updateAddressBook`, extending `BlockNodeContext` with `NodeAddressBook nodeAddressBook`, PBJ read/write of `rsa-bootstrap-roster.pb`, and unit + integration tests.    |
| [#2562](https://github.com/hiero-ledger/hiero-block-node/issues/2562) | Implement RSA `SignedRecordFileProof` verification in `BlockVerificationService`. Reads `NodeAddressBook` via `getAddressBookForBlock()`, builds `node_id → PublicKey` map, applies the algorithm in §4.6. Includes proof-type routing logic and per-block verification metrics. |
| [#2660](https://github.com/hiero-ledger/hiero-block-node/issues/2660) | Implement `generate-roster-bootstrap.sh` operator script and document the Phase 2a cutover runbook.                                                                                                                                                                              |
| [#2682](https://github.com/hiero-ledger/hiero-block-node/issues/2682) | Add peer BN gRPC query step to `RsaRosterBootstrapPlugin` (`AddressBookFetcher`, new config fields, `rsa_roster_peer_requests`/`rsa_roster_peer_errors` metrics).                                                                                                                |

---

## 12. Open Questions and Deferred Items

| # |                                                                                                                                                    Question                                                                                                                                                    |                                                                                                                    Status                                                                                                                     |
|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | **Mirror Node down at startup — fail fast or retry with backoff?** When the MN API is unreachable and no local file exists the BN retries at `mnInitialQueryIntervalMillis` intervals and does not shut down. When a local file is present, the BN continues on the cached book and retries in the background. | **Resolved.** Direction: retry-with-backoff, not fail-fast. Once plugin health reporting is available, the plugin should surface its unhealthy state through that mechanism so the BN can remain running while signalling degraded operation. |
| 2 | Does the Block Stream simulator need to generate valid `SignedRecordFileProof` blocks for integration testing?                                                                                                                                                                                                 | Yes — flagged as a testing gap. If not available for Phase 2a, integration tests will use pre-recorded WRB blocks.                                                                                                                            |
| 3 | Should stake-weighted threshold be used instead of equal-weight once the `NodeAddress.stake` field is confirmed populated in the on-chain address book?                                                                                                                                                        | Deferred to #2562 — the equal-weight threshold is correct for Phase 2a.                                                                                                                                                                       |
| 4 | Should the roster structure used map to the `AddressBook` or the `TSSRoster`?                                                                                                                                                                                                                                  | `AddressBook` was chosen to utilize the same pathway explored by MN and WRB CLI as well as support record files from genesis outside of the Phase 2a timeline.                                                                                |
| 5 | Should the BN poll Mirror Node hourly for address book updates, or only at startup?                                                                                                                                                                                                                            | **Resolved.** The plugin schedules a periodic background poll for both the peer BN and Mirror Node, configurable via `bnSubsequentQueryIntervalMillis` and `mnSubsequentQueryIntervalMillis` (default 60 s each).                             |
| 6 | Should `RsaRosterBootstrapPlugin` have a defined lifetime? Should we note a timeline after which it can be removed?                                                                                                                                                                                            | **Resolved.** The plugin can be retired once all WRBs in the network carry a `TssSignedBlockProof` or `StateProof`. Until that transition is complete the plugin remains active.                                                              |
| 7 | What is the correct priority order when a block contains more than one proof type (`SignedRecordFileProof`, `StateProof`, `TssSignedBlockProof`)?                                                                                                                                                              | **Open.** The verification layer should attempt each available proof and accept the block if any proof passes.                                                                                                                                |
| 8 | Should we have a `app.state.rsaFailOnFetchError` flag to avoid needing a real file?                                                                                                                                                                                                                            | No, better to create a default `data/config/rsa-bootstrap-roster.json` file for use.                                                                                                                                                          |
