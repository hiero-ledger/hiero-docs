# Hiero Block Node Metrics

## Summary

This document describes the metrics that are available in the system, its purpose, and how to use them.

**App level metric name prefix:** `blocknode`

These metrics expose **operational health, data‑integrity, and storage growth** for every stage of a Hiero Block Node (BN).
They are scraped by Prometheus with the **standard pull model**:

## Purpose

The purpose of metrics is to provide a way to measure the performance of the system. Metrics are used to monitor the system and to detect any issues that may arise. Metrics can be used to identify bottlenecks, track the performance of the system over time, and to help diagnose problems.

## Configuration

### Metrics HTTP Server

The metrics endpoint is served by the `hiero-metrics` library (`openmetrics-httpserver` module).
Properties are prefixed with `metrics.exporter.openmetrics.http.` and can be set via
`app.properties`, JVM system properties (`-D` flags), or Helm chart values under `blockNode.metrics`.

| Chart Value                  | JVM Property                                 | Description                         |  Default |
|:-----------------------------|:---------------------------------------------|:------------------------------------|---------:|
| `blockNode.metrics.hostname` | `metrics.exporter.openmetrics.http.hostname` | Bind address for the metrics server |  0.0.0.0 |
| `blockNode.metrics.port`     | `metrics.exporter.openmetrics.http.port`     | Prometheus endpoint port            |    16007 |
| `blockNode.metrics.path`     | `metrics.exporter.openmetrics.http.path`     | HTTP path for metrics endpoint      | /metrics |

