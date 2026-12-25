# clever-grpc

Pure CleverLang **Protocol Buffers v3**, **gRPC / gRPC-Web client & server** (`tonic-web` and browser compatible), and **HTTP/2 binary framing** library.

- **Zero `unsafe`**, **zero `extern`** across all `src/*.clvr` modules.
- **Plain TCP (`http://`) and TLS 1.3 (`https://`)** over CleverLang's capability-safe `Net` + sans-I/O `tls13` package.
- **Verified with property-based `law` tests** and live Winsock2 loopback client ↔ server integration tests.

## Modules

| File | Description |
| --- | --- |
| `src/proto.clvr` | Protocol Buffers v3 wire codec: varint (with 10-byte 64-bit overflow guard), ZigZag `sint32`/`sint64`, fixed32/64, IEEE-754 `F32`/`F64`, `ProtoWriter`, and streaming `ProtoReader` (submessages, packed varints, unknown field skipping). |
| `src/status.clvr` | Canonical gRPC status codes (`GRPC_OK = 0` .. `GRPC_UNAUTHENTICATED = 16`), `GrpcStatus`, `grpc-message` percent-encoding/decoding, and `GrpcMetadata` (ASCII & base64 `-bin` binary headers). |
| `src/framing.clvr` | 5-byte gRPC length-prefixed frames, gRPC-Web `0x80` trailer frames, `application/grpc-web-text` base64 codec (including concatenated multi-chunk frames), and RFC 9113 HTTP/2 binary frame codec (`DATA`, `HEADERS`, `SETTINGS`, `PING`, `GOAWAY`, `WINDOW_UPDATE`, `RST_STREAM`, 24-byte client preface). |
| `src/transport.clvr` | `parseGrpcUrl` (`http://`, `https://`, IPv6 literals, base path) and `GrpcStream` over `Net` (TCP + TLS 1.3). |
| `src/client.clvr` | `GrpcWebClient` (`unaryCall`, `unaryCallText`, CORS preflight) and `GrpcWebServer` (`grpcWebListen`, `grpcWebAcceptRequest`, `grpcWebSendResponse`, `grpcWebSendError`, `grpcWebHandleOptions`). |
| `src/laws.clvr` | Property-based and deterministic specification laws. |

## Usage

### Protobuf v3 Encoding & Decoding

```clever
import clever_grpc.*

var w = protoWriter()
w.writeString(1u32, "world")
w.writeSint32(2u32, -42i32)
w.writeDouble(3u32, 3.14159)
val bytes = w.finish()

var r = protoReader(bytes)
for (step in 0u64 until 16u64) {
  val nxt = r.nextField()
  when (nxt) {
    is ProtoFieldResult.End -> break
    is ProtoFieldResult.Error -> break
    is ProtoFieldResult.Field -> {
      val f = nxt.field.share()
      if (f.fieldNum == 1u32) { val name = f.asString() }
      else if (f.fieldNum == 2u32) { val n = f.asSint32() }
    }
  }
}
```

### gRPC-Web Client (Binary & Text)

```clever
import clever_grpc.*

fun callGreeter(net: &mut Net, rng: &mut Rng): Result<GrpcResponse, GrpcStatus> {
  var client = grpcWebConnect(net, rng, "http://127.0.0.1:8080")?
  var meta = emptyMetadata()
  meta.insert("authorization", "Bearer secret")
  meta.insertBin("x-trace-bin", b"\xde\xad\xbe\xef")

  var w = protoWriter()
  w.writeString(1u32, "CleverLang")
  val resp = client.unaryCall(net, "helloworld.Greeter", "SayHello", w.finish(), meta)
  client.close(net)
  resp
}
```

Use `client.unaryCallText(...)` for `application/grpc-web-text` (base64), or `grpcWebConnectTls(net, rng, "https://...", caAnchors, nowSecs, timeoutMs)` for TLS 1.3 endpoints.

### gRPC-Web Server (`tonic-web` / Browser Compatible)

```clever
import clever_grpc.*

fun serveOnce(net: &mut Net): Result<Bool, String> {
  var server = grpcWebListen(net, "127.0.0.1", 8080u64)?
  val req = grpcWebAcceptRequest(net, server)?
  if (req.httpMethod == "OPTIONS") {
    val ok = grpcWebHandleOptions(net, req)
    net.close(req.conn)
    server.close(net)
    return ok
  }
  var reply = protoWriter()
  reply.writeString(1u32, "Hello from clever-grpc!")
  val ok = grpcWebSendResponse(net, req, reply.finish(), emptyMetadata(), emptyMetadata())
  net.close(req.conn)
  server.close(net)
  ok
}
```

`GrpcWebServer` automatically emits `Access-Control-Allow-Origin: *` and `Access-Control-Expose-Headers: grpc-status, grpc-message, grpc-status-details-bin`, responds to `OPTIONS` CORS preflight with `204 No Content`, and matches binary (`application/grpc-web+proto`) or text (`application/grpc-web-text`) encoding to the incoming request.

### HTTP/2 Binary Framing

```clever
import clever_grpc.*

val preface = h2ClientPreface() // "PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n"
val dataFrame = h2DataFrame(1u32, encodeGrpcFrame(payload, false), true)
val wire = encodeH2Frame(dataFrame)?
val decoded = tryDecodeH2Frame(wire, 0u64)
```

## Verification

```powershell
$env:CLEVER_CACHE = "$HOME\.clever"
clever lock --accept
clever check src/client.clvr
clever check examples/loopback_test.clvr
clever test src/laws.clvr --n 100
```
