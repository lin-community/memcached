# memcached

[English](README.md) | 简体中文

零依赖纯 Lin Memcached 客户端，面向 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）。

内置 **ASCII 文本协议** 与 **二进制协议（`0x80` 请求 / `0x81` 响应，24 字节头）** 的 Sans-IO 编解码器，以及隔离在 `@file:When(BuildTarget.HAS_NET)` 下的 TCP 客户端，提供严格键校验与分配前长度预算保护。

## 特性

- **纯 Lin 实现**：零 FFI（仅 `src/errors.lin` 中 2 处带 `// SAFETY:` 审计的 `core.mem` 切片底层操作）；Sans-IO 编解码层（`src/errors.lin`、`src/text_proto.lin`、`src/bin_proto.lin`、`src/bin_proto_decode.lin`、`src/ring_pool.lin`）可在 `wasm32-wasi` 上无告警编译，`HAS_NET` 隔离 `std.net` 客户端（`src/client.lin`、`src/pool.lin`）与 `smart-socket ^0.2.3` 传输适配器（`src/smart_socket_transport.lin`、`src/smart_socket_text_proto.lin`、`src/smart_socket_client.lin`、`src/smart_socket_client_ops.lin`）。
- **`smart-socket` 帧协议与传输适配器（`HAS_NET`）**：提供 `MemcachedBinaryProtocol`（基于 `ReadBuffer` 的 24 字节头零拷贝 `PeekBinaryHeaderLengthField`）、`MemcachedTextProtocol`、统一 `MemcachedSocketProtocol` / `MemcachedProtocol.SocketProtocol`、`SharedBytes` 批量 multi-get（`EncodeBinaryGetMultiShared`、`EncodeTextGetMultiShared`）、`MemcachedSocketClient` / `MemcachedSocketServer` 与 TLS / `CustomTransport` 钩子（`WithTls`、`WithCustomTransport`、`WithTransportAdapter`）。
- **双协议支持**：`MemcachedProtocol.Text` 与 `MemcachedProtocol.Binary`。
- **严格键校验**：强制长度 `1..250` 字节，编码前拦截空白字符、CR、LF、NUL 以及全部控制字节（`< 0x21` 或 `0x7f`）。
- **分配前硬预算**：在等待完整载荷或分配缓冲区 *之前*，严格校验文本 `VALUE` 声明长度与二进制帧 `bodyLen`。
- **常用命令齐全**：`Connect`、`Get`、`GetMulti`、`Set`、`Add`、`Replace`、`Delete`、`Incr`、`Decr`、`FlushAll`、`SaslPlainAuth`、`Quit` 以及幂等 `Close`。
- **一致性哈希、连接池与批量 GetMulti**：提供 `ConsistentHashRing`（虚拟节点上限 `MAX_VIRTUAL_NODES = 4096`，支持 `GroupKeysByNode`）、线程安全 `MemcachedPool`（`Acquire`、`Release`、`GetMulti`、`Stats`、`Close`）、文本/二进制 `GetMulti` 批量编解码（`EncodeTextGetMulti`、`DecodeTextGetMulti`、`EncodeBinaryGetMulti`、`DecodeBinaryGetMulti`，统一强制聚合预算上限 `maxBatchBytes = min(limits.maxValueBytes * 64, I64_MAX)`）以及二进制 SASL PLAIN 认证编解码（`EncodeBinarySaslListMechs`、`DecodeBinarySaslListMechsResponse`、`EncodeBinarySaslPlainAuth`、`DecodeBinarySaslAuthResponse`）。
- **结构化错误**：`MemcachedError` 与 `MemcachedErrorKind`（`InvalidKey`、`NotFound`、`NotStored`、`Exists`、`Protocol`、`LimitExceeded`、`Timeout`、`Io`）。

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/memcached" = "0.1.6"
```

使用示例：

```lin
import memcached

