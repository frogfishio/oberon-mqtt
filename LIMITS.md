# Limits

What a program meets is in the README under "Connecting". This page gives the reason for each number that stands in the code.

## fixed-by-the-standard
- Value: 65535, 65536, 1024, 268435455, 65544, 128, 8, 4, 3, 2
- Why: MQTT 3.1.1 writes the length of a text, a packet identifier and the keep-alive in two bytes, so they end at 65,535, and there are 65,536 identifiers, kept as 1,024 sets of 64. The length of a packet has four bytes of seven bits, 268,435,455 at most, and 128 is the mark that another byte follows. The head of a PUBLISH, SUBSCRIBE or UNSUBSCRIBE is a text with at most nine bytes around it, 65,544. A PUBACK has 4 bytes, a PINGREQ and a DISCONNECT have 2, and a SUBACK has at least 3 after its head. In the first byte of a PUBLISH, 8 marks a repeated message. QoS ends at 2. A port has 16 bits.
- At the limit: a longer text gives `Syntax`, a larger packet `TooLarge` or `InvalidRange`, a wrong port `InvalidAddress`, a wrong keep-alive or QoS `InvalidRange`, and QoS 2 `Unsupported`. A server that breaks these rules gives `Corrupt`.

## sums-of-options
- Value: 2147483647
- Why: the options that count messages and bytes end here, so that all sums of them fit a number.
- At the limit: a larger option gives `InvalidRange`.

## usual-sizes
- Value: 10000, 67108864, 1000
- Why: these are only the usual options. 64 MiB for one message and for all that wait are far more than devices send, and stop a server before it fills the memory of a program that does not receive. 10,000 waiting messages and 1,000 kept ones are some minutes of a busy topic.
- At the limit: too many waiting messages end the connection with `TooLarge`, because the server cannot be told to wait. One kept message too many is not taken and gives `NoSpace`. Set `maxPacketBytes`, `maxWaiting`, `maxWaitingBytes` and `maxKept` as you need them.

## usual-times
- Value: 5000, 1024, 67108864, 1000
- Why: these are only the usual options. A server near by answers in milliseconds, so five seconds without an answer mean that something is wrong. 1,024 bytes a second is slower than most lines in use and stops a server that takes a byte now and then. The factor 1,000 turns seconds into milliseconds. 64 MiB for one message is explained under usual-sizes.
- At the limit: `Timeout`. Set `timeoutMillis`, `leastRate` and `longestMillis` as you need them.

## sum-in-a-number
- Value: 1000000000
- Why: `leastRate` times `timeoutMillis` must fit a number. A gigabyte a second is faster than this client.
- At the limit: a larger `leastRate` gives `InvalidRange`.

## messages-in-memory
- Value: 64, 1024, 240, 65536
- Why: a message that waits or is kept lies in blocks of 240 bytes, so a short one takes about 400 bytes with its record. Records and blocks are made 64 at a time and used again: as separate values of their own size, 4,000 messages took the heap of Oberon 1.2.0 half a minute. Up to 1,024 of both stay until the client is closed, about 400 KB. A message of more than 64 KiB is kept as it is, since there cannot be many of those.
- At the limit: there is none to meet. More records and blocks are given back at once.

## short-pieces
- Value: 32
- Why: the start of a CONNECT without its texts has at most 15 bytes.
- At the limit: there is none to meet.

## pieces
- Value: 16384
- Why: bytes are read in pieces of 16 KiB, as much as one record of TLS can hold.
- At the limit: the next piece follows.