See the [Configuration Document](configuration.md#metrics-endpoint-configuration) for details
on how these properties are injected.

## How to Access Metrics

```
http://<host>:16007/metrics
```

* Default port `16007`.
* Output is plain‑text in Prometheus exposition format (`# HELP`, `# TYPE`, `<metric> <value>`).

Example `scrape_configs` snippet:

        scrape_configs:
          - job_name: hiero-block-node
            static_configs:
              - targets: ['bn‑01.example.com:16007']   # change port if customised

---

## Metrics by Plugin

### app

**Plugin:** `app`
Node‑level state and current block numbers.

| Type  |             Name              |                                          Description                                           |
|-------|-------------------------------|------------------------------------------------------------------------------------------------|
| Gauge | `app_historical_oldest_block` | Oldest block the BN currently stores                                                           |
| Gauge | `app_historical_newest_block` | Newest block the BN currently stores                                                           |
| Gauge | `app_state_status`            | 0=Starting, 1=Running, 2=Shutting Down                                                         |
| Gauge | `app_current_version`         | Current Block Node version; value is always 0 — version string is in the `VersionString` label |

---

### Block Access

**Plugin:** `block-access [block-access-service]`
Observes the block access service that serves requests for blocks.

|  Type   |                Name                |                 Description                 |
|---------|------------------------------------|---------------------------------------------|
| Counter | `get_block_requests`               | Number of get block requests                |
| Counter | `get_block_requests_success`       | Successful single block requests            |
| Counter | `get_block_requests_not_available` | Requests for blocks that were not available |
| Counter | `get_block_requests_not_found`     | Requests for blocks that were not found     |

---

### Read Bulkhead

**Plugin:** shared SPI (`spi-plugins`), used by `block-access [block-access-service]` and `subscriber [stream-subscriber]`
Observes the shared bulkhead that caps concurrent block-storage reads. See [Block Read Bulkhead Configuration](configuration.md#block-read-bulkhead-configuration) for sizing.

|  Type   |           Name           |                                                 Labels                                                 |                                                                 Description                                                                 |
|---------|--------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Gauge   | `bulkhead_read_in_use`   | `resource` (`block`)                                                                                   | Permits currently held                                                                                                                      |
| Counter | `bulkhead_read_requests` | `resource` (`block`), `method` (`get_block`, `subscriber_catch_up`), `status` (`acquired`, `rejected`) | Acquire attempts. A `rejected` `get_block` is returned to the client as `RESOURCE_EXHAUSTED`; a `rejected` `subscriber_catch_up` is retried |

Saturation is `bulkhead_read_in_use` divided by the configured permits.

---

### Block Messaging

**Plugin:** `messaging [facility-messaging]`
Observes the messaging system that connects the publisher with subscribers and the rest of the system.

|  Type   |                          Name                           |                              Description                               |
|---------|---------------------------------------------------------|------------------------------------------------------------------------|
| Counter | `messaging_block_items_received`                        | Incoming block items seen by the mediator                              |
| Counter | `messaging_block_verification_notifications`            | Notifications issued after a failed verification                       |
| Counter | `messaging_block_persisted_notifications`               | Notifications issued after persistence                                 |
| Gauge   | `messaging_no_of_item_listeners`                        | Active item listeners                                                  |
| Gauge   | `messaging_no_of_notification_listeners`                | Active notification listeners                                          |
| Gauge   | `messaging_item_queue_percent_used`                     | Percent of item queue utilised                                         |
| Gauge   | `messaging_notification_queue_percent_used`             | Percent of notification queue utilised                                 |
| Gauge   | `messaging_unverified_block_queue_percent_used`         | Percent of unverified block queue utilised                             |
| Gauge   | `messaging_verified_block_queue_percent_used`           | Percent of verified block queue utilised                               |
| Counter | `messaging_unverified_block_events`                     | Unverified blocks sent (backfill, cloud storage)                       |
| Counter | `messaging_verified_block_events`                       | Verified blocks sent                                                   |
| Counter | `messaging_newest_block_known_to_network_notifications` | Notifications issued for newest block known to network                 |
| Counter | `messaging_next_expected_publisher_block_notifications` | Notifications issued after a publisher was told this node is behind it |
| Counter | `messaging_publisher_status_update_notifications`       | Notifications issued for publisher status updates                      |
| Counter | `messaging_tss_data_update_notifications`               | TSS data update notifications sent                                     |
| Counter | `messaging_address_book_history_update_notifications`   | Address book history update notifications sent                         |
| Counter | `messaging_stored_blocks_update_notifications`          | Stored blocks update notifications sent                                |
| Counter | `messaging_available_blocks_update_notifications`       | Available blocks update notifications sent                             |
| Counter | `messaging_handler_failures`                            | Messages skipped after a message handler failed                        |

---

### Publisher

**Plugin:** `publisher [block-node-publisher]`
Observes inbound streams from publishers.

|  Type   |                     Name                     |                                                 Description                                                 |
|---------|----------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Counter | `publisher_block_items_received`             | Live block items received (sum over all publishers)                                                         |
| Gauge   | `publisher_lowest_block_number_inbound`      | Lowest incoming block number                                                                                |
| Gauge   | `publisher_highest_block_number_inbound`     | Highest incoming block number                                                                               |
| Gauge   | `publisher_open_connections`                 | Connected publishers                                                                                        |
| Gauge   | `publisher_active_handlers`                  | Connected publishers not in passive mode: newly connected, or most recent request was not `AcknowledgeOnly` |
| Gauge   | `publisher_passive_handlers`                 | Connected publishers whose most recent request was `AcknowledgeOnly`                                        |
| Counter | `publisher_blocks_ack_sent`                  | Block‑ack messages sent                                                                                     |
| Gauge   | `publisher_latest_block_number_acknowledged` | Latest block number acknowledged by the Block Node                                                          |
| Counter | `publisher_stream_errors`                    | Publisher connection streams that end in an error                                                           |
| Counter | `publisher_stream_sets_dropped`              | Block item sets dropped because the block is missing a header                                               |
| Counter | `publisher_blocks_skips_sent`                | Block‑ack skips sent                                                                                        |
| Counter | `publisher_blocks_resend_sent`               | Block resend messages sent                                                                                  |
| Counter | `publisher_block_node_behind_sent`           | Node Behind Publisher messages sent                                                                         |
| Counter | `publisher_block_endofstream_sent`           | Block End-of-Stream messages sent                                                                           |
| Counter | `publisher_block_endstream_received`         | Block End-Stream messages received                                                                          |
| Counter | `publisher_block_send_response_failed`       | Failures to send a response to a publisher                                                                  |
| Counter | `publisher_receive_latency_ns`               | Network in-transit latency from block sent by publisher to fully streamed (header to proof), in nanoseconds |
| Counter | `publisher_block_items_messaged`             | Live block items delivered to the messaging service                                                         |
| Counter | `publisher_block_batches_messaged`           | Live block batches processed and sent to the messaging service                                              |
| Counter | `publisher_blocks_closed_complete`           | Blocks received complete (with both header and proof) by any handler                                        |
| Counter | `publisher_stall_timeouts_sent`              | Publishers terminated due to stall detection (silent ACCEPT winner)                                         |
| Counter | `publisher_flow_control_individual_pauses`   | Publisher handler pauses due to per-handler message budget exhaustion                                       |
| Counter | `publisher_flow_control_aggregate_pauses`    | Intervals where aggregate message budget was exceeded and all handler budgets were withheld                 |
| Counter | `publisher_flow_control_penalties_applied`   | Penalty pauses applied to handlers that repeatedly exhaust their budget                                     |
| Counter | `publisher_disconnected_oversize`            | Publishers disconnected because a block exceeded the cumulative per-block byte ceiling                      |

---

### Subscriber

**Plugin:** `stream-subscriber [block-node-stream-subscriber]`
Observes outbound streams served to subscribers.

|  Type   |               Name                |                           Description                           |
|---------|-----------------------------------|-----------------------------------------------------------------|
| Gauge   | `subscriber_open_connections`     | Connected subscribers                                           |
| Counter | `subscriber_errors`               | Errors while streaming to subscribers                           |
| Counter | `subscriber_idle_sessions_closed` | Subscriber sessions closed for exceeding the idle session limit |

---

### Verification

**Plugin:** `verification [block-node-verification]`
Measures block‑verification throughput and success rate.

|  Type   |                Name                |                                                          Description                                                           |
|---------|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Counter | `verification_blocks_received`     | Blocks received for verification                                                                                               |
| Gauge   | `verification_active_sessions`     | Currently active verification sessions (live size of the active sessions buffer)                                               |
| Counter | `verification_sessions_evicted`    | Sessions evicted from the active sessions buffer, labels: `lane={high_priority,low_priority}`                                  |
| Counter | `verification_sessions_superseded` | Publisher sessions cancelled because the publisher started its next block before finishing theirs                              |
| Counter | `verification_blocks_verified`     | Blocks that passed verification                                                                                                |
| Counter | `verification_blocks_failed`       | Blocks that failed verification                                                                                                |
| Counter | `verification_blocks_error`        | Internal errors during verification                                                                                            |
| Counter | `verification_block_time`          | Verification time per block (ns=nanoseconds)                                                                                   |
| Counter | `hashing_block_time`               | Hashing time per block (ns=nanoseconds)                                                                                        |
| Counter | `hashing_future_items_hashed`      | Future block item types hashed via the forward-compatibility numbering rule.                                                   |
| Counter | `hashing_future_items_not_hashed`  | Future block item types present in a block but not hashed (ignored).                                                           |
| Counter | `hashing_future_items_refused`     | Future block item types that caused a block to be refused.                                                                     |
| Counter | `verification_proof_total`         | [Block proof](./glossary.md#block-proof) verifications, labels: `proof_type={rsa,state_proof,tss}`, `result={success,failure}` |
| Counter | `rsa_roster_mismatch_total`        | RSA signatures from node IDs absent from the loaded address book                                                               |

---

### State Management

**Plugin:** `state-management [block-node-state-management-hashgraph]` (beta)
Replays verified block-stream `state_changes` onto a live, queryable copy of Hashgraph state.

|  Type   |            Name             |                              Description                              |
|---------|-----------------------------|-----------------------------------------------------------------------|
| Gauge   | `state_applied_block`       | Latest committed (reader-visible) block number applied to live state  |
| Gauge   | `state_size`                | Node count of the latest network-attested state                       |
| Gauge   | `state_ready`               | `1` once at the latest available block and not halted, else `0`       |
| Gauge   | `state_apply_halted`        | `1` when block apply has halted (e.g. footer hash mismatch), else `0` |
| Gauge   | `state_apply_latency_ms`    | Wall-clock duration of the most recent block apply, in milliseconds   |
| Counter | `state_hash_mismatch_total` | Cumulative footer hash mismatches observed                            |
| Gauge   | `state_block_lag`           | Blocks between the latest available block and the attested block      |

---

### files.recent

**Plugin:** `block-providers/files.recent [block-node-blocks-file-recent]`
Activity and utilization of the recent on‑disk tier.

|  Type   |                    Name                    |                  Description                   |
|---------|--------------------------------------------|------------------------------------------------|
| Counter | `files_recent_blocks_written`              | Blocks written to recent tier                  |
| Counter | `files_recent_blocks_read`                 | Blocks read from recent tier                   |
| Counter | `files_recent_blocks_deleted`              | Blocks deleted from recent tier                |
| Counter | `files_recent_blocks_deleted_failed`       | Blocks failed deletion from recent tier        |
| Gauge   | `files_recent_blocks_stored`               | Blocks stored in recent tier                   |
| Gauge   | `files_recent_total_bytes_stored`          | Bytes stored in recent tier                    |
| Counter | `files_recent_persistence_time_latency_ns` | Time taken to persist a block (ns=nanoseconds) |

---

### files.historic

**Plugin:** `block-providers/files.historic [block-node-blocks-file-historic]`
Activity and utilization of the historic on‑disk tier.

|  Type   |                 Name                 |              Description              |
|---------|--------------------------------------|---------------------------------------|
| Counter | `files_historic_blocks_written`      | Blocks written to historic tier       |
| Counter | `files_historic_blocks_read`         | Blocks read from historic tier        |
| Gauge   | `files_historic_blocks_stored`       | Blocks stored in historic tier        |
| Gauge   | `files_historic_total_bytes_stored`  | Bytes stored in historic tier         |
| Counter | `files_historic_zips_deleted_failed` | Zips failed deletion in historic tier |

---

### Host / Volume (external)

**Source:** host or platform-level exporter, not emitted by the Block Node process.
Free disk space for the `live` and `historic` volumes is not tracked by any BN metric, since
retention on each is governed by a block-count cap rather than a disk-size cap (see the
[Disk space alerting](./operations/production-guide/steady-state-operations.md#disk-space-alerting-operator)
operator guide). Track it via a host-level exporter, for example `node_filesystem_avail_bytes`
from node-exporter, or your platform's equivalent volume-usage metric for each mount.

---

### cloud-storage-archive

**Plugin:** `cloud-storage-archive`
Tracks long‑term archival jobs that push complete blocks to S3-compatible cloud storage.

|  Type   |                        Name                        |                       Description                       |
|---------|----------------------------------------------------|---------------------------------------------------------|
| Counter | `cloud_storage_archive_blocks_written`             | Blocks written to S3 cloud archive storage              |
| Counter | `cloud_storage_archive_failed_tasks`               | Failed cloud archive upload tasks                       |
| Counter | `cloud_storage_archive_successful_tasks`           | Successful cloud archive upload tasks                   |
| Counter | `cloud_storage_archive_stored_bytes`               | Total bytes stored in S3 cloud archive storage          |
| Counter | `cloud_storage_archive_duplicate_blocks_discarded` | Duplicate blocks discarded during cloud archive routing |

---

### Server Status API

**Plugin:** `server-status [block-node-server-status]`
Observes the server status API that provides information about the node.

|  Type   |               Name               |               Description                |
|---------|----------------------------------|------------------------------------------|
| Counter | `server_status_requests`         | Number of server status requests         |
| Counter | `server_status_details_requests` | Number of server status details requests |

### Throttle

**Plugin:** `server-status [block-node-server-status]`
Per-client and node-wide throttling of the `serverStatus`, `serverStatusDetail`, `getAddressBook` and `getTssData` methods. See [Throttle Configuration](./configuration.md#throttle-configuration).

|  Type   |               Name                |                                                                                   Description                                                                                    |
|---------|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Counter | `throttle_calls`                  | Calls to a throttled method, labels: `service`, `method`, `outcome={admitted,rejected_global_concurrency,rejected_client_concurrency,rejected_rate}`                             |
| Gauge   | `throttle_client_state_count`     | Number of distinct clients currently tracked by the throttle for a method, labels: `service`, `method`                                                                           |
| Gauge   | `throttle_in_flight`              | Current node-wide count of in-flight calls holding a concurrency permit for a method, labels: `service`, `method`                                                                |
| Gauge   | `throttle_clients_in_flight`      | Number of distinct clients currently holding at least one in-flight call for a method, labels: `service`, `method`                                                               |
| Counter | `throttle_permits_reaped`         | Permits force-released by the sweep after exceeding `maxPermitHoldSeconds`, labels: `service`, `method`. A sustained non-zero rate means calls are abandoned without completing. |
| Counter | `throttle_unknown_remote_address` | Calls whose client address could not be determined and were grouped under a shared fallback key                                                                                  |

> **Note:** The throttle counters are registered without a `_total` suffix; Prometheus appends `_total` at scrape time (for example `throttle_calls_total`).

### Backfill

**Plugin:** `backfill [block-node-backfill]`
Provides metrics related to the [backfill](./glossary.md#backfill) process, including On-Demand and Historical backfills.

|  Type   |              Name               |                                                       Description                                                       |
|---------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Counter | `backfill_gaps_detected`        | Total number of gaps detected during a scan (includes gaps re-detected while throttled by backoff)                      |
| Counter | `backfill_gaps_submitted`       | Total number of detected gaps actually submitted for backfill (excludes gaps throttled by backoff or already in-flight) |
| Counter | `backfill_blocks_fetched`       | Total number of blocks fetched during backfill                                                                          |
| Counter | `backfill_blocks_backfilled`    | Total number of blocks successfully backfilled                                                                          |
| Counter | `backfill_fetch_errors`         | Total number of errors encountered while fetching blocks                                                                |
| Counter | `backfill_retries`              | Total number of retries attempted during backfill                                                                       |
| Counter | `backfill_persistence_failures` | Total number of failures when persisting a fetched block during backfill                                                |
| Gauge   | `backfill_status`               | Current status of the backfill process (0=Idle, 1=Running)                                                              |
| Gauge   | `backfill_pending_blocks`       | Number of blocks pending to be backfilled                                                                               |
| Gauge   | `backfill_inflight_blocks`      | In-flight backfill blocks currently awaiting verification/persistence                                                   |

#### Cloud Expanded

**Plugin:** `cloud-storage-expanded`
Tracks the count and byte data size regarding single block uploads

|  Type   | Metric                                 | Description                                                                                                                                                       |
|---------|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Counter | `cloud_expanded_total_uploads`         | Number of blocks successfully uploaded.                                                                                                                           |
| Counter | `cloud_expanded_total_upload_failures` | Number of uploads that failed (S3 error, timeout, or compression error).                                                                                          |
| Counter | `cloud_expanded_total_upload_bytes`    | Total compressed bytes successfully uploaded.                                                                                                                     |
| Counter | `cloud_expanded_upload_latency_ns`     | Total time in nanoseconds for upload.                                                                                                                             |
| Gauge   | `cloud_expanded_pending_retry_blocks`  | Current count of blocks buffered in memory and awaiting a background retry upload.                                                                                |
| Counter | `cloud_expanded_retry_success`         | Blocks recovered by a later background retry after an initial upload failure.                                                                                     |
| Counter | `cloud_expanded_retry_exhausted`       | Blocks dropped after exhausting all retry attempts, evicted from the retry buffer to make room for a newer failure, or still buffered when the plugin shuts down. |

---

### cloud-storage-download

**Plugin:** `cloud-storage-download`
Tracks the blocks recovered from the bucket the Consensus Nodes upload blocks to. See
[Cloud Storage Download Plugin Configuration](./configuration.md#cloud-storage-download-plugin-configuration).

|  Type   |                  Name                   |                                                  Description                                                   |
|---------|-----------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Counter | `cloud_download_blocks`                 | Blocks of a pull range by outcome, one increment per block, labeled `result`.                                  |
| Counter | `cloud_download_copies_rejected`        | Copies discarded: bad zstd, parse error, wrong block number, or failed verification because of their content.  |
| Counter | `cloud_download_request_failures`       | Bucket probes and downloads that failed with an error response or a network error, or missed their deadline.   |
| Counter | `cloud_download_copies_downloaded`      | Block copies read in full, usable or not.                                                                      |
| Counter | `cloud_download_copy_latency_ns`        | Total time spent reading those copies, in nanoseconds.                                                         |
| Gauge   | `cloud_download_probe_block_latency_ms` | For the last probe block persisted during a pull: time from its consensus timestamp to its persistence, in ms. |

|       `result`        |                                            The block                                            |
|-----------------------|-------------------------------------------------------------------------------------------------|
| `persisted`           | Was persisted from its bucket copy.                                                             |
| `already_stored`      | Was stored by another source, before download, during the wait or after a failed verification.  |
| `not_present`         | Had no object in any node folder.                                                               |
| `download_failed`     | Had objects, but no usable copy.                                                                |
| `verification_failed` | Failed verification for two copies, or for its only copy, and was not stored by another source. |
| `persist_timeout`     | Was not persisted within `CLOUD_STORAGE_DOWNLOAD_PERSIST_WAIT_TIMEOUT_MS`.                      |

The last four end the pull. Blocks a pull never reached are not counted. A verification failure that says nothing
about the copy, such as an evicted verification session or missing verification data, also ends the pull, without a
count; the next poll tries the block again.

`cloud_download_blocks{result="persisted"}` is the recovery signal: any increase means streaming from
the Consensus Nodes fell behind and the bucket filled the gap. Each pull also logs one INFO line when
it starts and one when it ends, with the range, the counts and the duration.

The average read time of a copy is the rate of `cloud_download_copy_latency_ns` divided by the rate
of `cloud_download_copies_downloaded`. `cloud_download_probe_block_latency_ms` stays unchanged when a
pull ends before its probe block; an alert on it staying above 30000 shows a pull missed the 30 second
goal.

> **Note:** The counters are registered without a `_total` suffix; Prometheus appends `_total` at
> scrape time (for example `cloud_download_blocks_total{result="persisted"}`).

---

### roster-bootstrap-rsa

**Plugin:** `roster-bootstrap-rsa`
Tracks RSA address book loading and peer requests used to bootstrap the consensus node roster.

|  Type   |              Name               |                          Description                           |
|---------|---------------------------------|----------------------------------------------------------------|
| Gauge   | `roster_entries_loaded`         | Number of NodeAddress entries loaded at startup                |
| Gauge   | `roster_eras_loaded`            | Number of distinct block-range eras in the loaded address book |
| Gauge   | `roster_load_duration_ms`       | Time to load the RSA roster at startup (ms)                    |
| Counter | `rsa_roster_peer_requests`      | Peer gRPC requests made for RSA address book                   |
| Counter | `rsa_roster_peer_errors`        | Peer gRPC request errors for RSA address book                  |
| Counter | `rsa_roster_addressbook_errors` | Invalid address books fetched from peers                       |

---

### roster-bootstrap-tss

**Plugin:** `roster-bootstrap-tss`
Tracks [TSS](./glossary.md#tss-hints) data requests used to bootstrap the consensus node roster.

|  Type   |        Name         |            Description             |
|---------|---------------------|------------------------------------|
| Gauge   | `tss_data_peers`    | Current number of block node peers |
| Counter | `tss_data_requests` | TSS data requests made             |
| Counter | `tss_data_errors`   | TSS data request errors            |

---

### Health

**Plugin:** `health`
Observes the HTTP health-check endpoint used by Kubernetes liveness and readiness probes.

|  Type   |       Name        |                                                                                                        Description                                                                                                         |
|---------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Counter | `health_requests` | Health-check HTTP requests, labeled by endpoint and result. If this counter flatlines while the pod stays up, the health server has stopped accepting connections — an early signal before liveness/readiness probes fail. |

---

## Alerting Recommendations

Alerting rules can be created based on these metrics to notify the operations team of potential issues.
Utilizing Low (L), Medium (M) and High (H) severity levels, some recommended alerting rules to consider include:

Note: High level alerts are intentionally left out during the beta 1 phase to reduce noise.
As the product matures through beta and rc phases, high severity alerts will be added.

**Node Status**: High level alerts for overall node health

| Severity |       Metric       |      Alert Condition      |
|----------|--------------------|---------------------------|
| M        | `app_state_status` | If not equal to `RUNNING` |

**Disk Space**: Host-level alert for the `live` and `historic` volumes, since retention on each
is a block-count cap, not a disk-size cap (see [Host / Volume](#host--volume-external))

| Severity |            Metric             |                         Alert Condition                         |
|----------|-------------------------------|-----------------------------------------------------------------|
| M        | `node_filesystem_avail_bytes` | If free space on the `live` or `historic` mount drops below 15% |

**Publisher**: Alerts related to publisher connections and performance

| Severity |            Metric            |                   Alert Condition                   |
|----------|------------------------------|-----------------------------------------------------|
| L        | `publisher_open_connections` | If value exceeds 40, otherwise, configure as needed |

**Failures**: Alerts for various failure metrics

| Severity |                 Metric                 |                          Alert Condition                           |
|----------|----------------------------------------|--------------------------------------------------------------------|
| M        | `verification_blocks_error`            | If errors during verification exceed 3 in last 60s                 |
| M        | `publisher_block_send_response_failed` | If value exceeds 3 in the last 60s, otherwise, configure as needed |
| L        | `backfill_fetch_errors`                | If value exceeds 3 in the last 60s, otherwise, configure as needed |
| M        | `publisher_stream_errors`              | If value exceeds 3 in the last 60s, otherwise, configure as needed |

**Messaging**: Alerts for messaging service operations regarding block items and block notification

| Severity |                   Metric                    |                          Alert Condition                           |
|----------|---------------------------------------------|--------------------------------------------------------------------|
| L        | `messaging_item_queue_percent_used`         | If percentage exceeds 60%, otherwise, configure as needed          |
| L        | `messaging_notification_queue_percent_used` | If percentage exceeds 60%, otherwise, configure as needed          |
| M        | `messaging_handler_failures`                | If value exceeds 0 in the last 60s, otherwise, configure as needed |

**Verification**: Alerts for the active sessions buffer of the verification plugin

| Severity |             Metric              |                               Alert Condition                               |
|----------|---------------------------------|-----------------------------------------------------------------------------|
| L        | `verification_sessions_evicted` | If it increases continuously for 10 minutes, otherwise, configure as needed |

**Latency**: Alerts for latency metrics in receiving, hashing, verifying, and persisting blocks

| Severity |                   Metric                   |                   Alert Condition                    |
|----------|--------------------------------------------|------------------------------------------------------|
| M        | `publisher_receive_latency_ns`             | If value exceeds 20s, otherwise, configure as needed |
| M        | `hashing_block_time`                       | If value exceeds 2s, otherwise, configure as needed  |
| M        | `verification_block_time`                  | If value exceeds 20s, otherwise, configure as needed |
| M        | `files_recent_persistence_time_latency_ns` | If value exceeds 20s, otherwise, configure as needed |

**Cloud Expanded**: Alerts for metrics regarding expanded cloud storage (single-block S3 uploads)

> **Note:** The word "total" in these metric names (`cloud_expanded_total_uploads`,
> `cloud_expanded_total_upload_failures`, `cloud_expanded_total_upload_bytes`) is part of the
> descriptive name, not the Prometheus counter suffix. In Prometheus, every Block Node metric carries
> the app-level `blocknode_` prefix (see the top of this page) and Counter metrics also carry a
> `_total` suffix, producing the PromQL names shown in the table (for example,
> `cloud_expanded_total_uploads` is queried as `blocknode_cloud_expanded_total_uploads_total`).

| Severity | Alert                         | Metric                                                 |                              Condition                               |
|:---------|:------------------------------|:-------------------------------------------------------|----------------------------------------------------------------------|
| Warning  | Upload failure rate elevated  | `blocknode_cloud_expanded_total_upload_failures_total` | `rate(blocknode_cloud_expanded_total_upload_failures_total[5m]) > 0` |
| Critical | No uploads in expected window | `blocknode_cloud_expanded_total_uploads_total`         | `increase(blocknode_cloud_expanded_total_uploads_total[10m]) == 0`   |
| Warning  | Bytes stalled                 | `blocknode_cloud_expanded_total_upload_bytes_total`    | `rate(blocknode_cloud_expanded_total_upload_bytes_total[10m]) == 0`  |
