# @oberon/mqtt

An MQTT 3.1.1 client for QoS 0 and 1. Every call has a deadline, and a QoS 1 message is
kept until the server has acknowledged it, also over a broken connection.

It has **never run against a real broker**, because none was at hand. It was tested against
a scripted server and a strict broker, both written for the tests. See [What was checked](#what-was-checked).

```oberon
MODULE Main;
(* A thermometer and its display in one program. It wants an MQTT server on this
   machine, and says so if there is none. *)
IMPORT MQTT, C := IO.Console, IO;

PROCEDURE Show(VAR c: MQTT.Client): INTEGER;
VAR m: MQTT.Message; text: STRING; status: INTEGER;
BEGIN
  status := MQTT.Receive(c, 1000, m);
  WHILE status = MQTT.Ok DO
    IF MQTT.AsText(m, text) # MQTT.Ok THEN text := "(not text)" END;
    IF MQTT.Matches("demo/+/temperature", m.topic) THEN
      ASSERT(C.PrintLine(m.topic + " is " + text + " degrees") = IO.Ok)
    ELSE ASSERT(C.PrintLine(m.topic + ": " + text) = IO.Ok)
    END;
    (* Receiving the next one acknowledges this one. *)
    status := MQTT.Receive(c, 1000, m)
  END
RETURN status
END Show;

PROCEDURE main(): INTEGER;
VAR c: MQTT.Client; status, granted: INTEGER;
BEGIN
  DEFER MQTT.Close(c);
  status := MQTT.Connect(c, "127.0.0.1", 1883, "oberon-demo");   (* without TLS *)
  IF status = MQTT.Ok THEN status := MQTT.Subscribe(c, "demo/#", MQTT.AtLeastOnce, granted) END;
  IF status = MQTT.Ok THEN status := MQTT.Publish(c, "demo/kitchen/temperature", "21.5", MQTT.AtLeastOnce) END;
  IF status = MQTT.Ok THEN status := MQTT.Publish(c, "demo/door", "open", MQTT.AtMostOnce) END;
  IF status = MQTT.Ok THEN status := Show(c) END;
  IF status # MQTT.NoMessage THEN ASSERT(C.PrintLine(MQTT.Describe(status)) = IO.Ok) END;
  RETURN 0
END main;
END Main.
```

A program that only publishes needs three calls: `Connect`, `Publish` and `Close`. Messages
are plain values: copy them, keep them, never close them. A client is closed with `Close`.

Without `options.tls` nothing is encrypted, which is right for a server on this machine. For any other see [TLS](#tls).

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/mqtt 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

On Linux add `--crt -l c` to `oberon build`, since the random numbers come from the C library there. macOS needs no such flag.

## Connecting

```oberon
PROCEDURE Connect*(VAR c: Client; address: STRING; port: INTEGER; clientId: STRING): INTEGER;
PROCEDURE ConnectWith*(VAR c: Client; address: STRING; port: INTEGER; options: Options): INTEGER;
PROCEDURE Defaults*(VAR options: Options);
PROCEDURE Close*(VAR c: Client);
PROCEDURE Connected*(c: Client): BOOLEAN;
```

`address` is a numeric IPv4 or IPv6 address or a host name, see [Host names](#host-names).
Copies of a Client are the same connection, and once it is closed
all of them give `Closed`. Two connections with the same client id cannot live at the same
time: the server ends the older one.

`Close` says goodbye, so that the server does not publish the will, and waits until the
server has closed too, but not over the timeout. It does nothing to a client that is not
connected, so `DEFER MQTT.Close(c)` can come first.

| Option | Default | Meaning |
|---|---:|---|
| clientId | empty | The name of this client. If empty, the server makes one up |
| cleanSession | TRUE | FALSE: the server keeps subscriptions and QoS 1 messages while the client is away. Needs a client id |
| keepAliveSeconds | 60 | See [Keep-alive](#keep-alive). 0 for none, 65535 at most |
| timeoutMillis | 5000 | For each call. Looking up the name, connecting and logging in share one. A longer message goes on as long as leastRate of it leaves in each such time |
| leastRate | 1024 | Bytes a second, on average over the time above |
| longestMillis | Unlimited | The call ends after this long, whatever moves. Connecting and logging in too |
| nameServers | empty | Numeric addresses with spaces between, for looking up names. Empty: those of the system |
| user, password | empty | No login if both are empty. No password without a user |
| tls | FALSE | Speak through TLS 1.3, see [TLS](#tls) |
| roots | those of the system | With tls: whom to trust, for a server with a certificate of your own. Load the file straight into it, see [TLS](#tls) |
| allowPlainPassword | FALSE | Allow a password to leave this machine unencrypted |
| will | none | A message that the server publishes if this client vanishes. None if its topic is empty |
| maxPacketBytes | 67108864 | One message with its topic, sent or received. 268435455 at most |
| maxWaiting | 10000 | Messages that have arrived and were not yet received |
| maxWaitingBytes | 67108864 | Their size. At least maxPacketBytes |
| maxKept | 1000 | QoS 1 messages without an acknowledgement |

The reason for each number is in [LIMITS.md](LIMITS.md).

**Passwords.** Without `tls` anyone on the way can read and change what is sent.
Unless `tls` or `allowPlainPassword` is set, a password for an address other than 127.0.0.0/8 or ::1
gives `PlainText` before anything is sent. A will or a message is not checked for secrets.
Passwords are not wiped from memory.

**A large message on a slow line** may take its time. Only bytes that a size limit counts can
extend a call: those of the message that it sends. So a server that falls silent is noticed after
less than twice `timeoutMillis`. The longest call follows from `maxPacketBytes` divided by
`leastRate`: with the defaults, 18 hours. `Reconnect` may send `maxKept` messages, so it can take
that much longer. **You must be back within 5 s? `options.longestMillis := 5000`**. Connecting, TLS
and the login are never extended. `Receive` ends after its own `waitMillis`, whatever moves.

After a large message has gone out over a slow line, its last bytes, up to 4 MB on Linux, still
wait in the system, and nothing moves that the client could count. The same holds while a large
message arrives before the acknowledgement. Choose a larger `timeoutMillis` for that.

## TLS

```text
options.tls := TRUE; options.user := "gauge"; options.password := password;
status := MQTT.ConnectWith(c, "mqtt.example.org", 8883, options);
```

Nothing is sent before the server has shown a valid certificate for the name or the numeric address that you gave. If it
cannot, the status is `NotSecure`, and `Explain(c, status)` says why:

```text
The connection to the server could not be protected. The certificate for 127.0.0.1 is not valid for localhost.
```

**A server with a certificate of your own:** load the file of your authority straight into `options.roots`.

```text
status := Certificates.LoadFile("/etc/app/root.pem", options.roots, errorAt);
```

`Certificates` belongs to `@oberon/tls`, which your program must then name itself: run `gritpack add @oberon/tls 1.0.0` and write
`IMPORT MQTT, Certificates := TLS.Certificates;`. Without that line of Gritpack the compiler does not find the module.

If the file is missing or damaged, nobody is trusted, and never the system's authorities in place of yours.
Connecting then gives `NotSecure` before anything is tried, and `Explain` says why, also if your program did not look at `status`. Do not load into another variable and
copy it only after success: then the system's stay. `roots` alone does not switch TLS on: without `options.tls := TRUE` the connection is plain,
and the file is not mentioned.

A server that speaks only TLS 1.2,
or that wants a certificate from its clients, cannot be used. Whether a certificate was revoked is not checked. The README
of `@oberon/tls` says more.

## Host names

A name is looked up with `@oberon/dns`: first in `/etc/hosts`, then at the name servers of the
system. If `nameServers` is set, such as to `"192.0.2.53 [2001:db8::53]:53"`, only those are
asked. Numeric addresses and `localhost` never ask a name server. `localhost` means 127.0.0.1
and then ::1.

- The addresses are tried in turn, IPv4 first, until one takes the connection. After that no
  other is tried, whatever the server then says, so no password goes to two servers.
- The lookup, all attempts and the login share the one deadline. The lookup gets at most half
  of it, and 10 seconds at most. An address that does not answer gets an equal share of what is
  left, but at least half a second. A name server that is silent about IPv6 costs a quarter of
  a second. A failed lookup is `NoHost`, no connection is `CannotOpen`, and `Timeout`, `Denied`
  or `Lost` come from the login.
- Without `tls` the rule for passwords follows each address, not the name. With a password that may not leave
  this machine, only the loopback addresses of a name are tried. `PlainText` means that it has
  none.
- `Reconnect` looks the name up again, so it may reach another server, by the same rules.
- Plain DNS can be forged. Only with `tls` a name is a proof of who answers.

## Publishing

```oberon
PROCEDURE Publish*(VAR c: Client; topic, text: STRING; qos: INTEGER): INTEGER;
PROCEDURE PublishBytes*(VAR c: Client; topic: STRING; payload: BYTES; qos: INTEGER): INTEGER;
PROCEDURE PublishRetained*(VAR c: Client; topic, text: STRING; qos: INTEGER): INTEGER;
PROCEDURE Send*(VAR c: Client; m: Message): INTEGER;
```

- `AtMostOnce` is QoS 0. Ok means that the message was handed to the system. It is lost if
  the connection breaks before it arrives.
- `AtLeastOnce` is QoS 1. Ok means that the server has acknowledged the message.
- A retained message is also given to everyone who subscribes later. An empty text removes it.
- `Send` publishes a `Message` with its topic, payload, qos and retain.

**When QoS 1 fails.** If the connection is over, the message is kept, and `Reconnect` sends
it. Do not publish it again. So `Timeout` means: not known whether it arrived, it is kept and
sent again. This holds for `Lost`, `Timeout` and every other failure after
which `Connected` is FALSE, also if there was no connection to begin with. Not taken, and so
not kept, is a message that is refused for itself: a bad topic or QoS, one over
maxPacketBytes, or `NoSpace`. `Unacknowledged` tells how many are kept.

Kept messages are in memory only: `Close`, `Connect` and the end of the program drop them.
If a server hangs up on one of them every time, `Connect` on the same variable is the way out.

```oberon
PROCEDURE Unacknowledged*(c: Client): INTEGER;   (* kept *)
PROCEDURE Uncertain*(c: Client): INTEGER;        (* of those, how many may have arrived already *)
```

## Receiving

```oberon
PROCEDURE Subscribe*(VAR c: Client; filter: STRING; qos: INTEGER; VAR granted: INTEGER): INTEGER;
PROCEDURE Unsubscribe*(VAR c: Client; filter: STRING): INTEGER;
PROCEDURE Receive*(VAR c: Client; waitMillis: INTEGER; VAR m: Message): INTEGER;
PROCEDURE Acknowledge*(VAR c: Client): INTEGER;
PROCEDURE AsText*(m: Message; VAR text: STRING): INTEGER;
PROCEDURE Matches*(filter, topic: STRING): BOOLEAN;
```

`Receive` gives the next message, or `NoMessage` if none came in that time. 0 does not wait.

**Calling Receive again says that the message before is dealt with.** Only then is a QoS 1
message acknowledged. If the program stops earlier, or the connection breaks, the server
sends the message again, provided that `cleanSession` is FALSE. So with such a session no
message is lost, but one can come twice. `repeated` is TRUE if it may be a second time.
`Close` does not acknowledge the last message. A program that stops after one message, or
does something long before the next, calls `Acknowledge`.

`granted` is the QoS that the server chose, never more than was asked for. `Denied` means
that it refused this filter, and the connection goes on.

Messages that arrive while another call waits for its answer are kept until they are
received. A program with subscriptions must therefore call Receive now and then: if more
wait than the limits allow, the connection ends with `TooLarge`.

`Matches` tells which subscription a message belongs to. `+` stands for one level, also an
empty one. `#` at the end stands for any number of levels, also none. Neither matches a
first level that starts with `$`. It is FALSE if the filter or the topic is not valid.

## Keep-alive

The server ends a connection on which it hears nothing for one and a half times
`keepAliveSeconds`. Every call sends a ping when half that time has passed since something
was sent, also while it waits. If nothing arrives for `timeoutMillis` after a ping has left, the call
gives `Timeout`.

**Nothing happens between calls.** A program that does not call for longer than that loses
its connection. The server then publishes the will, and the next call gives `Lost`. During
long work call this now and then, at least every `keepAliveSeconds`. It does not wait, and
it does not receive or acknowledge anything.

```oberon
PROCEDURE KeepAlive*(VAR c: Client): INTEGER;
```

## When a connection breaks

After `Timeout`, `Lost`, `Corrupt` or `Unsupported` from the server, or `TooLarge` for what it
sent, the connection is over. `Connected` is FALSE. Receive still gives the messages that
had arrived, and then `Lost`. Other calls give `Lost`.

```oberon
PROCEDURE Reconnect*(VAR c: Client): INTEGER;
PROCEDURE SessionPresent*(c: Client): BOOLEAN;
```

`Reconnect` tries once to connect with the same options, without waiting before it. Then it
sends all kept messages and waits until they are acknowledged. For that a new `timeoutMillis` begins. If it
fails, whatever was not acknowledged stays kept, and it can be called again. How long to
wait between two attempts is up to the program.

If `SessionPresent` is FALSE, the server has no subscriptions of this client, and the program
subscribes again:

```oberon
status := MQTT.Reconnect(c);
IF (status = MQTT.Ok) & ~MQTT.SessionPresent(c) THEN
  status := MQTT.Subscribe(c, "demo/#", MQTT.AtLeastOnce, granted)
END
```

Messages that may have arrived before are sent with the DUP mark and their old identifier.
After a clean session they are sent as new messages, because the standard forbids to use
anything of such a session again. Either way a subscriber can get them twice.

## Statuses

`Describe(status)` is a plain sentence. `Explain(c, status)` adds why TLS failed. MQTT 3.1.1 has no words of the server, only numbers, so apart from the names in its certificate
nothing that a server repeats, such as a password, can come into these texts. On anything but `Ok`, variables passed for results
keep their values.

| Status | Meaning |
|---|---|
| Ok | It worked. Its value is 0 |
| NoMessage | None arrived in this time. The connection is fine |
| Denied | The server refused the login or the subscription |
| BadClientId, Unavailable | The server refused the connection for this reason |
| NotText | The payload is not UTF-8 |
| Syntax | Not a valid topic, filter, client id or user |
| InvalidRange | An option or a number that makes no sense |
| TooLarge | A message over its limit, which was not sent, or one from the server, or too many waiting |
| NoSpace | maxKept messages are kept already. This one was not taken |
| Unsupported | QoS 2, asked for or sent by the server, or a server that refuses MQTT 3.1.1 |
| InvalidAddress | Neither a numeric address nor a host name, or no valid port |
| NoHost | The name could not be looked up. Nothing was connected |
| PlainText | A password would cross the network unencrypted |
| CannotOpen | No address took the connection, or not in time, or the system could not try, for example without a free port or with too many open files |
| Timeout | No answer before the deadline |
| Lost | The connection broke, now or earlier |
| Corrupt | The server sent something that it may not send |
| Closed | Never connected, or closed |
| Busy | The variable already holds a connection |
| NotSecure | TLS failed, and nothing was sent through it. Explain says why |
| NoMemory | The system refused memory, or has no room for one more connection |

When memory runs out while a value is copied, the program traps, as for any STRING or
BYTES in Oberon.

## Not supported

QoS 2, MQTT 5 and 3.1, TLS 1.2, WebSocket, several filters in one call, and more
than one QoS 1 message on its way at a time: each `Publish` waits for its acknowledgement.
Kept messages are not written to disk.

## The packets alone

`MQTT.Packet` reads and writes packets in arrays of the caller. It needs no heap and does no
input or output, so it works over any stream.

```oberon
PROCEDURE Next*(VAR r: Reader; src: ARRAY OF BYTE; VAR rest: Bytes.Range; VAR event: Event): INTEGER;
PROCEDURE Topic*(r: Reader; VAR dst: ARRAY OF BYTE; VAR count: INTEGER): INTEGER;
PROCEDURE Finish*(r: Reader): INTEGER;
PROCEDURE Position*(r: Reader): INTEGER;
PROCEDURE SetLimit*(VAR r: Reader; max: INTEGER): INTEGER;
PROCEDURE Reset*(VAR r: Reader);

PROCEDURE Connect*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER; src: ARRAY OF BYTE; login: Login): INTEGER;
PROCEDURE BeginPublish*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER; src: ARRAY OF BYTE; head: Head): INTEGER;
PROCEDURE Subscribe*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER; src: ARRAY OF BYTE; head: Head): INTEGER;
PROCEDURE Unsubscribe*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER; src: ARRAY OF BYTE; head: Head): INTEGER;
PROCEDURE Acknowledge*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER; id: INTEGER): INTEGER;
PROCEDURE Ping*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER): INTEGER;
PROCEDURE Disconnect*(VAR dst: ARRAY OF BYTE; VAR used: INTEGER): INTEGER;
```

```oberon
rest.start := 0; rest.count := received;
REPEAT
  status := Packet.Next(reader, buffer, rest, event);
  IF status = Packet.Ok THEN Use(buffer, event) END
UNTIL status # Packet.Ok
```

`NeedMore` means that everything was used: read more and call again. `first` marks the event
that begins a packet, and `last` the one that ends it. The payload of a message comes after
its first event, in pieces that lie in `src`. Any other status is final until Reset, and
Position is then the offset of the byte where the fault was noticed: `Corrupt`, `TooLarge`,
or `Unsupported` for QoS 2. Finish gives `Truncated` if the input ended inside a packet. A
Reader holds one topic and so takes 64 KiB.

The writer calls append to the first `used` bytes, or change nothing and say why. Texts lie
in `src`, and ranges name them. After `BeginPublish` the caller sends the payload itself.
`BeginConnect` and `Field` write a CONNECT whose texts are not in one array. `ValidText`,
`ValidTopic`, `ValidFilter` and `Matches` check names.

A length written with more bytes than needed is accepted, because the standard does not
forbid it. All other deviations end the connection.

## What was checked

On macOS arm64 and Linux x86-64 with Oberon 1.2.0 and 1.3.1, in debug and optimized builds, the packets also without a
heap:

- More than 1500 inputs, valid, damaged and at their limits, gave the same packets, status
  and offset as `tests/packets/src/Oracle.ob`, a second reader that shares no code. Each was cut
  in two at every byte and also read one byte at a time. 136 written packets were the same bytes,
  and 1000 pairs of filter and topic gave the same answer. 60000 inputs of noise did not trap.
- A scripted server on 127.0.0.1, a second process written in Oberon, answered slowly, in
  pieces, wrongly, too much, or not at all, and closed at every byte of its answers. 60
  damaged conversations ended with a status that said so.
- In place of `Net.TCP`, a stand-in that sends without a pause and takes everything at once: deadlines and `longestMillis` held.
  Another one held only 65,536 bytes: messages of 200,000 bytes passed each other, what never left whole was reported so, and one
  that it took slowly, longer than `timeoutMillis`, went through. A clock of the test counted that time.
- `tests/src/Broker.ob`, a strict broker that keeps sessions, retained messages and wills, hung up
  more than 50 times at random moments during 1500 QoS 1 messages. All arrived, their first
  arrivals in order, and the broker found no fault in what the client sent.
  The author of the client wrote the broker too, from the text of the standard.
- A scripted name server gave several addresses, dead ones first, loopback and others mixed, or
  no answer. 127.0.0.2 stood for an address that hangs.
- On Linux alone, a real connection that took no more: the time ran out, the server hung up or acknowledged what it had not got, or both
  sides sent at once. A server that read megabytes slowly got all of them.
- Through `openssl s_server` a login, a message of 2,400,000 bytes and acknowledgements went both ways. With an unknown
  certificate, or one for another name, the server heard nothing.

Not checked: a real broker, other systems, a network between two machines, a real
name server, and a system without memory.

[examples/thermometer](examples/thermometer/src/Main.ob) is the program at the top, but it takes the address of the server
as its argument and asks for one if there is none:

```sh
oberon build --member examples/thermometer -o build/thermometer
build/thermometer 127.0.0.1
```

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-mqtt.git
cd oberon-mqtt
gritpack sync
oberon run --member tests
oberon run --member tests/packets
```

Exit status 0 means that every test that was tried passed. A failure names the line that failed. `tests` and `tests/tls` can also end
with 3: then the system holds more bytes that nobody reads than the test may send. `tests` has tested nothing then, and `tests/tls` all but that. On macOS it leaves out what needs megabytes
that nobody reads. It says `LEFT OUT` then, and `tests/endless` checks the same with a stand-in.

On Linux build each program first, for example
`oberon build --member tests --crt -l c -o build/client`, and then run it.

The test over TLS needs OpenSSL 3 or later. The `openssl` of macOS is LibreSSL and will not do. The script looks in your `PATH` and where
Homebrew puts it, and `OPENSSL=/path/to/openssl` before `sh` names another one:

```sh
oberon build --member tests/tls -o build/tls
sh tests/tls/judge.sh "$PWD/build/tls" "$(mktemp -d)"
```

`tests/endless` needs stand-ins for `Net.TCP` and `Time`, which take the place of files of the standard library. This script puts them there in a copy
of the workspace, and builds and runs the test. On Linux add `--crt -l c` behind it:

```sh
sh tests/endless/run.sh
```
