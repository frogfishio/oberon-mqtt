# MQTT · bounded client state across reconnects

Phase 7 · @oberon/mqtt is reserved. Begin with a transport-independent MQTT 3.1.1 client, QoS 0 and 1. Keep MQTT 5 properties and QoS 2 behind an explicit Unsupported result until separately designed. Use stdlib Binary, Text.UTF8, Time and IO.Buffered. The host application supplies an authenticated transport for production and drives monotonic ticks.

## Proposed client

```oberon
IMPORT M := MQTT;
VAR c: M.Client; payload: ARRAY 2 OF BYTE; id, rc: INTEGER;
BEGIN
  ASSERT(M.Open(c, "sensor-1", 4096, 4) = M.Ok);
  (* After accepted CONNACK. *)
  payload[0] := 0; payload[1] := 42;
  rc := M.Publish(c, "lab/temp", payload, 0, 2, M.AtLeastOnce, id)
```

```oberon
PROCEDURE Open*(VAR c: Client; clientID: STRING; packetLimit, inflight: INTEGER): INTEGER;
PROCEDURE Publish*(VAR c: Client; topic: STRING; src: ARRAY OF BYTE;
                   start, count, qos: INTEGER; VAR id: INTEGER): INTEGER;
PROCEDURE Feed*(VAR c: Client; src: ARRAY OF BYTE; start, count: INTEGER;
                VAR consumed: INTEGER): INTEGER;
PROCEDURE Pull*(VAR c: Client; VAR dst: ARRAY OF BYTE; start, count: INTEGER;
                VAR written: INTEGER): INTEGER;
PROCEDURE Tick*(VAR c: Client; now: INTEGER): INTEGER;
```

Declare compile-time maxima for packet bytes and outstanding packet count. Reserve a bounded replay slot before accepting QoS 1 input and copy the topic and bytes. Full leaves the ID and queue unchanged. A queued QoS 0 message still needs bounded storage until sent. Never retain caller references. Maintain separate inbound and outbound identifiers and a reserved control-output slot.

## Delivery and checks

- [ ] Parse fixed headers and the one-to-four-byte Remaining Length before allocation. Check 127 as 7F, 128 as 80 01, and reject four continuation bytes. Validate flags by packet type and reject packet lengths above the configured cap. Feed byte by byte and return NeedInput with the exact committed count.
- [ ] Implement CONNECT, CONNACK, PUBLISH, PUBACK, PINGREQ, PINGRESP and DISCONNECT, then SUBSCRIBE and SUBACK. Reject NUL and invalid UTF-8 in topic names and wildcard publish targets. Allow arbitrary binary payloads. Test back-to-back packets with one-byte output windows.
- [ ] Allocate nonzero packet IDs without reuse while live. With capacity one, reject a second QoS 1 publish until PUBACK. Drop the transport after writing the first publish. Resume an existing session with the same ID and DUP set. Require an explicit policy after session loss. Report possible duplicates to applications. Never promise exactly-once delivery for QoS 1.
- [ ] Inject monotonic time to exercise keepalive, ping timeout and bounded reconnect backoff. Reset only on confirmed session state. A missing reply produces Timeout, invalid packet syntax ProtocolError, and unrecoverable session loss SessionLost. No real broker or wall-clock sleep is needed for deterministic tests.

## 078 · mqtt · telemetry subscriber

Reconnect a subscriber and verify delivery behaviour.

After SUBACK for a/b, interrupt delivery before PUBACK and resume a persistent session. Allow redelivery with DUP and report possible duplicates. On session loss require an explicit resubscribe decision. Catch accepting a stale SUBACK as a new subscription. Use a scripted broker first and checked loopback before claiming platform support.

**Oberon Patterns.** Assess checked identity with this consumer. Use caller-selected limits for growth and separate portable fixture checks from provider and platform checks.
