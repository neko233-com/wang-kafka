---
name: wang-kafka
description: "Use bounded Kafka request/response wire frames, typed Produce and Fetch record batches."
---

<!-- wang-library-agent-skill:v1 -->
# wang-kafka

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-kafka`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `4c4b2b63c6d5801c7bc773553df38f5e389e5e4b` (reviewed source, not a release tag).
- Catalog source evidence: `921ce46189ea545f055c9c71405fa857415fe52c` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Kafka = { git = "https://github.com/neko233-com/wang-kafka", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Kafka;`. Do not silently update an existing lock.

## Choose the API

`Connect`, `ProduceDurable`, `FetchRecords`, `DecodeProduceV3`, `DecodeFetchV4`, `Close`

- Check topic/partition identity, response correlation and typed record results; distinguish nullable keys/values.
- ProduceDurable uses all-in-sync-replica ACK request; preserve unknown transport outcomes.

## Boundaries

- No real Kafka cluster acceptance, TLS/SASL, consumer groups or idempotent producer. Fetch supports uncompressed nontransactional v2 batches only.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Kafka.test.wang`.
- Example from repo root: `wang test tests/Kafka.test.wang --strict -j 1` and `wang test tests/Kafka.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Exact current strict retirement compiler19f2689, CWANG=0 ownership clean and VM 17/17 local synthetic actual; historical native/live receipts remain separately scoped.
