# What remains

- Run the client against real brokers, such as Mosquitto, EMQX
  and HiveMQ. `Basics` and `Lives` in `tests/src/Storm.ob` say what to try first.
- Client certificates for TLS, which `@oberon/tls` does not have yet.
- Try host names with a real name server.
- Test a system that has no event handle left. A refusal to watch the connection is tested, and gives the same status.
- QoS 2, if someone needs it. Until then it is `Unsupported`.
- Several QoS 1 messages on their way at once, for slow networks. `Reconnect` already sends
  all kept messages together.
- Not planned for this version: MQTT 5, WebSocket, messages kept on disk, an asynchronous client.
