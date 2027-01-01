---
slug: 45
title: 45/ZWS
name: ZeroMQ WebSocket Protocol 2.0
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

The ZeroMQ WebSocket 2.0 (ZWS2.0) protocol is a mapping for ZeroMQ over WebSocket.

## Preamble

Copyright (c) 2020 Doron Somech

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

This Specification is a [free and open standard](http://www.digistan.org/open-standard:definition) and is governed by the Digital Standards Organization's [Consensus-Oriented Specification System](http://www.digistan.org/spec:1/COSS).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Goals

The ZeroMQ WebSocket Protocol (ZWS) is a transport layer protocol for exchanging messages between two peers over [WebSocket](http://tools.ietf.org/html/rfc6455).
This document describes ZWS/2.0.

## Implementation

ZWS connection is starting after successful WebSockets handshake between the client and the server.
ZWS message are binary websocket messages (the message opcode must be binary).

### Handshake

WebSocket connection initiation and handshake between the client and the server is defined in [rfc6455](http://tools.ietf.org/html/rfc6455).
ZWS handshake request MUST include at least one protocol as part of `Sec-WebSocket-Protocol`.
ZWS define the following protocols:
* ZWS2.0 - No mechanism.
* ZWS2.0+NULL - See [Null mechanism](https://rfc.zeromq.org/spec:23/ZMTP/#the-null-security-mechanism)
* ZWS2.0+PLAIN - See [Plain mechanism](https://rfc.zeromq.org/spec:24/ZMTP-PLAIN/)
* ZWS2.0+CURVE - See [Curve mechanism](https://rfc.zeromq.org/spec:25/ZMTP-CURVE/)
* ZWS2.0+CURVE2 - See [Curve2 mechanism](https://rfc.zeromq.org/spec:56/ZMTP-CURVE2/)
* ZWS2.0+BEARER - not yet implemented

Earlier versions of this document used the names "ZWS2.0/NULL" and "ZWS2.0/PLAIN", and libzmq also used "ZWS2.0/CURVE". RFC 6455 does not allow the character "/" in these names, and web browsers refuse them. They are now legacy names for the same mechanisms:

* A server SHOULD accept both names of each mechanism that it supports, and SHALL respond with the name that the client sent.
* A client MAY offer the legacy name after the new name, so that it can connect to older servers.
* A new mechanism SHALL NOT have a legacy name.

Host and path parts of the request MUST be as set in the user in the connect method (e.g `zmq_connect(s, "ws://server.example.com/zeromq")`).

Example Client Request:
```
GET /zeromq HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Protocol: ZWS2.0+NULL,ZWS2.0/NULL,ZWS2.0
Sec-WebSocket-Version: 13
Origin: http://example.com
```

Server must choose one of the client protocols and set `Sec-WebSocket-Protocol` to the chosen protocol as part of Websocket handshake.
If none of the protocols are supported by the server the server should closed the connection (with BAD REQUEST, WebSocket close control message or silently drop the TCP connection).

Example Server Reply:
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
Sec-WebSocket-Protocol: ZWS2.0+NULL
```

### No Mechanism

All implementations of ZWS2.0 must implement the no mechanism protocol, the reason for this protocol in addition to the NULL protocol is for zeromq ports that don't implement ZMTP3.0 and the various mechanisms.

ZWS2.0 without mechanism is similar to [ZMTP/2](https://rfc.zeromq.org/spec:15/ZMTP/), the first message of each side of the connection must be the Routing Id (Identity), the rest are regular messages.

#### Formal BNF

```
zws = *connection

connection = identity *message

identity = message-last

;   A message is one or more frames
message = *message-more message-last
message-more = %x01 message-body
message-last = %x00 message-body
message-body = *OCTET
```

### Mechanisms

ZWS define 5 mechanisms that can be used:

* NULL - as specified by [ZMTP3.0 rfc](https://rfc.zeromq.org/spec:23/ZMTP/#the-null-security-mechanism), which implements no authentication.
* PLAIN - as specified by [ZMTP-PLAIN rfc](https://rfc.zeromq.org/spec:24/ZMTP-PLAIN), which implements simple user-name and password authentication.
* CURVE - as specified by [ZMTP-CURVE rfc](https://rfc.zeromq.org/spec:25/ZMTP-CURVE), which implements authentication and encryption.
* CURVE2 - as specified by [ZMTP-CURVE2 rfc](https://rfc.zeromq.org/spec:56/ZMTP-CURVE2), which implements authentication and encryption, and is designed to resist attackers who have a quantum computer. See "Using CURVE and CURVE2" below.
* BEARER - no specification yet, which implements bearer authentication.

#### Format BNF

```
;   The protocol consists of zero or more connections
zws = *connection

;   A connection a handshake, and traffic
connection = handshake traffic

;   The handshake consists of at least one command
;   The actual grammar depends on the mechanism
handshake = 1*command

;   Traffic consists of commands and messages intermixed
traffic = *(command | message)

;   A command is a single frame
command = %x02 command-body
command-body = command-name command-data
command-name = OCTET 1*255command-name-char
command-name-char = ALPHA
command-data = *OCTET

;   A message is one or more frames
message = *message-more message-last
message-more = %x01 message-body
message-last = %x00 message-body
message-body = *OCTET
```

### Using CURVE and CURVE2

The client and the server of a CURVE or CURVE2 handshake are not always the client and the server of the WebSocket connection, since a ZeroMQ server can also connect. In this section, the *connecting peer* sends the WebSocket request, and the *accepting peer* responds to it.

#### Choosing the Mechanism

ZWS has no greeting, and thus no version number. The peers choose between CURVE and CURVE2 using the sub-protocol. As in [ZMTP 3.2](https://rfc.zeromq.org/spec:55/ZMTP/), the configured keys decide which mechanisms a peer supports:

| Configured keys | Connecting peer offers | Accepting peer selects |
|-----------------|------------------------|------------------------|
| CURVE only | CURVE | CURVE |
| CURVE and CURVE2 | CURVE2 and then CURVE | CURVE2 if this was offered, otherwise CURVE |
| CURVE2 only | CURVE2 | CURVE2 |

The following rules apply:

* A peer that supports CURVE or CURVE2 SHALL NOT offer or select the sub-protocol of any other mechanism, nor "ZWS2.0".

* An accepting peer that supports both mechanisms SHALL select "ZWS2.0+CURVE2" if this was offered, whatever the order of the offer.

* An accepting peer SHALL ignore the names that it does not know. Thus, a peer that supports both mechanisms can connect to a peer that knows only CURVE.

* If the accepting peer selects a sub-protocol that was not offered, the connecting peer SHALL close the connection.

An attacker can remove "ZWS2.0+CURVE2" from the offer, so that two peers that both support CURVE2 use CURVE. The CURVE server detects this with the property "Curve2-Supported", as in [ZMTP 3.2](https://rfc.zeromq.org/spec:55/ZMTP/):

* A CURVE client that also supports CURVE2 with ZWS, and uses CURVE, SHALL add this property with an empty value to the metadata of its INITIATE command.

* A CURVE server that also supports CURVE2 with ZWS, and uses CURVE, SHALL close the connection if the INITIATE command has this property, whatever its value. It SHALL do this before it authenticates the client, and SHALL NOT send a READY or an ERROR command.

This does not depend on which of them is the connecting peer. An implementation that supports CURVE2 only with ZMTP SHALL NOT do either of these on a ZWS connection.

#### Commands and Messages

With CURVE2, the HELLO, WELCOME, INITIATE, READY, and ERROR commands SHALL be sent as command frames (flag 0x02). Each MESSAGE command SHALL be sent as a single frame with flag 0x00. The MORE and COMMAND bits of the message are in the payload flags of the MESSAGE command.

#### The CURVE2 Prologue

CURVE2 calculates its keys from a prologue, which covers the data that the peers used to choose the mechanism. With ZWS, this is the list of offered sub-protocols and the selected one:

```
prologue = offered *( "," offered ) %x00 selected
offered = 1*VCHAR               ; One name from the request, without ","
selected = 1*VCHAR              ; The name in the response
```

* The offered names SHALL be all the names in the `Sec-WebSocket-Protocol` field of the request, in the same order. This includes the names that the accepting peer does not know. If the request has more than one such field, their names form a single list, in the order of the fields.

* The names SHALL be used exactly as sent, without any whitespace around them.

* The connecting peer SHALL use the names that it sent, and the accepting peer the names that it received. The order does not depend on which peer is the CURVE2 server.

If an attacker changes the offer or the response, and the peers still use CURVE2, then they calculate different keys and the handshake fails.

The prologue does not cover the other header fields, the host, or the path. A proxy is allowed to change these, and an application that runs in a browser cannot read them all.

For example, if the request has the field `Sec-WebSocket-Protocol: ZWS2.0+CURVE2, ZWS2.0+CURVE, ZWS2.0/CURVE` and the accepting peer selects "ZWS2.0+CURVE2", the prologue has these 53 octets:

```
5a5753322e302b4355525645322c5a5753322e302b43555256452c5a5753322e
302f4355525645005a5753322e302b435552564532
```

With this prologue, and the keys and random octets of the test vectors in [ZMTP-CURVE2](https://rfc.zeromq.org/spec:56/ZMTP-CURVE2/), the handshake has these values:

```
;   Anonymous client
SHA-256 of HELLO    740c3bdaeae2e34d672335cdab5bc90adecd716ab0ac71b25c58e78e6c88515a
SHA-256 of WELCOME  f104ea5e47aac7cfd470240b2ef24adeba662b6fb1639562f7f9e45b14f6473f
K                   b5ee562212011766a49dd36846931efc0bee9b001749d5f0ce8d7e3c732592c3

;   Client with permanent key
SHA-256 of HELLO    aab559ae34343cbb7ff5250fe3b29c2c4c65346152a5b35ac5bfc982b0bda6e0
SHA-256 of WELCOME  c3f5938ad5e057cac5c705ad9aafd9b72ab2a8ac20545f58d95f721c7b8b3455
K                   4ed45fc07f4323dc3829aac46d083076482ac0314760fbd82d215aa49cb4d878
```

### Framing

Each ZeroMQ frame maps to one WebSockets message. A frame consists of a FLAG byte followed by frame body.

Flags can be:
* 0x00 - Final message
* 0x01 - More message
* 0x02 - Command message

### Socket Compatibility

ZWS implementations don't have to implement the all sockets type and can choose which socket type to implement.

The implementation SHOULD enforce that an incoming connection has a valid socket type, depending on the socket type of the socket receiving the connection:

* PAIR accepts connections from PAIR.
* PUB accepts connections from SUB.
* SUB accepts connections from PUB.
* REQ accepts connections from REP or ROUTER.
* REP accepts connections from REQ or DEALER.
* DEALER accepts connections from REP, DEALER, or ROUTER.
* ROUTER accepts connections from REQ, DEALER, or ROUTER.
* PULL accepts connections from PUSH.
* PUSH accepts connections from PULL.
* SERVER accepts connections from CLIENT.
* CLIENT accepts connections from SERVER.
* RADIO accepts connections from DISH.
* DISH accepts connections from RADIO.
* SCATTER accepts connections from GATHER.
* GATHER accepts connections from SCATTER.

Any other socket combinations SHOULD be handled by silently disconnecting the other peer and possibly logging the error for debugging purposes.

### Publish-Subscribe

XPUB and XSUB sockets are implemented at the protocol level as PUB and SUB sockets. That is, XPUB and XSUB are API constructs only.
A SUB socket sends a subscription message as 0x01 byte followed by the subscription body, and unsubscription messages as 0x00 byte '0' followed by the subscription body.

## Security

The various mechanisms provide authentication.
CURVE and CURVE2 also encrypt the messages between the two peers, with ws and with wss. The other mechanisms make no attempt at encryption of the wire.

Clients support tunnel over SSL with specifying wss instead of ws, for example "wss://example.com".

Load balancer might terminate the SSL before arriving on the server.
