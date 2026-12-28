# wang-kafka

[English](README.md) | 简体中文

Kafka 线协议编解码：大端基础类型、zigzag varint、CRC32C、带帧请求（ApiVersions、Metadata、Produce、Fetch）、单记录 record batch v2 以及响应头解码。另含持久化明文 `KafkaClient`（Connect/ApiVersions/Metadata/Produce/Fetch/Close），不支持 TLS、SASL 或 consumer group。

## 有界传输

`Connect` 的响应帧上限为 16 MiB；`AdoptSocket` 可接管已连接
TCP socket 并设置更小上限及超时。收到长度前缀后先校验，再分配并完整
读取响应；校验 correlation ID；损坏、超限或关联错误即关闭连接。
底层 Net 异常仍可能 trap，不提供绝对截止时间或自动重试。
Fetch 仍为原始字节包含检查，并非完整 record 解码；不支持 TLS/SASL、
consumer group。Wang 1.0.9 Apple Silicon 定向 VM / Native 各 12/12
通过，实际 localhost TCP 模拟验证，不代表真实 broker 或跨平台验收。
