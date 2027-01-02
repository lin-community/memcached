# memcached

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin Memcached client for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`).

Provides Sans-IO codecs for both the **ASCII text protocol** and the **binary protocol (`0x80` request / `0x81` response, 24-byte header)** alongside a TCP client (`@file:When(BuildTarget.HAS_NET)`) featuring strict key validation and pre-allocation payload budget enforcement.

## Features

- **Pure Lin**: No FFI (only 2 `// SAFETY:`-audited `core.mem` slice ops in `src/errors.lin`); Sans-IO codecs (`src/errors.lin`, `src/text_proto.lin`, `src/bin_proto.lin`, `src/bin_proto_decode.lin`, `src/ring_pool.lin`) compile cleanly on `wasm32-wasi`, while `HAS_NET` isolates both the `std.net` client (`src/client.lin`, `src/pool.lin`) and the `smart-socket ^0.2.3` transport adapter (`src/smart_socket_transport.lin`, `src/smart_socket_text_proto.lin`, `src/smart_socket_client.lin`, `src/smart_socket_client_ops.lin`).
- **`smart-socket` framing & transport adapter (`HAS_NET`)**: `MemcachedBinaryProtocol` (zero-copy 24-byte header `PeekBinaryHeaderLengthField` on `ReadBuffer`), `MemcachedTextProtocol`, unified `MemcachedSocketProtocol` / `MemcachedProtocol.SocketProtocol`, `SharedBytes` multi-get batching (`EncodeBinaryGetMultiShared`, `EncodeTextGetMultiShared`), `MemcachedSocketClient` / `MemcachedSocketServer`, and TLS/`CustomTransport` hooks (`WithTls`, `WithCustomTransport`, `WithTransportAdapter`).
- **Dual protocol support**: `MemcachedProtocol.Text` and `MemcachedProtocol.Binary`.
- **Strict key validation**: Enforces `1..250` bytes and rejects whitespace, CR, LF, NUL, and control bytes (`< 0x21` or `0x7f`) before encoding.
- **Pre-allocation limits**: Validates `maxValueBytes` on declared text `VALUE` lengths and binary `bodyLen` headers *before* waiting for the rest of the frame or allocating buffers.
- **Complete core operations**: `Connect`, `Get`, `GetMulti`, `Set`, `Add`, `Replace`, `Delete`, `Incr`, `Decr`, `FlushAll`, `SaslPlainAuth`, `Quit`, and idempotent `Close`.
- **Consistent hashing, pooling & pipelined multi-get**: `ConsistentHashRing` (bounded virtual nodes up to `MAX_VIRTUAL_NODES = 4096` and `GroupKeysByNode`), thread-safe `MemcachedPool` (`Acquire`, `Release`, `GetMulti`, `Stats`, `Close`), text/binary `GetMulti` (`EncodeTextGetMulti`, `DecodeTextGetMulti`, `EncodeBinaryGetMulti`, `DecodeBinaryGetMulti` enforcing an aggregate `maxBatchBytes = min(limits.maxValueBytes * 64, I64_MAX)` cap), and binary SASL PLAIN codecs (`EncodeBinarySaslListMechs`, `DecodeBinarySaslListMechsResponse`, `EncodeBinarySaslPlainAuth`, `DecodeBinarySaslAuthResponse`).
- **Structured errors**: `MemcachedError` with `MemcachedErrorKind` (`InvalidKey`, `NotFound`, `NotStored`, `Exists`, `Protocol`, `LimitExceeded`, `Timeout`, `Io`).

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/memcached" = "0.1.6"
```

Example usage:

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

## Public API Overview

- Types: `MemcachedErrorKind`, `MemcachedError`, `MemcachedProtocol` (`Text`, `Binary`), `MemcachedItem`, `MemcachedLimits`
- Client (`HAS_NET`): `Connect(addr, proto, limits)`, `MemcachedClient.FromStream`, `Get`, `GetMulti`, `Set`, `Add`, `Replace`, `Delete`, `Incr`, `Decr`, `FlushAll`, `SaslPlainAuth`, `Quit`, `Close`
- `smart-socket` Adapter (`HAS_NET`): `MemcachedTextFrame`, `MemcachedFrame`, `PeekBinaryHeaderLengthField`, `MemcachedBinaryProtocol`, `MemcachedTextProtocol`, `MemcachedSocketProtocol`, `MemcachedProtocol.SocketProtocol`, `EncodeBinaryGetMultiShared`, `EncodeTextGetMultiShared`, `EncodeBinaryFrameShared`, `MemcachedSocketClient` (`WithTls`, `WithCustomTransport`, `GetMulti`, etc.), `MemcachedSocketServer` (`WithTransportAdapter`)
- Pool & ring: `PoolStats`, `MemcachedPool` (`New`, `Acquire`, `Release`, `GetMulti`, `Stats`, `Close`), `ConsistentHashRing` (`New`, `AddNode`, `RemoveNode`, `NodeCount`, `VirtualNodeCount`, `PickNode`, `GroupKeysByNode`)
- Multi-get & SASL PLAIN codecs: `BIN_OP_GETQ`, `BIN_OP_NOOP`, `BIN_OP_SASL_LIST_MECHS`, `BIN_OP_SASL_AUTH`, `BIN_STATUS_AUTH_ERROR`, `BIN_STATUS_AUTH_CONTINUE`, `MAX_MULTI_GET_KEYS`, `MAX_VIRTUAL_NODES`, `TextMultiGetResult`, `BinaryMultiGetResult`, `EncodeTextGetMulti`, `DecodeTextGetMulti`, `EncodeBinaryGetMulti`, `DecodeBinaryGetMulti`, `EncodeBinarySaslListMechs`, `DecodeBinarySaslListMechsResponse`, `EncodeBinarySaslPlainAuth`, `DecodeBinarySaslAuthResponse`
- Sans-IO text codec: `TextGetSpan`, `DecodeTextGetSpan`, `EncodeTextGet`, `EncodeTextGets`, `EncodeTextSet`, `EncodeTextAdd`, `EncodeTextReplace`, `EncodeTextStoreInto`, `EncodeTextDelete`, `EncodeTextIncr`, `EncodeTextDecr`, `EncodeTextFlushAll`, `EncodeTextQuit`, `DecodeTextGet`, `DecodeTextStore`, `DecodeTextDelete`, `DecodeTextCounter`, `DecodeTextFlushAll`
- Sans-IO binary codec: `BinaryHeader`, `BinaryFrame`, `BinaryFrameSpan`, `BinaryGetSpan`, `EncodeBinaryHeaderInto`, `EncodeBinaryFrameInto`, `EncodeBinaryGet`, `EncodeBinarySet`, `EncodeBinaryAdd`, `EncodeBinaryReplace`, `EncodeBinaryStoreInto`, `EncodeBinaryDelete`, `EncodeBinaryCounter`, `EncodeBinaryFlushAll`, `EncodeBinaryQuit`, `DecodeBinaryHeader`, `DecodeBinaryFrame`, `DecodeBinaryFrameSpan`, `DecodeBinaryGetResponse`, `DecodeBinaryGetResponseSpan`, `DecodeBinaryStatusResponse`, `DecodeBinaryCounterResponse`, `BinaryStatusToError`
- Validation helpers: `ValidateKey`, `ValidateKeyBytes`, `ValidateTtlSec`, `ValidateValueLen`

## Performance Baselines

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on `aarch64-macos` (`Lin 0.22.0`) for `0.1.6` (single-copy 24B/32B binary header+extras packing, zero-pin BE reads & short-slice `BytesEqual`, `END\r\n` fast path, zero-alloc `DecodeTextGetSpan` / `DecodeBinaryFrameSpan` / `DecodeBinaryGetResponseSpan`, and zero-copy `ReadBuffer` binary header length-field peeking):

| Benchmark | `0.1.6` Median | Throughput (`0.1.6`) | Allocs (`0.1.6`) |
| --- | ---: | ---: | ---: |
| `BenchEncodeTextSet` | `316.4 ns` | `771.5 MB/s` | `0 B / 0` |
| `BenchDecodeTextValue` | `732.0 ns` | `333.5 MB/s` | `323 B / 3` |
| `BenchDecodeTextValueSpan` (zero-alloc) | `329.5 ns` | `740.8 MB/s` | `0 B / 0` |
| `BenchEncodeBinarySet` | `149.2 ns` | `1.60 GB/s` | `0 B / 0` |
| `BenchDecodeBinaryGet` | `501.3 ns` | `487.0 MB/s` | `325 B / 3` |
| `BenchDecodeBinaryGetSpan` (zero-alloc) | `146.7 ns` | `1.63 GB/s` | `0 B / 0` |
| `BenchMemcachedBinaryProtocolDecode` | `945.8 ns` | `166.4 MB/s` | `304 B / 6` |

## Known Limitations

- Does not include built-in TLS transport (wrap with an external TLS stream/tunnel if needed).
- SASL support currently covers the binary `PLAIN` mechanism only (`SaslPlainAuth`).

## License

Apache-2.0. See [LICENSE](LICENSE).
