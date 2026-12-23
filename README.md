# memcached

Zero-dependency pure-Lin Memcached client for [Lin](https://github.com/linlang-dev/lin) (`>=0.20.0`).

Provides Sans-IO codecs for both the **ASCII text protocol** and the **binary protocol (`0x80` request / `0x81` response, 24-byte header)** alongside a TCP client (`@file:When(BuildTarget.HAS_NET)`) featuring strict key validation and pre-allocation payload budget enforcement.

## Features

- **Zero dependencies & pure Lin**: No FFI, no `unsafe`, works on any target for the Sans-IO codecs (`src/errors.lin`, `src/text_proto.lin`, `src/bin_proto.lin`) and isolates socket I/O in `src/client.lin`.
- **Dual protocol support**: `MemcachedProtocol.Text` and `MemcachedProtocol.Binary`.
- **Strict key validation**: Enforces `1..250` bytes and rejects whitespace, CR, LF, NUL, and control bytes (`< 0x21` or `0x7f`) before encoding.
- **Pre-allocation limits**: Validates `maxValueBytes` on declared text `VALUE` lengths and binary `bodyLen` headers *before* waiting for the rest of the frame or allocating buffers.
- **Complete core operations**: `Connect`, `Get`, `Set`, `Add`, `Replace`, `Delete`, `Incr`, `Decr`, `FlushAll`, `Quit`, and idempotent `Close`.
- **Structured errors**: `MemcachedError` with `MemcachedErrorKind` (`InvalidKey`, `NotFound`, `NotStored`, `Exists`, `Protocol`, `LimitExceeded`, `Timeout`, `Io`).

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/memcached" = ">=0.1.0"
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
- Client (`HAS_NET`): `Connect(addr, proto, limits)`, `MemcachedClient.FromStream`, `Get`, `Set`, `Add`, `Replace`, `Delete`, `Incr`, `Decr`, `FlushAll`, `Quit`, `Close`
- Sans-IO text codec: `EncodeTextGet`, `EncodeTextGets`, `EncodeTextSet`, `EncodeTextAdd`, `EncodeTextReplace`, `EncodeTextStoreInto`, `EncodeTextDelete`, `EncodeTextIncr`, `EncodeTextDecr`, `EncodeTextFlushAll`, `EncodeTextQuit`, `DecodeTextGet`, `DecodeTextStore`, `DecodeTextDelete`, `DecodeTextCounter`, `DecodeTextFlushAll`
- Sans-IO binary codec: `BinaryHeader`, `BinaryFrame`, `EncodeBinaryHeaderInto`, `EncodeBinaryFrameInto`, `EncodeBinaryGet`, `EncodeBinarySet`, `EncodeBinaryAdd`, `EncodeBinaryReplace`, `EncodeBinaryStoreInto`, `EncodeBinaryDelete`, `EncodeBinaryCounter`, `EncodeBinaryFlushAll`, `EncodeBinaryQuit`, `DecodeBinaryHeader`, `DecodeBinaryFrame`, `DecodeBinaryGetResponse`, `DecodeBinaryStatusResponse`, `DecodeBinaryCounterResponse`, `BinaryStatusToError`
- Validation helpers: `ValidateKey`, `ValidateKeyBytes`, `ValidateTtlSec`, `ValidateValueLen`

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` (`lin 0.20.2`, `aarch64-macos`):

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchEncodeTextSet` | 948.6 ns | 8.8% | 952.8 ns | 257.4 MB/s | 0 B | 0 |
| `BenchDecodeTextValue` | 8.5 us | 5.7% | 8.5 us | 28.6 MB/s | 561 B | 6 |
| `BenchEncodeBinarySet` | 1.4 us | 4.3% | 1.4 us | 168.7 MB/s | 0 B | 0 |
| `BenchDecodeBinaryGet` | 6.6 us | 15.4% | 7.1 us | 36.9 MB/s | 456 B | 7 |

## Known Limitations

- Does not implement SASL authentication.
- Does not include built-in TLS transport (wrap with an external TLS stream/tunnel if needed).
- Single-connection client only; consistent-hashing clusters and connection pooling should be layered outside this package.
- Single-key `Get` only (no multi-key `get k1 k2` batching helper yet).

## License

Apache-2.0. See [LICENSE](LICENSE).
