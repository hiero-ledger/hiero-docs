# Plugin Architecture

## Table of Contents

1. [Purpose](#purpose)
2. [Goals](#goals)
3. [Terms](#terms)
4. [Entities](#entities)
5. [Design](#design)
6. [Diagram](#diagram)
7. [Configuration](#configuration)

## Purpose

The Block Node is composed of many independently-developed functional components: block publishing, subscribing, verification, persistence, health checking, cloud archival, roster bootstrapping, and more. Rather than wiring these together statically at compile time, the Block Node uses a **plugin architecture** that discovers, configures, and manages the lifecycle of each component at runtime.

This document describes the design of that architecture — the `BlockNodePlugin` SPI, the `BlockNodeContext` facility registry, the inter-plugin messaging bus, and the conventions that allow any module to contribute behavior to the running node simply by providing an implementation of the SPI.

## Goals

- Allow functional components to be added, replaced, or removed without modifying the application bootstrap code.
- Provide each plugin with uniform, injected access to shared facilities (config, metrics, health, messaging, block storage, threading).
- Enforce a clear lifecycle (`configDataTypes → init → start → stop`) so plugins initialize and shut down cleanly.
- Enable high-throughput inter-plugin communication with back-pressure via a ring-buffer messaging bus.
- Support typed, immutable configuration for each plugin using Java records and the Swirlds Config API.
- Remain entirely within the Java Platform Module System so that module boundaries are enforced by the JVM.

## Terms

<dl>
  <dt>Plugin</dt>
  <dd>Any class that implements <code>BlockNodePlugin</code> and is registered as a Java module service. Plugins are the unit of extension — each adds a distinct capability to the running Block Node.</dd>

  <dt>Facility</dt>
  <dd>A shared service exposed through <code>BlockNodeContext</code>. Examples: <code>BlockMessagingFacility</code>, <code>HistoricalBlockFacility</code>, <code>HealthFacility</code>. Some facilities are themselves plugins (they implement <code>BlockNodePlugin</code>) but are loaded and wired before general plugins are initialized.</dd>

  <dt>SPI</dt>
  <dd>Service Provider Interface — a Java interface declared in the <code>spi-plugins</code> module and consumed via <code>java.util.ServiceLoader</code>. Plugins provide implementations of SPI interfaces in their own modules.</dd>

  <dt>BlockNodeContext</dt>
  <dd>An immutable Java record passed to every plugin during <code>init()</code>. It is the sole mechanism through which plugins access shared facilities. A single context instance is constructed at startup and never replaced. Changes to mutable shared state (TSS data, address book history, stored and available blocks) are delivered as application state notifications through <code>BlockMessagingFacility</code>.</dd>

  <dt>ServiceBuilder</dt>
  <dd>An interface passed alongside <code>BlockNodeContext</code> during <code>init()</code> that allows plugins to register HTTP and gRPC service routes on the Helidon web server.</dd>

  <dt>Disruptor</dt>
  <dd>The LMAX Disruptor ring buffer used by <code>BlockMessagingFacility</code> as the underlying transport between plugins, with one ring each for block items, block notifications, unverified blocks and verified blocks.</dd>

  <dt>BlockProviderPlugin</dt>
  <dd>A specialization of <code>BlockNodePlugin</code> that contributes a source of historical blocks (e.g., file system, S3, RAM cache). The <code>HistoricalBlockFacility</code> composes all registered providers in priority order.</dd>
</dl>

## Entities

### `BlockNodePlugin` (interface)

The root SPI interface. Every plugin implements this interface, and the application discovers all implementations via `ServiceLoader<BlockNodePlugin>`. All methods have default no-op implementations so plugins only override what they need.

|             Method              |       When called        |                                                                  Purpose                                                                   |
|---------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `name()`                        | Anytime                  | Human-readable identifier; defaults to the simple class name.                                                                              |
| `version()`                     | After load               | Returns the plugin's version from its JAR manifest.                                                                                        |
| `configDataTypes()`             | Before config load       | Declares `@ConfigData`-annotated record classes the plugin needs. All types are collected from every plugin before configuration is built. |
| `init(context, serviceBuilder)` | During startup           | Plugin receives its context and registers HTTP/gRPC routes. Facilities are available; background threads must not start yet.               |
| `start()`                       | After all `init()` calls | Plugin starts background threads and begins processing. All facilities are guaranteed to be fully initialized.                             |
| `stop()`                        | During graceful shutdown | Plugin stops threads and releases resources.                                                                                               |

### `BlockNodeContext` (record)

An immutable record injected into every plugin. Fields:

|           Field            |            Type            |                                       Description                                        |
|----------------------------|----------------------------|------------------------------------------------------------------------------------------|
| `configuration`            | `Configuration`            | Swirlds typed configuration. Plugins call `configuration.getConfigData(MyConfig.class)`. |
| `metricRegistry`           | `MetricRegistry`           | Register counters, gauges, and histograms.                                               |
| `serverHealth`             | `HealthFacility`           | Query node state; trigger graceful shutdown.                                             |
| `blockMessaging`           | `BlockMessagingFacility`   | Publish/subscribe to block items and block lifecycle notifications.                      |
| `historicalBlockProvider`  | `HistoricalBlockFacility`  | Random-access read of any stored block by number.                                        |
| `applicationStateFacility` | `ApplicationStateFacility` | Mutable node state: TssData, address books, stored and available blocks.                 |
| `serviceLoader`            | `ServiceLoaderFunction`    | Load additional SPI extensions at runtime.                                               |
| `threadPoolManager`        | `ThreadPoolManager`        | Create managed virtual-thread or platform-thread executors.                              |
| `blockNodeVersions`        | `BlockNodeVersions`        | Version information for all loaded plugins.                                              |
| `tssData`                  | `TssData`                  | Current threshold signature scheme data.                                                 |
| `nodeAddressBook`          | `NodeAddressBook`          | Current RSA address book for peer communication.                                         |

### `ServiceBuilder` (interface)

Passed to plugins during `init()`. Allows plugins to register routes without a direct dependency on Helidon.

```java
void registerHttpService(String path, HttpService... service);
void registerGrpcService(ServiceInterface service);
```

### `BlockMessagingFacility` (interface + plugin)

The inter-plugin event bus. Itself a plugin (and a required facility — startup fails if not found). Built on LMAX Disruptor ring buffers for high-throughput, low-latency delivery.

**Block Items** — a stream of `BlockItems` records carrying unparsed protobuf items for one logical block:
- `sendBlockItems(BlockItems)` — called by the publisher plugin for every batch received from a Consensus Node.
- `registerBlockItemHandler(BlockItemHandler, cpuIntensive, name)` — subscribe with back-pressure; a slow handler slows the producer.
- `registerNoBackpressureBlockItemHandler(...)` — subscribe without back-pressure; if the handler falls 80% behind, `onTooFarBehindError()` is called instead of blocking the producer.

**Block Notifications** — five typed notification events for block lifecycle milestones:

|               Notification               |       Sender        |                                        Meaning                                         |
|------------------------------------------|---------------------|----------------------------------------------------------------------------------------|
| `VerificationNotification`               | Verification plugin | Block failed cryptographic verification; carries no block data.                        |
| `PersistedNotification`                  | Storage plugins     | Block has been durably written by a provider.                                          |
| `NewestBlockKnownToNetworkNotification`  | Publisher plugin    | Consensus Node has reported the latest known block header.                             |
| `NextExpectedPublisherBlockNotification` | Publisher plugin    | A publisher was told this node is behind it; carries the next block this node expects. |
| `PublisherStatusUpdateNotification`      | Publisher plugin    | Publisher connection state changed.                                                    |

Any plugin may subscribe to notifications via `registerBlockNotificationHandler(BlockNotificationHandler, ...)`. Every such handler receives verification failures through `handleFailedVerification`. It does not receive backfilled blocks or blocks that passed verification, see Unverified Blocks and Verified Blocks below.

**Application State Notifications** — four typed notification events sent by the `ApplicationStateFacility` when node-level state changes. They travel on the block notification ring buffer:

|           Notification           |                           Meaning                           |
|----------------------------------|-------------------------------------------------------------|
| `TssDataNotification`            | TSS data (ledger ID, informational roster) changed.         |
| `AddressBookHistoryNotification` | The block-number-keyed RSA address book history changed.    |
| `StoredBlocksNotification`       | The stored block ranges changed.                            |
| `AvailableBlocksNotification`    | The union of the providers' available block ranges changed. |

Any plugin may subscribe via `registerApplicationStateNotificationHandler(ApplicationStateNotificationHandler, ...)`, and should call `unregisterApplicationStateNotificationHandler(...)` in `stop()`.

**Unverified Blocks**: whole blocks that are not verified yet and do not come from the live publisher, for example the blocks fetched by the backfill plugin or downloaded by the cloud storage download plugin. They travel on a ring buffer of their own, sized by `messaging.unverifiedBlockQueueSize`:
- `sendUnverifiedBlock(UnverifiedBlockEvent)`: called by backfill and cloud storage download for every block they fetch, with the `BlockSource` of the block. Several threads may send at once, and a full ring holds the sender back until the handlers catch up.
- `registerUnverifiedBlockHandler(UnverifiedBlockHandler, cpuIntensive, name)`: subscribe with back-pressure; the handler receives each block through `handleUnverifiedBlock`. The verification plugin is currently the only handler.
- `unregisterUnverifiedBlockHandler(UnverifiedBlockHandler)`: stop receiving unverified blocks.

`UnverifiedBlockHandler` is an interface of its own, separate from `BlockNotificationHandler`, and like `VerifiedBlockHandler` it is always gating. A plugin that needs both block notifications and unverified blocks implements both interfaces, registers both ways, and gets a separate thread for each ring.

**Verified Blocks**: whole blocks that passed verification, from any source. They travel as `VerifiedBlockEvent` records (block number, block hash, the whole block and its `BlockSource`, all mandatory) on a ring buffer of their own, sized by `messaging.verifiedBlockQueueSize`:
- `sendVerifiedBlock(VerifiedBlockEvent)`: called by the verification plugin for every block that passes verification, directly from the verification session thread. Several threads may send at once, and a full ring holds the sender back until the handlers catch up; verification then holds back the next blocks in its ordering stage. Block notifications, verification failures included, never wait on this ring.
- `registerVerifiedBlockHandler(VerifiedBlockHandler, cpuIntensive, name)`: subscribe with back-pressure; the handler receives each block through `handleVerifiedBlock`. The handlers are `BlockFileRecentPlugin`, `BlockFileHistoricPlugin`, `CloudStorageArchivePlugin`, `ExpandedCloudStoragePlugin` and `StateManagementPlugin`.
- `unregisterVerifiedBlockHandler(VerifiedBlockHandler)`: stop receiving verified blocks.

`handleVerifiedBlock` is only called for handlers registered with `registerVerifiedBlockHandler`. Each one gets a thread of its own, named `MessageHandler:VerifiedBlocks:<name>`, separate from any other thread that delivers messages to the same object. A `VerifiedBlockHandler` is always gating, so a plugin that also needs application state notifications (which are non-gating) handles them in a separate object. Blocks that failed verification never reach this ring: they are sent as a `VerificationNotification` on the block notification ring.

### `HistoricalBlockFacility` (interface + plugin)

Aggregates all registered `BlockProviderPlugin` implementations and presents a unified read interface:

- `block(long blockNumber)` → `BlockAccessor` — queries providers in descending priority order; returns the first non-null result.
- `availableBlocks()` → `BlockRangeSet` — the union of all providers' own available ranges. This is not the source of truth for availability; plugins query `ApplicationStateFacility.availableBlockSet()` instead (see below). The facility is used for retrieval, `block(n)`.

### `HealthFacility` (interface)

```java
enum State { STARTING, RUNNING, SHUTTING_DOWN }
State blockNodeState();
void shutdown(String className, String reason);
```

The `HealthServicePlugin` registers `/healthz/livez` and `/healthz/readyz` HTTP endpoints that return `200 OK` while the state is `RUNNING` and `503 Service Unavailable` otherwise.

### `ApplicationStateFacility` (interface)

A `BlockNodePlugin` provided by the `facility-app-state` module (`ApplicationStateFacilityPlugin`), registered in its `module-info.java` as a `provides ApplicationStateFacility` service. `BlockNodeApp` loads it through `ServiceLoader`, exposes it to every plugin as `BlockNodeContext.applicationStateFacility()`, and manages its lifecycle: it is initialized right after the messaging facility, started once the messaging facility is running, and stopped before it. The module also owns `ApplicationStateConfig` (the `app.state` configuration), the persisted state files, and the `app_historical_oldest_block` / `app_historical_newest_block` gauges.

```java
// Mutable state
void updateTssData(TssData tssData);
boolean updateAddressBookHistory(RangedAddressBookHistory history);
void addStoredBlockRange(BlockRange blockRange);

// Block availability, reported by BlockProviderPlugin implementations
void addAvailableBlockRange(BlockProviderPlugin provider, BlockRange blockRange);
void removeAvailableBlockRange(BlockProviderPlugin provider, BlockRange blockRange);

// Block availability, read by any plugin
List<BlockRange> availableBlocks();
BlockRangeSet availableBlockSet();
Optional<BlockProviderPlugin> blockProvider(long blockNumber);
```

TSS data and address book history updates are persisted to disk as JSON; stored block ranges are persisted periodically and at shutdown. Each change is dispatched to registered `ApplicationStateNotificationHandler` instances as an application state notification. Plugins that need the state already loaded at startup read it from the facility in `start()` (for example `storedBlocks()` or `rangedAddressBookHistory()`).

**Available blocks.** The facility is the source of truth for which blocks the node can serve. It does not read them from the `HistoricalBlockFacility`; each `BlockProviderPlugin` reports what it holds and the facility tracks it per provider:

- A provider calls `addAvailableBlockRange` from `init()` for the blocks it finds on disk, then again whenever it gains blocks, and `removeAvailableBlockRange` when it drops blocks (retention, pruning). The facility is initialized before every provider, so reporting from `init()` is safe.
- The available blocks are the union of the per-provider sets. A block stays available while any provider still holds it, so one provider dropping a block does not hide it when another still has it.
- `blockProvider(n)` returns the provider of block `n`; when several hold it, the one with the highest `defaultPriority()`.
- Reporting a range as available also records it as stored. Removing it from a provider only affects availability; the blocks stay in the stored ranges.
- `availableBlockSet()` returns an immutable snapshot that is rebuilt only when the available blocks change, so callers can query `min()`, `max()` and `contains()` on every request without copying. Plugins that need to know what can be served (block access, server status, subscribers, backfill, state management) read it here instead of from `HistoricalBlockFacility.availableBlocks()`.
- A change to the union is dispatched as an `AvailableBlocksNotification`. Because stored is always a superset of available, a `StoredBlocksNotification` follows when the stored ranges change too.

### `BlockProviderPlugin` (interface)

Specialization of `BlockNodePlugin` for block storage backends. Each provider declares a `defaultPriority()` (higher = preferred). The `HistoricalBlockFacility` loads all providers and sorts them by priority. A provider is also responsible for keeping the `ApplicationStateFacility` informed of the blocks it holds: it reports its on-disk ranges from `init()` and every later gain or loss with `addAvailableBlockRange` / `removeAvailableBlockRange`, passing itself as the provider.

## Design

### Plugin Discovery and Bootstrap Sequence

```
1. BlockNodeApp instantiates ServiceLoader for:
   a. BlockMessagingFacility   (required; throws if missing)
   b. ApplicationStateFacility (required; throws if missing; provided by facility-app-state)
   c. HistoricalBlockFacility  (constructed internally; discovers BlockProviderPlugins)
   d. BlockNodePlugin          (all other plugins)

2. Collect configDataTypes() from every plugin + built-in config types.

3. Load Configuration from sources (classpath properties, environment variables,
   system properties) using the collected record types.

4. Construct BlockNodeContext with all facilities + loaded config.

5. Call plugin.init(context, serviceBuilder) for every plugin (sequentially).
   Plugins register HTTP/gRPC routes via ServiceBuilder.

6. Start Helidon WebServer using routes accumulated in ServiceBuilder.

7. Start BlockMessagingFacility, then start ApplicationStateFacility, which loads
   its state from disk (TssData, address book history, stored block ranges) and
   dispatches the loaded state as application state notifications.

8. Call plugin.start() for every remaining plugin (in parallel via virtual threads).
   Plugins launch background workers, open network connections, etc.

9. Node is RUNNING. Plugins report state changes to ApplicationStateFacility,
   which persists them and sends application state notifications. The
   state dispatcher thread periodically persists stored block ranges.

10. On shutdown signal:
    a. Transition to SHUTTING_DOWN.
    b. Wait for configurable shutdown delay.
    c. Stop WebServer.
    d. Call plugin.stop() for every plugin other than the two facilities, then
       stop ApplicationStateFacility (flushes queued updates, persists block
       ranges), then BlockMessagingFacility.
    e. Close MetricRegistry.
    f. Exit JVM.
```

### Module System Integration

Every module declares its service registrations in `module-info.java`. The SPI module declares `uses` directives; provider modules declare `provides` directives. No classpath scanning occurs — the JVM resolves services at module-layer open time.

```java
// spi-plugins module-info.java
uses org.hiero.block.node.spi.BlockNodePlugin;
uses org.hiero.block.node.spi.blockmessaging.BlockMessagingFacility;
uses org.hiero.block.node.spi.historicalblocks.BlockProviderPlugin;

// facility-messaging module-info.java
provides org.hiero.block.node.spi.blockmessaging.BlockMessagingFacility
    with BlockMessagingFacilityImpl;

// health module-info.java
provides org.hiero.block.node.spi.BlockNodePlugin
    with HealthServicePlugin;
```

Adding a new plugin requires only:
1. Implementing `BlockNodePlugin` (or a specialization).
2. Declaring `provides ... with YourPlugin` in `module-info.java`.
3. Adding the module to the Gradle build.

No changes to `BlockNodeApp` or any existing plugin are required.

### Inter-Plugin Messaging

The `BlockMessagingFacility` decouples producers from consumers using four independent Disruptor ring buffers:

```
Publisher Plugin
      │
      ▼  sendBlockItems()
┌─────────────────────┐
│  Block Items Buffer  │  (Disruptor ring)
└─────────────────────┘
      │           │
      ▼           ▼
 Subscriber    Verification    ...  (N handlers, each with optional back-pressure)

Block Lifecycle Events (verification failures, persistence, etc.)
      │
      ▼  sendFailedBlockVerification() / sendBlockPersisted() / ...
┌────────────────────────────┐
│  Block Notification Buffer  │  (Disruptor ring)
└────────────────────────────┘
      │           │
      ▼           ▼
  Subscriber   Publisher   ...  (N handlers)

Backfill / Cloud Storage Download / Other Plugins
      │
      ▼  sendUnverifiedBlock()
┌────────────────────────────┐
│  Unverified Block Buffer   │  (Disruptor ring)
└────────────────────────────┘
      │
      ▼
 Verification   (handlers registered with registerUnverifiedBlockHandler)

Verification
      │
      ▼  sendVerifiedBlock()
┌────────────────────────────┐
│  Verified Block Buffer     │  (Disruptor ring)
└────────────────────────────┘
      │           │
      ▼           ▼
   Storage   State Management   (handlers registered with registerVerifiedBlockHandler)
```

Handlers registered with back-pressure (default) slow the producer if they fall behind, providing flow control. Handlers registered without back-pressure (`NoBackPressureBlockItemHandler`) are called with a skip notification (`onTooFarBehindError`) when they fall more than 80% of the ring size behind.

### Typed Configuration

Each plugin declares the `@ConfigData`-annotated record classes it needs in `configDataTypes()`. All types from all plugins are aggregated before configuration is loaded, so a single `Configuration` instance serves the entire node.

```java
// Declaring config needs
@Override
public List<Class<? extends Record>> configDataTypes() {
    return List.of(PublisherConfig.class);
}

// Using config in init()
@Override
public void init(BlockNodeContext context, ServiceBuilder serviceBuilder) {
    PublisherConfig config = context.configuration().getConfigData(PublisherConfig.class);
}
```

Configuration sources are applied in ascending priority order:
1. Classpath (`application.properties`)
2. Environment variables (auto-mapped: `BLOCK_NODE_PUBLISHER_MAX_CONNECTIONS` → `publisher.maxConnections`)
3. System properties

### Mutable State Propagation

`TssData`, the RSA address book history, and the stored and available block ranges can change while the node is running (e.g., when a bootstrap plugin fetches peer data). Updates flow as follows:

```
Bootstrap Plugin
    │
    ▼ applicationStateFacility.updateTssData(newData)
ApplicationStateFacilityPlugin
    │
    ├── Install the new value (compare-and-set; older data is ignored)
    │
    ▼
State dispatcher thread
    │
    ├── Persist to disk (JSON)
    ▼ blockMessaging.sendTssDataUpdate(TssDataNotification)
BlockMessagingFacility
    │
    ▼ handler.handleTssDataUpdate(notification) for every registered handler
```

Block availability follows the same path in the other direction: a provider reports a change and the facility owns the result.

```
BlockProviderPlugin (e.g. blocks-file-recent)
    │
    ▼ applicationStateFacility.addAvailableBlockRange(this, range)
ApplicationStateFacilityPlugin
    │
    ├── Record the range against that provider and add it to the stored blocks
    ├── Recompute the union across providers; stop if available and stored are unchanged
    │
    ▼
State dispatcher thread
    ▼ blockMessaging.sendAvailableBlocksUpdate(AvailableBlocksNotification)
    ▼ blockMessaging.sendStoredBlocksUpdate(StoredBlocksNotification)   (if the stored ranges changed)
BlockMessagingFacility
    │
    ▼ handler.handleAvailableBlocksUpdate / handleStoredBlocksUpdate for every registered handler
```

The `BlockNodeContext` is never replaced. Each handler runs on its own messaging thread and receives notifications in the order they were sent, so a handler never sees older TSS data after newer data.

## Diagram

### Plugin Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Discovered : ServiceLoader.load()
    Discovered --> Configured : configDataTypes() collected
    Configured --> Initialized : init(context, serviceBuilder)
    Initialized --> Running : start()
    Running --> Stopped : stop()
    Stopped --> [*]
```

### Startup Sequence

```mermaid
sequenceDiagram
    participant App as BlockNodeApp
    participant SL as ServiceLoader
    participant P as Plugin (N)
    participant WS as Helidon WebServer

    App->>SL: load(BlockMessagingFacility)
    SL-->>App: facility instance
    App->>SL: load(BlockNodePlugin)
    SL-->>App: [plugin1, plugin2, ..., pluginN]
    loop each plugin
        App->>P: configDataTypes()
        P-->>App: [ConfigRecord.class, ...]
    end
    App->>App: build Configuration
    App->>App: construct BlockNodeContext
    loop each plugin
        App->>P: init(context, serviceBuilder)
        P->>WS: registerHttpService / registerGrpcService
    end
    App->>WS: start()
    App->>App: start BlockMessagingFacility
    App->>App: load ApplicationState from disk
    App-->>P: application state notifications (registered handlers)
    loop each plugin (parallel)
        App->>P: start()
    end
```

### Messaging Architecture

```mermaid
flowchart LR
    PUB[Publisher Plugin] -->|sendBlockItems| BI[Block Items\nDisruptor]
    BI --> SUB[Subscriber Plugin]
    BI --> VER[Verification Plugin]
    BI --> N1[... Plugin N]

    BF[Backfill Plugin] -->|sendUnverifiedBlock| UB[Unverified Blocks\nDisruptor]
    CSD[Cloud Storage Download Plugin] -->|sendUnverifiedBlock| UB
    UB --> VER

    VER -->|sendVerifiedBlock| VB[Verified Blocks\nDisruptor]
    VB --> STOR[Storage Plugin]
    VB --> STATE[State Management Plugin]

    VER -->|sendFailedBlockVerification| BN[Block Notification\nDisruptor]
    STOR -->|sendBlockPersisted| BN
    BN --> SUB2[Subscriber Plugin]
    BN --> PUB2[Publisher Plugin]
    BN --> N2[... Plugin N]
```

### Module Dependency Structure

Plugins can be built internally, by the community, or by private thirdParties.

```mermaid
flowchart TD
    APP[block-node/app] -->|uses| SPI[block-node/spi-plugins]
    MSG[block-node/facility-messaging] -->|provides BlockMessagingFacility| SPI
    HIST[block-node/blocks-file-recent\nblock-node/blocks-file-historic\nblock-node/s3-archive] -->|provides BlockProviderPlugin| SPI
    CORE[block-node/xxx] -->|provides BlockNodePlugin| SPI
    COMM[block-node/xxx] -->|provides BlockNodePlugin| SPI
    PRIV[yyy/xxx] -->|provides BlockNodePlugin| SPI
    BAS[block-node/base\nblock-node/block-access-service\nblock-node/backfill\nblock-node/...] -->|provides BlockNodePlugin| SPI
    APP -->|runtime classpath| MSG & HIST & HEALTH & PUB & SUB & VER & BAS
```

## Configuration

The plugin architecture itself has no configuration. Each plugin declares its own configuration needs. The global sources and priorities are:

|                Source                | Priority |                  Example                  |
|--------------------------------------|----------|-------------------------------------------|
| System properties                    | Highest  | `-Dpublisher.maxConnections=10`           |
| Environment variables                | Middle   | `BLOCK_NODE_PUBLISHER_MAX_CONNECTIONS=10` |
| `application.properties` (classpath) | Lowest   | `publisher.maxConnections=10`             |

Environment variable mapping: `BLOCK_NODE_` prefix is stripped, remaining text is lowercased with `_` converted to `.` to match property key format.
