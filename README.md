# mqtt

English | [简体中文](README.zh-CN.md)

Pure-Lin MQTT 3.1.1 and MQTT 5.0 packet codec and TCP/TLS 1.3 client library built on `std.net` and `lin-community/tls` (`>=0.5.0`). Requires Lin `>=0.22.0`.

## Features

- **Decoupled Packet Codec**
  - Works on all Lin targets without requiring `std.net`.
  - Supports all core control packets: `CONNECT`, `CONNACK`, `PUBLISH`, `PUBACK`, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `PINGREQ`, `PINGRESP`, `DISCONNECT`.
  - Complete Variable Byte Integer (Remaining Length, 1–4 bytes, `0..=268435455`), UTF-8 string, binary payload, and MQTT 5.0 typed `Property` encoding/decoding.
  - Single-buffer fast path for `PUBLISH`/`PINGREQ`/`PINGRESP` encoding.
  - Streaming buffered `Decoder` (`Feed` / `FeedString` / `DecodeNext`) with configurable `maxPacketSize` and strict malformed-frame validation.
- **MQTT 3.1.1 & Basic MQTT 5.0 Support**
  - Clean Session / Clean Start, Keep Alive, Last Will and Testament (`WillMessage`), Username/Password auth, and MQTT 5.0 properties & reason codes.
  - QoS 0 (`AtMostOnce`) and QoS 1 (`AtLeastOnce`) with automatic Packet Identifier allocation (`1..=65535`) and `PUBACK` handling.
- **TCP & TLS 1.3 Client over `std.net`**
  - `Connect`, `ConnectWithOptions`, `FromStream`, `FromTransport`, `Publish`, `PublishString`, `PublishWithProperties`, `Subscribe`, `SubscribeMany`, `Unsubscribe`, `UnsubscribeMany`, `Ping`, `ReadPacket`, `NextMessage`, `Disconnect`, `Close`.
  - Queues interleaved incoming packets while awaiting `PUBACK` / `SUBACK` / `UNSUBACK` / `PINGRESP`.
  - Unified `Transport` (`Plain(net.TcpStream)` / `Tls(tls.TlsStream)`) with append-style zero-copy reads, head-offset buffer compaction and `io.WriteAll` writes.
  - TLS 1.3 (`tlsEnabled = true`) verifies the server certificate chain and hostname by default; handshake or verification failures are rejected and never downgrade to plaintext. Supports custom `rootCaPem` and `serverName`.
  - IPv4 and IPv6 (`::1`) loopback support.
- **Pure Lin Ecosystem**
  - Pure Lin only (`std.net` + pure-Lin `lin-community/tls >=0.5.0` + `lin-community/smart-socket ^0.2.3`); full offline test suite including in-process local TCP and TLS 1.3 mock MQTT brokers.
- **`smart-socket ^0.2.3` High-Performance Transport Adapter** (`src/smart_transport.lin`, `@file:When(BuildTarget.HAS_NET)`)
  - `MqttProtocol(protocol, maxPacketSize)` implementing `smart_socket.Protocol[Packet]` with zero-copy `ReadBuffer` Variable Byte Integer probing, 2-byte `PINGREQ`/`PINGRESP` fast paths, and fail-fast packet size guards.
  - Immutable `SharedBytes` zero-copy packet/batch publishing and multi-session fan-out (`EncodeMqttPacketShared`, `EncodeMqttPublishShared`, `EncodeMqttBatchShared`, `WriteMqttShared`, `BroadcastMqttShared`).
  - Idle `PINGREQ` heartbeat plugin (`MqttHeartbeatPlugin`), bounded backpressure (`SmartTransportOptions`), TLS 1.3 `CustomTransport` hooks (`WrapTlsCustomTransport`, `WithMqttTlsServer`), and `SmartMqttServer` / `SmartMqttClient`.

## Installation

Add `lin-community/mqtt` to your `lin.toml`:

```toml
[dependencies]
"lin-community/mqtt" = "0.1.3"
```

Then fetch and build:

```bash
lin fetch
lin build
```

## Quick Start

### Basic Client Usage

```lin
import mqtt

pub fun Main() -> I64 {
	var client = match mqtt.Client.Connect("127.0.0.1", 1883, "lin-client") {
		.Ok(c) => c
		.Err(e) => {
			Println("Connect failed: ${e}")
			return 1
		}
	}
	defer { client.Close() }

	_ = client.Subscribe("sensors/temp", .AtLeastOnce)
	_ = client.PublishString("sensors/temp", "23.5", .AtLeastOnce, false)

	if let .Ok(msg) = client.NextMessage() {
		Println("${msg.topic}: ${msg.PayloadString()}")
	}

	_ = client.Disconnect()
	0
}
```

### MQTT 5.0, Auth & Last Will

```lin
import mqtt

pub fun ConnectV5() -> mqtt.Client ! mqtt.MqttError {
	var opts = mqtt.Options.Default()
	opts.host = "127.0.0.1"
	opts.port = 1883
	opts.clientId = "lin-v5-client"
	opts.protocol = .V5
	opts.SetAuth("alice", "secret")
	opts.will = .Some(mqtt.WillMessage.FromString("devices/1/status", "offline", .AtLeastOnce, true))
	opts.properties = [
		mqtt.Property.SessionExpiryInterval(300 as U32),
		mqtt.Property.User("sdk", "lin-mqtt"),
	]
	opts.readTimeoutMs = 5000
	mqtt.Client.ConnectWithOptions(opts)
}
```

### TLS 1.3 (`mqtts`)

```lin
import mqtt

pub fun ConnectTls(caPem: String) -> mqtt.Client ! mqtt.MqttError {
	var opts = mqtt.Options.Default()
	opts.host = "broker.example.com"
	opts.port = 8883
	opts.clientId = "lin-tls-client"
	opts.tlsEnabled = true
	opts.serverName = "broker.example.com" // optional; defaults to opts.host
	opts.rootCaPem = caPem // optional custom CA bundle; system roots used when empty
	opts.readTimeoutMs = 10000
	opts.writeTimeoutMs = 10000
	mqtt.Client.ConnectWithOptions(opts)
}
```

### Standalone Streaming Codec

```lin
import mqtt

pub fun RoundTrip() -> Unit ! mqtt.MqttError {
	let pkt = mqtt.Packet.Publish(mqtt.PublishPacket.FromString("demo/topic", "hello", .AtMostOnce, false, 0 as U16))
	let wire = try mqtt.EncodePacket(pkt, .V311)

	var dec = mqtt.Decoder.New(.V311)
	dec.Feed(wire)
	if let .Some(.Publish(p)) = try dec.DecodeNext() {
		Println(p.PayloadString())
	}
	.Ok(.())
}
```

## Development & Testing

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
