# clever-grpc (`v0.2.0`)

> [!WARNING]
> **Experimental — Not Production-Ready.** This library targets CleverLang `0.4` (beta) and implements custom pure-CleverLang Protobuf v3, HTTP/2, HPACK, gzip, and gRPC-Web stacks over a pure-CleverLang TLS 1.3 engine that have not undergone a formal security audit. CleverLang's native `Net` runtime is currently POSIX-only (Linux/macOS), and APIs may change before `1.0`. Use for experimentation, learning, and prototyping rather than production workloads.

Pure CleverLang **Protocol Buffers v3**, **HTTP/2 & gRPC-Web client/server**, **HPACK (RFC 7541)**, **4-pattern gRPC streaming**, **RFC 1952 gzip compression**, **ergonomic client/server builders & router**, and a **pure-CleverLang `.proto` → `.clvr` code generator (`clever-protoc`)**.

- **Zero `unsafe`**, **zero `extern`** across all `src/*.clvr` modules.
- **Plain TCP (`http://`) and TLS 1.3 (`https://`)** over CleverLang's capability-safe `Net` + sans-I/O `tls13` package.
- **RFC 1952 gzip compression** (`grpc-encoding: gzip`) powered by the verified `gzip` package + pure RFC 1951 fixed-Huffman LZ77 / stored-block DEFLATE encoder.
- **Full HTTP/2 (RFC 9113) + HPACK (RFC 7541)** with stream multiplexing, flow control, and all 4 gRPC streaming patterns (unary, server-streaming, client-streaming, bidirectional streaming).
- **Verified with 36 custom property-based & RFC test-vector `law` tests** (`207` total with prelude/std: `177` ok, `0` failed) and live OS TCP loopback integration tests (`examples/loopback_test.clvr` and `examples/h2_streaming_test.clvr`).

## Modules

| File | Description |
| --- | --- |
| `src/clever_grpc.clvr` | Root package header and module overview. |
| `src/proto.clvr` | Protocol Buffers v3 wire codec: varint (with 10-byte 64-bit overflow guard), ZigZag `sint32`/`sint64`, fixed32/64, IEEE-754 `F32`/`F64`, `ProtoWriter`, and streaming `ProtoReader` (submessages, packed varints, unknown field skipping). |
| `src/status.clvr` | Canonical gRPC status codes (`GRPC_OK = 0` .. `GRPC_UNAUTHENTICATED = 16`), `GrpcStatus`, `grpc-message` percent-encoding/decoding, and `GrpcMetadata` (ASCII & base64 `-bin` binary headers). |
| `src/compress.clvr` | RFC 1952 gzip encoder (`grpcCompressGzip`, fixed-Huffman LZ77 + stored-block fallback + CRC-32 + ISIZE) & decoder (`grpcDecompressGzip` via `gzip`), plus `encodeGrpcFrameCompressed` and `decodeGrpcFrameDecompressed`. |
| `src/framing.clvr` | 5-byte gRPC length-prefixed frames, gRPC-Web `0x80` trailer frames & multi-frame server-streaming bodies, `application/grpc-web-text` base64 codec, and RFC 9113 HTTP/2 binary frame codec (`DATA`, `HEADERS`, `SETTINGS`, `PING`, `GOAWAY`, `WINDOW_UPDATE`, `RST_STREAM`, `CONTINUATION`, 24-byte preface). |
| `src/hpack.clvr` | Full RFC 7541 HPACK: 61-entry static table, dynamic FIFO table with size updates & eviction, prefix integer codec, Appendix B Huffman encoder & canonical decoder, `HpackEncoder` & `HpackDecoder`. |
| `src/transport.clvr` | `parseGrpcUrl` (`http://`, `https://`, IPv6 literals, base path) and `GrpcStream` over `Net` (TCP + TLS 1.3). |
| `src/h2.clvr` | `H2Conn` & `H2Server`: HTTP/2 connection preface, `SETTINGS`/`PING`/`WINDOW_UPDATE`/`RST_STREAM`/`GOAWAY`, multiplexed client stream IDs (`1, 3, 5, ...`), and all 4 gRPC RPC patterns: unary, `GrpcServerStream`, `GrpcClientStream`, and `GrpcBidiStream`. |
| `src/client.clvr` | `GrpcWebClient` (`unaryCall`, `unaryCallText`, `serverStreamCall`, gzip support, CORS preflight) and `GrpcWebServer` (`tonic-web` / browser compatible). |
| `src/router.clvr` | Fluent `GrpcClientBuilder` (`grpcClient(url)...`), `GrpcRouter` route dispatch table, and `GrpcServerBuilder`. |
| `src/protoc.clvr` | Pure-CleverLang proto3 lexer, O(N) recursive-descent parser (`parseProtoFile`), and CleverLang code generator (`generateCleverProto`). |
| `tools/clever_protoc.clvr` | CLI wrapper around `src/protoc.clvr` to generate `.clvr` Protobuf models and typed HTTP/2 + gRPC-Web service stubs from `.proto` files. |
| `src/laws.clvr` | 36 custom property-based and RFC vector specification laws (Protobuf v3, gzip RFC 1952, HPACK RFC 7541 Appendix C, HTTP/2 RFC 9113, gRPC-Web, `GrpcRouter`, and `clever-protoc`). |
| `examples/loopback_test.clvr` | End-to-end OS TCP loopback gRPC-Web (binary/text), CORS preflight, and gRPC error status integration suite. |
| `examples/h2_streaming_test.clvr` | End-to-end OS TCP loopback HTTP/2 multiplexed unary, server-streaming, client-streaming, and bidirectional-streaming integration suite. |