fun Example() -> Unit ! memcached.MemcachedError {
	let limits = memcached.MemcachedLimits.Default()
	var client = try memcached.Connect("127.0.0.1:11211", .Binary, limits)
	defer { client.Close() }

	try client.Set("greeting", b"hello-lin", 0u32, 60)
	let item = try client.Get("greeting")
	let _text = String.FromBytes(item.value.AsSlice())

	try client.Set("counter", b"10", 0u32, 0)
	let _next = try client.Incr("counter", 5u64)
	try client.Delete("greeting")
	try client.Quit()
	.Ok(.())
}
```

## 公开 API 概览

- 核心类型：`MemcachedErrorKind`、`MemcachedError`、`MemcachedProtocol`（`Text`、`Binary`）、`MemcachedItem`、`MemcachedLimits`
- TCP 客户端（`HAS_NET`）：`Connect(addr, proto, limits)`、`MemcachedClient.FromStream`、`Get`、`GetMulti`、`Set`、`Add`、`Replace`、`Delete`、`Incr`、`Decr`、`FlushAll`、`SaslPlainAuth`、`Quit`、`Close`
- `smart-socket` 适配器（`HAS_NET`）：`MemcachedTextFrame`、`MemcachedFrame`、`PeekBinaryHeaderLengthField`、`MemcachedBinaryProtocol`、`MemcachedTextProtocol`、`MemcachedSocketProtocol`、`MemcachedProtocol.SocketProtocol`、`EncodeBinaryGetMultiShared`、`EncodeTextGetMultiShared`、`EncodeBinaryFrameShared`、`MemcachedSocketClient`（`WithTls`、`WithCustomTransport`、`GetMulti` 等）、`MemcachedSocketServer`（`WithTransportAdapter`）
- 连接池与一致性哈希环：`PoolStats`、`MemcachedPool`（`New`、`Acquire`、`Release`、`GetMulti`、`Stats`、`Close`）、`ConsistentHashRing`（`New`、`AddNode`、`RemoveNode`、`NodeCount`、`VirtualNodeCount`、`PickNode`、`GroupKeysByNode`）
- 批量 GetMulti 与 SASL PLAIN 编解码：`BIN_OP_GETQ`、`BIN_OP_NOOP`、`BIN_OP_SASL_LIST_MECHS`、`BIN_OP_SASL_AUTH`、`BIN_STATUS_AUTH_ERROR`、`BIN_STATUS_AUTH_CONTINUE`、`MAX_MULTI_GET_KEYS`、`MAX_VIRTUAL_NODES`、`TextMultiGetResult`、`BinaryMultiGetResult`、`EncodeTextGetMulti`、`DecodeTextGetMulti`、`EncodeBinaryGetMulti`、`DecodeBinaryGetMulti`、`EncodeBinarySaslListMechs`、`DecodeBinarySaslListMechsResponse`、`EncodeBinarySaslPlainAuth`、`DecodeBinarySaslAuthResponse`
- Sans-IO 文本协议：`TextGetSpan`、`DecodeTextGetSpan`、`EncodeTextGet`、`EncodeTextGets`、`EncodeTextSet`、`EncodeTextAdd`、`EncodeTextReplace`、`EncodeTextStoreInto`、`EncodeTextDelete`、`EncodeTextIncr`、`EncodeTextDecr`、`EncodeTextFlushAll`、`EncodeTextQuit`、`DecodeTextGet`、`DecodeTextStore`、`DecodeTextDelete`、`DecodeTextCounter`、`DecodeTextFlushAll`
- Sans-IO 二进制协议：`BinaryHeader`、`BinaryFrame`、`BinaryFrameSpan`、`BinaryGetSpan`、`EncodeBinaryHeaderInto`、`EncodeBinaryFrameInto`、`EncodeBinaryGet`、`EncodeBinarySet`、`EncodeBinaryAdd`、`EncodeBinaryReplace`、`EncodeBinaryStoreInto`、`EncodeBinaryDelete`、`EncodeBinaryCounter`、`EncodeBinaryFlushAll`、`EncodeBinaryQuit`、`DecodeBinaryHeader`、`DecodeBinaryFrame`、`DecodeBinaryFrameSpan`、`DecodeBinaryGetResponse`、`DecodeBinaryGetResponseSpan`、`DecodeBinaryStatusResponse`、`DecodeBinaryCounterResponse`、`BinaryStatusToError`
- 校验辅助函数：`ValidateKey`、`ValidateKeyBytes`、`ValidateTtlSec`、`ValidateValueLen`

## Performance Baselines（性能基线）

在 `aarch64-macos`（`Lin 0.22.0`）下使用 `lin bench --opt speed --time 100ms --samples 3 .` 实测 `0.1.6`（单拷贝 24B/32B 二进制帧头+extras 打包、无 GC pin 大端读取与短切片 `BytesEqual`、`END\r\n` 快路径、零分配 `DecodeTextGetSpan` / `DecodeBinaryFrameSpan` / `DecodeBinaryGetResponseSpan` 及零拷贝 `ReadBuffer` 二进制头长度探测）：

| 基准测试 | `0.1.6` 中位数 | `0.1.6` 吞吐 | `0.1.6` 分配 |
| --- | ---: | ---: | ---: |
| `BenchEncodeTextSet` | `316.4 ns` | `771.5 MB/s` | `0 B / 0` |
| `BenchDecodeTextValue` | `732.0 ns` | `333.5 MB/s` | `323 B / 3` |
| `BenchDecodeTextValueSpan`（零分配） | `329.5 ns` | `740.8 MB/s` | `0 B / 0` |
| `BenchEncodeBinarySet` | `149.2 ns` | `1.60 GB/s` | `0 B / 0` |
| `BenchDecodeBinaryGet` | `501.3 ns` | `487.0 MB/s` | `325 B / 3` |
| `BenchDecodeBinaryGetSpan`（零分配） | `146.7 ns` | `1.63 GB/s` | `0 B / 0` |
| `BenchMemcachedBinaryProtocolDecode` | `945.8 ns` | `166.4 MB/s` | `304 B / 6` |

## Known Limitations（已知限制）

- 暂不内置 TLS 加密隧道（如需加密传输，可在外层配合 `tls` 包或反向代理隧道）。
- SASL 认证目前仅覆盖二进制协议 `PLAIN` 机制（`SaslPlainAuth`）。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
