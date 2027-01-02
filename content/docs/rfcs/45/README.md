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
* ZWS2.0+CRYPT - See [Crypt mechanism](https://rfc.zeromq.org/spec:56/ZMTP-CRYPT/)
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
* CRYPT - as specified by [ZMTP-CRYPT rfc](https://rfc.zeromq.org/spec:56/ZMTP-CRYPT), which implements authentication and encryption, using a suite of algorithms that the peers agree on. See "Using CURVE and CRYPT" below.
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

### Using CURVE and CRYPT

The client and the server of a CURVE or CRYPT handshake are not always the client and the server of the WebSocket connection, since a ZeroMQ server can also connect. In this section, the *connecting peer* sends the WebSocket request, and the *accepting peer* responds to it.

#### Choosing the Mechanism

ZWS has no greeting, and thus no version number. The peers choose between CURVE and CRYPT using the sub-protocol. As in [ZMTP 3.2](https://rfc.zeromq.org/spec:55/ZMTP/), the configured keys decide which mechanisms a peer supports:

| Configured keys | Connecting peer offers | Accepting peer selects |
|-----------------|------------------------|------------------------|
| CURVE only | CURVE | CURVE |
| CURVE and CRYPT | CRYPT and then CURVE | CRYPT if this was offered, otherwise CURVE |
| CRYPT only | CRYPT | CRYPT |

The following rules apply:

* A peer that supports CURVE or CRYPT SHALL NOT offer or select the sub-protocol of any other mechanism, nor "ZWS2.0".

* An accepting peer that supports both mechanisms SHALL select "ZWS2.0+CRYPT" if this was offered, whatever the order of the offer.

* An accepting peer SHALL ignore the names that it does not know. Thus, a peer that supports both mechanisms can connect to a peer that knows only CURVE.

* If the accepting peer selects a sub-protocol that was not offered, the connecting peer SHALL close the connection.

An attacker can remove "ZWS2.0+CRYPT" from the offer, so that two peers that both support CRYPT use CURVE. The CURVE server detects this with the property "Crypt-Supported", as in [ZMTP 3.2](https://rfc.zeromq.org/spec:55/ZMTP/):

* A CURVE client that also supports CRYPT with ZWS, and uses CURVE, SHALL add this property with an empty value to the metadata of its INITIATE command.

* A CURVE server that also supports CRYPT with ZWS, and uses CURVE, SHALL close the connection if the INITIATE command has this property, whatever its value. It SHALL do this before it authenticates the client, and SHALL NOT send a READY or an ERROR command.

This does not depend on which of them is the connecting peer. An implementation that supports CRYPT only with ZMTP SHALL NOT do either of these on a ZWS connection.

#### Commands and Messages

With CRYPT, each MESSAGE command SHALL be sent as a single frame with flag 0x00. All other commands, including those defined by the suite, SHALL be sent as command frames (flag 0x02). The MORE and COMMAND bits of the message are in the payload flags of the MESSAGE command.

#### The CRYPT Prologue

CRYPT calculates its keys from a transcript of the connection, which starts with a prologue. This covers the data that the peers used to choose the mechanism. With ZWS, this is the list of offered sub-protocols and the selected one:

```
prologue = offered *( "," offered ) %x00 selected
offered = 1*VCHAR               ; One name from the request, without ","
selected = 1*VCHAR              ; The name in the response
```

* The offered names SHALL be all the names in the `Sec-WebSocket-Protocol` field of the request, in the same order. This includes the names that the accepting peer does not know. If the request has more than one such field, their names form a single list, in the order of the fields.

* The names SHALL be used exactly as sent, without any whitespace around them.

* The connecting peer SHALL use the names that it sent, and the accepting peer the names that it received. The order does not depend on which peer is the CRYPT server.

If an attacker changes the offer or the response, and the peers still use CRYPT, then they calculate different keys and the handshake fails.

The prologue does not cover the other header fields, the host, or the path. A proxy is allowed to change these, and an application that runs in a browser cannot read them all.

For example, if the request has the field `Sec-WebSocket-Protocol: ZWS2.0+CRYPT, ZWS2.0+CURVE, ZWS2.0/CURVE` and the accepting peer selects "ZWS2.0+CRYPT", the prologue has these 51 octets:

```
5a5753322e302b43525950542c5a5753322e302b43555256452c5a5753322e30
2f4355525645005a5753322e302b4352595054
```

With this prologue, and the keys and random octets of the test vectors in [CRYPT-XWING-KEY](https://rfc.zeromq.org/spec:57/CRYPT-XWING-KEY/), the handshake has these values:

```
;   Anonymous client
SHA-256 of HELLO    25080b3255caa6f8c73c5398599f2b22edf6afd34197c87cc36527ec2d1babf2
SHA-256 of WELCOME  2bf007f80d91a3d9bc4609ec0741469eaa18061e43a85d6cc06f10bf38df652f
K-client            a13eec05b0a375a2ec1c2c8141ecc2923a15aa5e197255cec91ecdea07bb4de0
K-server            a2af5d80468e663d25f2a3d12f75ce2523db8e2e8ceb2bc4935ebca7fe914f67

;   Client with permanent key
SHA-256 of HELLO    8cdcabe299e0fd5a8f6a5e26583e56b21b7d04f6155343c16abfc27813cd9e74
SHA-256 of WELCOME  1e216bdb723ab9deff77eedd82faaabb1d241f8724109f76b444bd4291d35e8e
K-client            d06340bd5b41541ecd6e952849848b4b6348d66f523d75d0382405c25ca35cbb
K-server            d368b56900df67bb3dde58d81ad8b179aa7bdba5393b15e6593ee2eb8d1f190f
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
CURVE and CRYPT also encrypt the messages between the two peers, with ws and with wss. The other mechanisms make no attempt at encryption of the wire.

Clients support tunnel over SSL with specifying wss instead of ws, for example "wss://example.com".

Load balancer might terminate the SSL before arriving on the server.
