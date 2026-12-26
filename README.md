# mqtt

Pure-Lin MQTT 3.1.1 and MQTT 5.0 packet codec and TCP/TLS 1.3 client library built on `std.net` and `lin-community/tls`.

基于 `std.net` 与 `lin-community/tls` 的纯 [Lin](https://github.com/linlang-dev/lin) MQTT 3.1.1 与 MQTT 5.0 协议编解码及 TCP/TLS 1.3 客户端库。

---

## Features / 特性

- **Decoupled Packet Codec / 解耦的协议编解码层**
  - Works on all Lin targets without requiring `std.net`.
  - Supports all core control packets: `CONNECT`, `CONNACK`, `PUBLISH`, `PUBACK`, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `PINGREQ`, `PINGRESP`, `DISCONNECT`.
  - Complete Variable Byte Integer (Remaining Length, 1–4 bytes, `0..=268435455`), UTF-8 string, binary payload, and MQTT 5.0 typed `Property` encoding/decoding.
  - Streaming buffered `Decoder` (`Feed` / `FeedString` / `DecodeNext`) with configurable `maxPacketSize` and strict malformed-frame validation.
- **MQTT 3.1.1 & Basic MQTT 5.0 Support / 支持 MQTT 3.1.1 与基础 MQTT 5.0**
  - Clean Session / Clean Start, Keep Alive, Last Will and Testament (`WillMessage`), Username/Password auth, and MQTT 5.0 properties & reason codes.
  - QoS 0 (`AtMostOnce`) and QoS 1 (`AtLeastOnce`) with automatic Packet Identifier allocation (`1..=65535`) and `PUBACK` handling.
- **TCP & TLS 1.3 Client over `std.net` / 基于 `std.net` 的 TCP 与 TLS 1.3 客户端**
  - `Connect`, `ConnectWithOptions`, `FromStream`, `FromTransport`, `Publish`, `PublishString`, `PublishWithProperties`, `Subscribe`, `SubscribeMany`, `Unsubscribe`, `UnsubscribeMany`, `Ping`, `ReadPacket`, `NextMessage`, `Disconnect`, `Close`.
  - Queues interleaved incoming packets while awaiting `PUBACK` / `SUBACK` / `UNSUBACK` / `PINGRESP`.
  - Unified `Transport` (`Plain(net.TcpStream)` / `Tls(tls.TlsStream)`) with append-style zero-copy reads, head-offset buffer compaction and `io.WriteAll` writes.
  - TLS 1.3 (`tlsEnabled = true`) verifies the server certificate chain and hostname by default; handshake or verification failures are rejected and never downgrade to plaintext. Supports custom `rootCaPem` and `serverName`.
  - IPv4 and IPv6 (`::1`) loopback support.
- **Pure Lin Ecosystem / 纯 Lin 生态**
  - Pure Lin only (`std.net` + pure-Lin `lin-community/tls`); full offline test suite including in-process local TCP and TLS 1.3 mock MQTT brokers.

---

## Installation / 安装

Add `lin-community/mqtt` to your `lin.toml` / 在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/mqtt" = "^0.1.2"
```

Then fetch and build / 拉取并构建：

```bash
lin fetch
lin build
```

---

## Quick Start / 快速开始

### Basic Client Usage / 基础客户端用法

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

### MQTT 5.0, Auth & Last Will / MQTT 5.0、鉴权与遗嘱消息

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

### TLS 1.3 (`mqtts`) / TLS 1.3 加密连接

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

### Standalone Streaming Codec / 独立流式编解码器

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

---

## Development / 开发与测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License / 许可证

[Apache-2.0](LICENSE)
