# wang-kafka

[English](README.md) | 简体中文

纯 Wang 的经典 Kafka wire 与持久明文客户端：ApiVersions/Metadata v0、
Produce v3、Fetch v4。仅单 topic/partition 请求，不支持 TLS/SASL、
consumer group 或自动重试。

Produce 保留 leader 确认（acks=1）；ProduceDurable 明确请求全部 ISR
确认（acks=-1），真实持久性仍由 broker 的复制与 min.insync.replicas
等配置决定。不具备幂等 producer，丢失确认后禁止盲目重试。
Produce 响应校验 topic、partition、完整尾部及 broker 错误。
FetchRecords 返回 offset、可空 key/value hex、高水位与 last stable offset，
校验 CRC32C、record batch 长度、varint、header 长度和 offset 顺序。
只支持未压缩非事务 magic-v2 记录，控制/事务/压缩/截断批明确拒绝，
不返回部分成功。Fetch.HasValue 改为按解码后完整 value 精确匹配；
不再通过原始字节子串推断已消费。空/null 值通过 FetchRecords 区分。
响应帧 16 MiB，有界完整收发与 correlation 验证，异常帧关闭连接。

底层 Net I/O 仍可能 trap，无绝对截止时间及断线重试；
broker leader 发现、offset 持久化、幂等与集群协调待完成。
2026-12-28 Wang 1.0.9 Apple Silicon VM/native 定向各 17/17 通过，
无 unsupported。真实 localhost TCP mock 验证 acks=-1 请求、完整 Produce
响应、Fetch 精确匹配及其他有界边界；未在真实 Kafka broker 或复制集群
验证持久性，未验证 WBC、TLS/SASL 和跨平台。


2026-12-29：旧声明迁移到 `const`；当前 Mac arm64 编译器严格 VM/native 各 17/17。未重新验证真实服务。

严格所有权修正：线格式游标自身管理位置与有效性，记录收集器拥有输出列表。严格包及调用者检查通过，VM/Native 各 17 项（类型化 Fetch/CRC、Produce、本机 TCP 关联）；未连接真实 Kafka 或 TLS。

## Canonical source / 规范源码

Use dependency key/import alias `Kafka` and exact `src/Lib.wang` entry; Git distribution and historical tags unchanged. Actual strict retirement compiler19f2689062bb with CWANG=0 on Mac: ownership clean and 17/17 local synthetic VM tests. No new live service or native/platform claim.
