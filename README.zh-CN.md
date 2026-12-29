# mqtt

[English](README.md) | 简体中文

基于 `std.net` 与 `lin-community/tls`（`>=0.5.0`）的纯 [Lin](https://github.com/linlang-dev/lin) MQTT 3.1.1 与 MQTT 5.0 协议编解码及 TCP/TLS 1.3 客户端库。要求 Lin `>=0.22.0`。

## 特性

- **解耦的协议编解码层**
  - 无需 `std.net`，可运行于全部 Lin 编译目标。
  - 支持全部核心控制报文：`CONNECT`、`CONNACK`、`PUBLISH`、`PUBACK`、`SUBSCRIBE`、`SUBACK`、`UNSUBSCRIBE`、`UNSUBACK`、`PINGREQ`、`PINGRESP`、`DISCONNECT`。
  - 完整实现可变字节整数（剩余长度，1–4 字节，`0..=268435455`）、UTF-8 字符串、二进制载荷以及 MQTT 5.0 类型化 `Property` 编解码。
  - `PUBLISH`、`PINGREQ`、`PINGRESP` 编码采用单缓冲快速路径。
  - 流式缓冲解码器 `Decoder`（`Feed` / `FeedString` / `DecodeNext`），支持可配置 `maxPacketSize` 与严格畸形帧校验。
- **支持 MQTT 3.1.1 与基础 MQTT 5.0**
  - 支持 Clean Session / Clean Start、Keep Alive、遗嘱消息（`WillMessage`）、用户名/密码鉴权以及 MQTT 5.0 属性与原因码。
  - 支持 QoS 0（`AtMostOnce`）与 QoS 1（`AtLeastOnce`），自动分配报文标识符（`1..=65535`）并处理 `PUBACK`。
- **基于 `std.net` 的 TCP 与 TLS 1.3 客户端**
  - 提供 `Connect`、`ConnectWithOptions`、`FromStream`、`FromTransport`、`Publish`、`PublishString`、`PublishWithProperties`、`Subscribe`、`SubscribeMany`、`Unsubscribe`、`UnsubscribeMany`、`Ping`、`ReadPacket`、`NextMessage`、`Disconnect`、`Close`。
  - 等待 `PUBACK` / `SUBACK` / `UNSUBACK` / `PINGRESP` 期间自动排队交错到达的报文。
  - 统一 `Transport`（`Plain(net.TcpStream)` / `Tls(tls.TlsStream)`），采用追加式零拷贝读取、头偏移缓冲压缩与 `io.WriteAll` 写入。
  - TLS 1.3（`tlsEnabled = true`）默认校验服务端证书链与主机名；握手或校验失败直接拒绝，绝不降级明文。支持自定义 `rootCaPem` 与 `serverName`。
  - 支持 IPv4 与 IPv6（`::1`）回环地址。
- **纯 Lin 生态**
  - 纯 Lin 实现（`std.net` + 纯 Lin `lin-community/tls >=0.5.0` + `lin-community/smart-socket ^0.2.3`），自带包含进程内 TCP 与 TLS 1.3 模拟 MQTT Broker 的完整离线测试套件。
- **`smart-socket ^0.2.3` 高性能传输适配器**（`src/smart_transport.lin`，`@file:When(BuildTarget.HAS_NET)`）
  - `MqttProtocol(protocol, maxPacketSize)` 实现 `smart_socket.Protocol[Packet]`，支持 `ReadBuffer` 零拷贝可变字节整数探测、2 字节 `PINGREQ`/`PINGRESP` 快速路径与超限包提前拦截。
  - 提供基于 `SharedBytes` 的零拷贝报文/批量发布与多会话扇出广播（`EncodeMqttPacketShared`、`EncodeMqttPublishShared`、`EncodeMqttBatchShared`、`WriteMqttShared`、`BroadcastMqttShared`）。
  - 内置空闲 `PINGREQ` 心跳插件（`MqttHeartbeatPlugin`）、有界背压配置（`SmartTransportOptions`）、TLS 1.3 `CustomTransport` 钩子（`WrapTlsCustomTransport`、`WithMqttTlsServer`）及 `SmartMqttServer` / `SmartMqttClient`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/mqtt" = "0.1.6"
```

## 基准测试（`0.1.5` → `0.1.6`，Apple M6 `aarch64-macos`，`Lin 0.22.0-rc.1`）

测试命令：`lin bench . --samples 5 --time 200ms`：

| 基准项 | `0.1.5` 基线 | `0.1.6` | 吞吐（`0.1.6`） | 分配（`0.1.6`） | 加速比 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecodePublishSpan1KB` 对比 `BenchDecodePublish1KB` | 938.0 ns（4 allocs） | **85.3 ns** | **11.43 GB/s** | **0 B / 0** | **11.00×** |
| `BenchEncodePublishInto1KB` 对比 `BenchEncodePublish1KB` | 555.6 ns（2 allocs） | **227.8 ns** | **4.28 GB/s** | **0 B / 0** | **2.44×** |
| `readbuffer_decode`（`MqttProtocol` 零拷贝） | 1.1 us（6 allocs） | **819.2 ns** | **62.9 MB/s** | 144 B / 4 | **1.34×** |
| `BenchDecodePacketSlice1KB` | 938.0 ns | **756.2 ns** | **1.29 GB/s** | 1.1 KB / 4 | **1.24×** |
| `BenchDecodePublish1KB`（`Decoder`） | 938.0 ns | **870.4 ns** | **1.12 GB/s** | 1.1 KB / 4 | **1.08×** |
| `BenchTransportPlainRoundTrip1KB` | 19.3 us | **19.4 us** | **100.5 MB/s** | **0 B / 0** | — |

拉取并构建：

```bash
lin fetch
lin build
```

## 快速开始

### 基础客户端用法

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

### MQTT 5.0、鉴权与遗嘱消息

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

### TLS 1.3（`mqtts`）

```lin
import mqtt

pub fun ConnectTls(caPem: String) -> mqtt.Client ! mqtt.MqttError {
	var opts = mqtt.Options.Default()
	opts.host = "broker.example.com"
	opts.port = 8883
	opts.clientId = "lin-tls-client"
	opts.tlsEnabled = true
	opts.serverName = "broker.example.com" // 可选；默认使用 opts.host
	opts.rootCaPem = caPem // 可选自定义 CA 证书包；为空时使用系统根证书
	opts.readTimeoutMs = 10000
	opts.writeTimeoutMs = 10000
	mqtt.Client.ConnectWithOptions(opts)
}
```

### 独立流式编解码器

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

## 开发与测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
