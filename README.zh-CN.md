# memcached

零依赖纯 Lin Memcached 客户端，面向 [Lin](https://github.com/linlang-dev/lin)（`>=0.20.0`）。

内置 **ASCII 文本协议** 与 **二进制协议（`0x80` 请求 / `0x81` 响应，24 字节头）** 的 Sans-IO 编解码器，以及隔离在 `@file:When(BuildTarget.HAS_NET)` 下的 TCP 客户端，提供严格键校验与分配前长度预算保护。

## 特性

- **零依赖纯 Lin**：零 FFI、零 `unsafe`；Sans-IO 编解码层（`src/errors.lin`、`src/text_proto.lin`、`src/bin_proto.lin`）可在无网络目标上编译，TCP 层隔离在 `src/client.lin`。
- **双协议支持**：`MemcachedProtocol.Text` 与 `MemcachedProtocol.Binary`。
- **严格键校验**：强制长度 `1..250` 字节，编码前拦截空白字符、CR、LF、NUL 以及全部控制字节（`< 0x21` 或 `0x7f`）。
- **分配前硬预算**：在等待完整载荷或分配缓冲区 *之前*，严格校验文本 `VALUE` 声明长度与二进制帧 `bodyLen`。
- **常用命令齐全**：`Connect`、`Get`、`Set`、`Add`、`Replace`、`Delete`、`Incr`、`Decr`、`FlushAll`、`Quit` 以及幂等 `Close`。
- **结构化错误**：`MemcachedError` 与 `MemcachedErrorKind`（`InvalidKey`、`NotFound`、`NotStored`、`Exists`、`Protocol`、`LimitExceeded`、`Timeout`、`Io`）。

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/memcached" = ">=0.1.0"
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
- TCP 客户端（`HAS_NET`）：`Connect(addr, proto, limits)`、`MemcachedClient.FromStream`、`Get`、`Set`、`Add`、`Replace`、`Delete`、`Incr`、`Decr`、`FlushAll`、`Quit`、`Close`
- Sans-IO 文本协议：`EncodeTextGet`、`EncodeTextGets`、`EncodeTextSet`、`EncodeTextAdd`、`EncodeTextReplace`、`EncodeTextStoreInto`、`EncodeTextDelete`、`EncodeTextIncr`、`EncodeTextDecr`、`EncodeTextFlushAll`、`EncodeTextQuit`、`DecodeTextGet`、`DecodeTextStore`、`DecodeTextDelete`、`DecodeTextCounter`、`DecodeTextFlushAll`
- Sans-IO 二进制协议：`BinaryHeader`、`BinaryFrame`、`EncodeBinaryHeaderInto`、`EncodeBinaryFrameInto`、`EncodeBinaryGet`、`EncodeBinarySet`、`EncodeBinaryAdd`、`EncodeBinaryReplace`、`EncodeBinaryStoreInto`、`EncodeBinaryDelete`、`EncodeBinaryCounter`、`EncodeBinaryFlushAll`、`EncodeBinaryQuit`、`DecodeBinaryHeader`、`DecodeBinaryFrame`、`DecodeBinaryGetResponse`、`DecodeBinaryStatusResponse`、`DecodeBinaryCounterResponse`、`BinaryStatusToError`
- 校验辅助函数：`ValidateKey`、`ValidateKeyBytes`、`ValidateTtlSec`、`ValidateValueLen`

## Performance Baselines（性能基线）

使用 `lin bench . --samples 5 --time 200ms` 实测（`lin 0.20.2`，`aarch64-macos`）：

| 基准测试 | Median | +/- | Mean | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchEncodeTextSet` | 948.6 ns | 8.8% | 952.8 ns | 257.4 MB/s | 0 B | 0 |
| `BenchDecodeTextValue` | 8.5 us | 5.7% | 8.5 us | 28.6 MB/s | 561 B | 6 |
| `BenchEncodeBinarySet` | 1.4 us | 4.3% | 1.4 us | 168.7 MB/s | 0 B | 0 |
| `BenchDecodeBinaryGet` | 6.6 us | 15.4% | 7.1 us | 36.9 MB/s | 456 B | 7 |

## Known Limitations（已知限制）

- 暂不支持 SASL 认证。
- 暂不内置 TLS 加密隧道（如需加密传输，可在外层配合 `tls` 包或反向代理隧道）。
- 仅提供单连接客户端；一致性哈希分片与连接池由调用方在外层组合。
- 仅支持单键 `Get`（暂未封装批量 `get k1 k2` 辅助方法）。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
