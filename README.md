# wang-kafka

English | [简体中文](README-CN.md)

Kafka classic wire codec and persistent plaintext client in Wang:
ApiVersions/Metadata v0, Produce v3 and Fetch v4. Explicit single-topic,
single-partition requests; no TLS/SASL, consumer groups or automatic retries.

## Delivery and consumption

- `Produce` preserves leader acknowledgement (`acks=1`).
  `ProduceDurable` explicitly requests `acks=-1` (all in-sync replicas).
  Broker configuration/min.insync.replicas, replication and retention determine
  actual durability. This is non-idempotent production: never retry a lost
  acknowledgement automatically, since the write outcome may be unknown.
- Produce v3 responses must match the requested topic and partition, with a
  complete response tail; broker errors and invalid offsets are not success.
- `FetchRecords` parses Fetch v4 for the requested topic/partition and returns
  error code, high watermark, last stable offset and typed record offsets plus
  nullable key/value hex bytes. CRC32C, batch size, record varints, nested header
  lengths and ordering are checked before exposing records.
- Supports uncompressed, nontransactional magic-v2 batches. Compressed/control/
  transactional batches, nonempty aborted transaction metadata, partial batches
  or malformed records fail explicitly; no partially decoded success. Headers
  and timestamps are validated/skipped but not exposed. Limit 4096 batches and
  4096 records per response, 4096 headers per record. Produce supports one
  string value per batch, max 1 MiB.
- `FetchResult.HasValue` tests exact decoded record value at/after the requested
  offset (not raw byte substring). Raw `BodyHex` remains available. Empty string
  input preserves its prior no-search meaning; use `FetchRecords` to distinguish
  null and empty payload.

## Bounded transport contract

`Connect` has a 16 MiB response-frame cap.
`AdoptSocket(socket, clientId, maxResponseBytes, timeoutMs)` transfers
ownership of a connected plaintext socket and allows a smaller cap (minimum
four bytes for correlation ID). Full requests and replies use byte windows;
validate size before allocation. Correlation ID must match the issued request.
Malformed/oversized/desynchronized frames close the connection. One caller
at a time. `ResponseHeader.FirstErrorCode` is the first two body bytes for
older generic callers, not an API-independent Kafka status. Typed operations
parse their corresponding status fields.

Transport traps from underlying Net are not yet recoverable; no absolute
operation/connect deadlines, retries, reconnect, idempotent producer,
transaction support, compression, TLS/SASL or group coordination. Broker
discovery/leader selection and consumer offset storage are application concerns.

## Local receipt (2026-12-28)

Wang 1.0.9 Apple Silicon: `wang test tests --strict -j 1` and
`wang test tests --strict --native -j 1`: each 17/17, zero unsupported.
Actual localhost TCP mock verifies exact request bytes, correlation/frame
bounds, all-ISR ack flag, typed Produce replies, exact Fetch value matching.
Golden record batch validates CRC and malformed/compressed rejection.
No live Kafka broker, replicated cluster durability, TLS/SASL, WBC or
cross-platform verification claimed.

Protocol reference: [Apache Kafka protocol](https://kafka.apache.org/protocol.html).


2026-12-29: canonical Wang `const` declaration migration. Current Mac arm64
compiler passed strict VM/native targeted suites 17/17 each. Not a new
external-service, TLS or Linux acceptance result.

Strict ownership follow-up: wire cursor owns its position/validity and record collector owns the output list. Strict package and consumer checks pass, 17 affected VM/native cases each including typed Fetch/CRC, Produce and local TCP correlation; no real Kafka broker/TLS test.

## Canonical source / 规范源码

Use dependency key/import alias `Kafka` and exact `src/Lib.wang` entry; Git distribution and historical tags unchanged. Actual strict retirement compiler19f2689062bb with CWANG=0 on Mac: ownership clean and 17/17 local synthetic VM tests. No new live service or native/platform claim.
