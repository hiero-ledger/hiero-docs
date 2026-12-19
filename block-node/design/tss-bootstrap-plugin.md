# TSS Bootstrap Plugin Design

## Table of Contents

1. [Purpose](#purpose)
2. [Goals](#goals)
3. [Terms](#terms)
4. [Entities](#entities)
5. [Design](#design)
6. [Diagram](#diagram)
7. [Configuration](#configuration)
8. [Metrics](#metrics)
9. [Exceptions](#exceptions)
10. [Acceptance Tests](#acceptance-tests)

## Purpose

We intend to create a new Block Node plugin (TSSBootstrapPlugin) that queries another Block Node's detailed status to pick up TSS configuration details needed to initiate TSS verification.

## Goals

- BN allows TssData to be set via configuration
- BN persists the latest TssData to a configured file path
- BN loads persisted TssData at startup
- BN periodically contacts peer BNs to get their TssData
- BN makes TssData available via the `getTssData` API
- The ApplicationStateFacility plugin provides an interface for BN Plugins to update TssData
- BN uses TssData.validFromBlock to determine which TssData is the latest
- BN updates plugins, on a separate thread, via a `TssDataNotification` when the TssData changes

## Terms

<dl>
  <dt>TSS</dt>
  <dd>Threshold Signing Scheme, which consists of two main algorithms: WRAPS and hinTS.</dd>
</dl>
<dl>
  <dt>WRAPS (Weighted Roster Attestation Proof System)</dt>
  <dd>Proves validity of the hinTS verification key  of the network with a given Ledger ID.</dd>
</dl>
<dl>
  <dt>hinTS (hinted Threshold Signature scheme)</dt>
  <dd>Produces a hinTS signature attesting to the claim that majority of node by weight attest to block root hash.
      This hinTS signature is verified using a daily hinTS verification key.</dd>
</dl>
<dl>
  <dt>WRAPS verification parameters</dt>
  <dd>What the TSS library verifies WRAPS against. They are embedded in the TSS library, so no WRAPS verification key is
      configured, stored in TssData or exchanged between Block Nodes.</dd>
</dl>
<dl>
  <dt>Ledger ID</dt>
  <dd>The identity of the network's chain of trust, published by the network in block 0 (LedgerIdPublication). The
      Block Node treats it as opaque and passes it to the TSS library with every verification.</dd>
</dl>
<dl>
  <dt>Schnorr public / private key</dt>
  <dd>A key produced privately by each node and used during the Roster update process to adopt a new TSS Roster.
      The Block Node does not use it to verify block proofs; the public keys appear only in the informational Roster.</dd>
</dl>

## Entities

### ApplicationStataFacility

- Responsible for notifying the plugins when application state changes.
- Sends a `TssDataNotification`, on a separate thread, through the `BlockMessagingFacility` to all registered
  `ApplicationStateNotificationHandler` instances when the `TssData` changes.
- Passed directly to the plugins as a member of the `BlockNodeContext`.
- Plugins can use the `updateTssData` method to update the `TssData`
- Processes requests to change `TssData`
- Persists `TssData`
- Loads persisted `TssData` prior to plugin initialization
- Implemented by the `ApplicationStateFacilityPlugin` (`facility-app-state`)

### BlockNodeContext

- Passed to plugins in a `BlockNodePlugin.init()` call. It is created once at startup and never replaced.
- Contains the ApplicationStateFacility used by plugins to update `TssData`.
- Contains the `BlockMessagingFacility` used by plugins to register an `ApplicationStateNotificationHandler` for
  `TssData` updates.

### ServiceStatusServicePlugin

- The plugin responsible for the `serverStatus`  and `serverStatusDetail` gRPC calls.
- Implements `ApplicationStateNotificationHandler.handleTssDataUpdate()` to receive `TssData` updates.
- Responds to peer requests for `TssData` via the `getTssData` call. `serverStatusDetail` also returns it until release
  0.49, marked deprecated.

### TssBootstrapConfig

- Used to configure the BN Peers that will be used to query `getTssData`
- Used to bootstrap TSS data via the Config
- Overrides initial data provided by the `ApplicationStateFacility`, if it has a newer validFromBlock than
  other sources.

### TssBootstrapPlugin

- Queries peer BNs for `TssData` via the `getTssData` gRPC call. A peer on an older version answers `NOT_FOUND` (`UNIMPLEMENTED` from
  a non-PBJ server), and the plugin then reads the deprecated `tss_data` field of `serverStatusDetail`.
- `TssData` can be configured using the `TssBootstrapConfig`
- `TssBootstrapConfig` data will override the `TssData` received during `init()`, if it has a newer validFromBlock than
  other sources.
- Notifies the `ApplicationStateFacility` when it has a `TssData` update.

### VerificationPlugin

- Verifies block 0
- Notifies the `ApplicationStateFacility` when it detects changes to `TssData`
- Implements `ApplicationStateNotificationHandler.handleTssDataUpdate()` to receive `TssData` updates

### TssData

- The protobuf `TssData` used in the `serverStatusDetailsResponse`

```markdown
/**
 * TSS information<br/>
 * `TssData` contains the Ledger Id, the block it is valid from, and informational
 * TssRoster information.
 * It is returned by the serverStatusDetail service.
 *
 * The `ledger_id` and `valid_from_block` fields SHALL be filled in, or none.
 */
message TssData {
    /**
     * The ledger id.<br/>
     * The only input, besides a block signature, needed to verify a TSS block proof.
     */
    bytes ledger_id = 1;

    /**
     * The wraps verification key.<br/>
     * No longer used: the TSS library embeds what it verifies against.
     * Producers SHOULD leave this field empty and consumers SHALL ignore it.
     */
    bytes wraps_verification_key = 2;

    /**
     * The current TSS roster.<br/>
     * Informational only, it is not needed to verify a TSS block proof.
     * This field MAY be unset.
     */
    TssRoster current_roster = 3;

    /**
     * The starting block number this TssData is valid from
     */
    uint64 valid_from_block = 4;
}

/**
 * TSS Roster information.
 *
 * `TssRoster` contains a list of roster entry
 */
message TssRoster {
    /**
     * The list of `RosterEntry`
     */
    repeated RosterEntry roster_entries = 1;
}

/**
 * A single TSS Roster entry.
 *
 * All fields are REQUIRED.<br/>
 * The `node_id` field SHALL match the same field for an entry in the Node Store
 * in consensus network state.<br/>
 * The `schnorr_public_key` MAY be a placeholder value if the associated node failed
 * to participate in the roster election within the required time limit.
 */
message RosterEntry {
    /**
     * The node id
     */
    uint64 node_id = 1;

    /**
     * The node weight
     */
    uint64 weight = 2;

    /**
     * The schnorr public key
     */
    bytes schnorr_public_key = 3;
}
```

## Design

- Delivers TSS booststrap information to a Block Node that does not have access to the network Block 0 transactions.
  - A new Block Node needs to learn the current TSS state (ledger ID and, for information, the Roster)
    - Plugin implements the existing `BlockNodePlugin` interfaces
    - The plugin queries a peer BN's `getTssData` gRPC endpoint to retrieve TSS information (falling back to the
      deprecated field of `serverStatusDetail` when the peer answers `NOT_FOUND` or `UNIMPLEMENTED`)
      - gRPC peer communication follows the same WebClient pattern used elsewhere in the codebase
    - The `ApplicationStateFacility` interface coordinates `TssData` changes between plugins
      - Handles requests to change `TssData`
      - Uses the greatest `TssData.validFromBlock` to determine which `TssData` to use.
      - Persists the latest `TssData`
      - Notifies plugins with a `TssDataNotification`, sent on a separate thread, when the `TssData` changes.
      - Implemented by the `ApplicationStateFacilityPlugin` (`facility-app-state`)
    - The plugin checks it's config at startup to see if `TSSData` is present in the config
    - `TssBootstrapPluginConfig` can be used for both testing and temporary initialization for a Block Node
    - The plugin will periodically query its peers for TSS data updates.
  - TSS data is exposed to other plugins
    - Plugins implement `ApplicationStateNotificationHandler` and register it with the `BlockMessagingFacility` during `init()`. The `ApplicationStateFacility` sends a `TssDataNotification`, on a separate thread, when the TSS data changes.
    - The `ServerStatusServicePlugin` implements `handleTssDataUpdate()` and receives TSS data updates from the `ApplicationStateFacility`

## Diagram

TBD

Consider using mermaid to generate one or more of the following:
- [User Journey](https://mermaid.js.org/syntax/userJourney.html)
- [Requirement Diagram](https://mermaid.js.org/syntax/requirementDiagram.html)
- [Sequence Diagram](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [Class Diagram](https://mermaid.js.org/syntax/classDiagram.html)
- [Block Diagram](https://mermaid.js.org/syntax/block.html)
- [Architecture Diagram](https://mermaid.js.org/syntax/architecture.html)
- [Flowchart](https://mermaid.js.org/syntax/flowchart.html)
- [State Diagram](https://mermaid.js.org/syntax/stateDiagram.html)
- [Entity Relationship Diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)**

## Configuration

### ApplicationStateFacility (ApplicationStateConfig)

- `app.state.tssBootstrapFilePath`. The file path to use to persist and load `TssData`

`TssData` updates are not polled: the `ApplicationStateFacility` persists and dispatches each update as it is reported.

### TssBootstrapPlugin (TssBootstrapConfig)

- `ledgerId`. Base64 encoded `ledgerId`
- `nodeId`. The node id
- `weight`. The weight
- `schnorrPublicKey`, Base64 encoded 'schnorrPublicKey'
- `validFromBlock`, The block number this 'TssData' is valid from
- `rosterValidFromBlock`, The block number this 'TssRoster' is valid from

## Metrics

TBD

## Exceptions

TBD

## Acceptance Tests

- TssData is loaded from disk at startup.
- TssData can be overwritten with config data, if the validFromBlock is greater than other sources.
- Plugins can notify the application that TssData has changed.
- The application will persist the latest TssData to disk.
- The application will notify registered handlers from a separate thread with a `TssDataNotification` when TssData has changed.

## FAQ

1. Plugin ordering — how does bootstrap init before verification? ServiceLoader doesn't guarantee order.
   - `init()` will be called on all plugins. Plugins that need `TssData` register an `ApplicationStateNotificationHandler`
     with the `BlockMessagingFacility` here.
   - Plugins may or may not submit `TssData` updates.
   - The `ApplicationStateFacility` will be started before `start()` is called on the plugins. It loads the persisted
     `TssData` and notifies the registered handlers of the newest `TssData`, based on the `validFromBlock` field of
     `TssData`, with a `TssDataNotification`.
   - Plugins will be updated during their lifetime using `ApplicationStateNotificationHandler.handleTssDataUpdate()`.
   - `handleTssDataUpdate()` will be called from a separate thread. Plugins should take care to update
     their internal state correctly.
2. Will the `TssBootstrapPlugin` persist the .bin file into the Verification PVC?
   - No plugin will write to storage managed by another plugin.
   - Plugins should not share configuration information.
   - The verification plugin should manage its own configuration
   - The `ApplicationStateFacility` will be responsible for persisting the `TssData`
   - When the verification plugins detects new `TssData`, ie Block 0, it will notify the `ApplicationStateFacility`.
   - The `ApplicationStateFacility` will update all registered handlers of `TssData` changes via a `TssDataNotification`
3. Is this plugin intended to run only once at BN first run.
   - The plugin will periodically query its peer BN servers to see if they have any `TssData` updates.
4. Where and how will it get the BN source(s) for trusted peers to get the TSS data from? We already have the concept of backfill peers.
   - Plugins should not share configuration information.
   - The `TssBootstrapPlugin` will manage its own configuration.
   - Perhaps the `ApplicationStateFacility` should manage the BN Peer information
     - BN peers for backfill are very likely not the same as BN peers for TSSData.
       In general the two should not try to coordinate.
