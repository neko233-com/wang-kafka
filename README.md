# wang-kafka

English | [简体中文](README-CN.md)

Kafka wire codec: big-endian primitives, zigzag varint, CRC32C, framed requests (ApiVersions, Metadata, Produce, Fetch), record batch v2 with single record, and response header decoding. Plus persistent plaintext `KafkaClient` (Connect/ApiVersions/Metadata/Produce/Fetch/Close) without TLS/SASL/consumer groups.

## Bounded transport contract

The synchronous client accepts a single request at a time. `Connect` has a
16 MiB response-frame cap. `AdoptSocket(socket, clientId, maxResponseBytes,
timeoutMs)` transfers ownership of an already connected plaintext socket and
allows a smaller cap (minimum four bytes for correlation ID).

All requests are sent fully using byte windows; incoming frame sizes are
checked before allocating the body. The response correlation ID must match
the issued request; malformed frames, EOF, mismatched correlation or excessive
size close the connection. The client never reads an advertised oversized
body or reuses the desynchronized socket. Transport traps from the underlying
Net API are not yet recoverable and absolute operation/connect deadlines are
not provided. There is no automatic retry, TLS/SASL, or group coordination.
`FetchResult.HasValue` is still a raw byte substring check, not typed record
decoding. `ResponseHeader.FirstErrorCode` is the first two body bytes for
legacy callers, not an API-independent Kafka status.

Local receipt 2026-12-28, Wang 1.0.9 Apple Silicon:
`wang test tests --strict -j 1` and
`wang test tests --strict --native -j 1`: 12/12 each, zero unsupported.
Local actual TCP peers cover exact request bytes, successive correlations,
custom and absolute bounds, malformed size and wrong correlation. Live
Kafka broker, cross-platform, WBC, TLS, and SASL not validated this round.
