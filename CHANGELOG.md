# Changelog

## 1.0.0

The first release.

- An MQTT 3.1.1 client for QoS 0 and 1 with deadlines, kept messages and sessions.
- A large message on a slow line has time: a call goes on as long as `leastRate` leaves. `longestMillis` is a hard end, if you need one.
- Host names are looked up with `@oberon/dns`, and their addresses are tried in turn.
- TLS 1.3 with the option `tls`, to a server that proves its name. Your own authority or those of the system: if yours cannot be loaded, nobody
  is trusted, and never the system's in its place.
- `MQTT.Packet` reads and writes packets without a heap and without a connection.
- Thousands of messages can wait or be kept. Each costs the same as the one before.