## Usage

### Fluent Client Builder & HTTP/2 Streaming (All 4 Patterns)

```clever
import clever_grpc.*

fun demoHttp2(net: &mut Net, rng: &mut Rng): Result<GrpcStatus, GrpcStatus> {
  // Fluent client builder with custom default header, gzip compression, and timeout
  var conn = grpcClient("http://127.0.0.1:50051")
    .header("authorization", "Bearer secret-token")
    .gzip(true)
    .timeoutMs(5000u64)
    .connectHttp2(net, rng)?

  // 1. Unary RPC (gzip-compressed over HTTP/2)
  val unaryResp = conn.unaryCall(net, "demo.StreamSvc", "Echo", reqBytes, emptyMetadata())?

  // 2. Server-Streaming RPC
  var srvStream = conn.openServerStream(net, "demo.StreamSvc", "Watch", reqBytes, emptyMetadata())?
  for (i in 0u64 until 100u64) {
    val msg = srvStream.recvMsg(conn, net)?
    if (msg == null) { break }
    // handle streamed Protobuf message `msg`
  }

  // 3. Client-Streaming RPC
  var cliStream = conn.openClientStream(net, "demo.StreamSvc", "Sum", emptyMetadata())?
  cliStream.sendMsg(conn, net, chunk1)?
  cliStream.sendMsg(conn, net, chunk2)?
  val summaryResp = cliStream.finish(conn, net)?

  // 4. Bidirectional Streaming RPC (interleaved send & recv on one HTTP/2 stream)
  var bidi = conn.openBidiStream(net, "demo.StreamSvc", "Chat", emptyMetadata())?
  bidi.sendMsg(conn, net, ping1)?
  val pong1 = bidi.recvMsg(conn, net)?
  bidi.closeSend(conn, net)?
  val finalStatus = bidi.finish(conn, net)?

  conn.close(net)
  Ok(finalStatus)
}
```

### Server Builder & Service Router (`GrpcRouter`)

```clever
import clever_grpc.*

const ROUTE_ECHO: U32 = 1u32
const ROUTE_CHAT: U32 = 2u32

fun startServer(net: &mut Net): Result<H2Server, String> {
  val builder = grpcServerBuilder()
    .host("127.0.0.1")
    .port(50051u64)
    .timeoutMs(10000u64)
    .unary("/demo.StreamSvc/Echo", ROUTE_ECHO)
    .bidiStream("/demo.StreamSvc/Chat", ROUTE_CHAT)

  // Match incoming RPC paths via `builder.router.matchPath(rpc.path)`
  builder.listenHttp2(net) // or `.listenWeb(net)` for gRPC-Web
}
```

### Gzip Compression (`src/compress.clvr`)

```clever
import clever_grpc.*

val gzFrame = encodeGrpcFrameCompressed(protoBytes, true) // flags = 0x01, RFC 1952 gzip
val decoded = tryDecodeGrpcFrame(gzFrame, 0u64)
// decodeGrpcFrameDecompressed(frame, "gzip") -> Ok(protoBytes)
```

### Pure-CleverLang `.proto` → `.clvr` Code Generator (`clever-protoc`)

Parse any proto3 schema (messages, nested messages/enums, `repeated`, `optional`, `oneof`, `map<K, V>`, and `service` RPCs) and emit idiomatic CleverLang structs, `.encodeProto()` / `decode*Proto()` codecs, and typed HTTP/2 & gRPC-Web client stubs:

```powershell
$env:CLEVER_CACHE = "$HOME\.clever"

# Generate from a file via --root
clever run tools/clever_protoc.clvr main --root path\to\proto -- my_service.proto

# Or programmatically in CleverLang:
#   val code = generateCleverProto(protoSource)?
```

### gRPC-Web Client & Server (`tonic-web` / Browser Compatible)

```clever
import clever_grpc.*

fun callWeb(net: &mut Net, rng: &mut Rng): Result<GrpcResponse, GrpcStatus> {
  var client = grpcClient("http://127.0.0.1:8080")
    .header("authorization", "Bearer secret")
    .gzip(true)
    .connectWeb(net, rng)?
  val resp = client.unaryCall(net, "helloworld.Greeter", "SayHello", reqBytes, emptyMetadata())
  client.close(net)
  resp
}
```

## Verification

```powershell
$env:CLEVER_CACHE = "$HOME\.clever"
clever lock --accept
clever check src/router.clvr
clever check src/protoc.clvr
clever check tools/clever_protoc.clvr
clever check examples/loopback_test.clvr
clever check examples/h2_streaming_test.clvr
clever test src/laws.clvr --n 100
```

### Windows / Linux Notes

- **Linux / macOS**: `clever c examples/h2_streaming_test.clvr --exe -o h2_streaming_test` links directly against CleverLang's bundled POSIX `Net` runtime.
- **Windows**: Set `$env:CLEVER_CACHE = "$HOME\.clever"` when calling `clever`. `clever check`, `clever test`, `clever run tools/clever_protoc.clvr ...`, and `clever c --caps=host` run natively on Windows; because CleverLang 0.4.3's bundled `clever_io.c` targets POSIX (`arpa/inet.h`), use **WSL2 / Linux / macOS** for `clever c --exe`, or link `--caps=host` C output against a Winsock2 host harness.

## License

Licensed under the [MIT License](LICENSE).
