---
slug: 56
title: 56/ZMTP-CRYPT
name: ZMTP CRYPT
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

The ZMTP CRYPT mechanism provides authentication and confidentiality for [ZMTP 3.2](http://rfc.zeromq.org/spec:55). The two peers start by agreeing on a *suite*, which defines the cryptographic algorithms and how the peers authenticate each other. This lets us replace the algorithms without replacing the protocol. This document specifies the protocol. Each suite has its own specification. The first one is [57/CRYPT-XWING-KEY](http://rfc.zeromq.org/spec:57), which is designed to resist attackers who have a quantum computer.

See also: http://rfc.zeromq.org/spec:55/ZMTP, http://rfc.zeromq.org/spec:25/ZMTP-CURVE, http://rfc.zeromq.org/spec:27/ZAP, http://rfc.zeromq.org/spec:45/ZWS, http://rfc.zeromq.org/spec:57/CRYPT-XWING-KEY.

## Preamble

Copyright (c) 2026 Doron Somech.

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

This Specification is a [free and open standard](http://www.digistan.org/open-standard:definition) and is governed by the Digital Standards Organization's [Consensus-Oriented Specification System](http://www.digistan.org/spec:1/COSS).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Goals

CRYPT aims to:

* Provide secure communications over public networks. That is, prevent an attacker from reading, modifying, replaying, or inventing messages, and from impersonating a peer.

* Let us add new algorithms, and remove old ones, without changing the protocol and without upgrading all peers at the same time.

* Let the server decide which algorithms a connection uses, so that its operator can change them in one place.

* Support different ways to authenticate peers. In the XWING-KEY suite, each client knows the public key of its server. A later suite can use certificates instead.

* Detect an attacker who modifies any part of the handshake, including the negotiation and the ZMTP greeting.

* Be simple to implement. A suite is a complete and fixed set of algorithms, so there are few combinations to implement and to review.

## Overall Operation

A CRYPT connection has three phases:

```
Negotiation     C:OFFER                     The suites that the client accepts
                S:SELECT                    The suite that the server chose

Handshake       C:HELLO                     Defined by the suite. These are the
                S:WELCOME                   commands of the XWING-KEY suite

Session         C:INITIATE                  Client metadata
                S:READY                     Server metadata
                C:MESSAGE | S:MESSAGE ...   Messages, in any order
```

In the *negotiation*, the client sends the names of the suites that it accepts, and the server chooses one of them.

In the *handshake*, the peers authenticate each other and agree on the session keys. The suite defines all the commands in this phase.

In the *session*, the peers use the session keys to exchange metadata, and then messages. To refuse a client, the server sends an ERROR command in place of READY.

The protocol defines the negotiation and the session, which are the same for all suites. It also defines the *transcript hash*, which covers everything that the peers sent before the session. The session keys depend on this hash, so if an attacker changes the negotiation or the handshake then the session cannot start.

The application decides which peer is the client and which is the server. This does not depend on which peer binds and which peer connects.

## The Protocol

### Grammar

The following ABNF grammar defines the protocol:

```
crypt = negotiation handshake session

negotiation = C:offer S:select
handshake = *( C:command | S:command )  ; Defined by the suite
session = C:initiate ( S:ready *message | S:error )

;   Commands sent in clear text
offer = %d5 "OFFER" metadata
select = %d6 "SELECT" metadata

;   Commands that hold a box
initiate = %d8 "INITIATE" box       ; Box [metadata]
ready = %d5 "READY" box             ; Box [metadata]
error = %d5 "ERROR" box             ; Box [error-reason]
message = %d7 "MESSAGE" box         ; Box [payload]
box = *OCTET                        ; Format defined by the suite

metadata = *property
property = name value
name = OCTET 1*255name-char         ; Size of name, and name
name-char = ALPHA | DIGIT | "-" | "_" | "." | "+"
value = value-size value-data
value-size = 4OCTET                 ; Size in network order
value-data = *OCTET                 ; 0 or more octets

error-reason = OCTET 0*255( SP | VCHAR )    ; Size of reason, and reason

payload = payload-flags payload-data
payload-flags = OCTET               ; Explained below
payload-data = *OCTET               ; 0 or more octets

;   Values of the "Suites" and "Suite" properties
suites = suite-name *( "," suite-name )
suite-name = 1*32suite-char
suite-char = "A"-"Z" | DIGIT | "-" | "_"
```

Every command starts with the size of the command name and the name itself. The size of the whole command is not part of the command, and is known from the ZMTP frame that holds it.

Names of properties are not case-sensitive. A peer SHALL treat metadata as malformed if it does not follow the grammar, or if it has two properties with the same name. The value-size SHALL NOT be larger than 2^31-1.

A peer that receives a malformed command, or a command that it does not expect at this point, SHALL close the connection. It SHALL NOT send an ERROR command in this case.

### Negotiation

#### The OFFER Command

The client SHALL send an OFFER command when the connection is open. This command SHALL have a property named "Suites", with the names of all suites that the client accepts for this connection, separated by commas. Their order has no meaning.

The client SHALL offer only suites that the application has configured, by providing the keys or other credentials that the suite needs. In particular, if the application has configured the client to authenticate the server in one way, the client MUST NOT offer a suite that does this in another way.

#### The SELECT Command

The server SHALL choose one suite that the client offered and that the application has configured on the server. If there is more than one, the server SHALL use its own order of preference. An implementation SHOULD let the application set this order. If the application does not, newer suites SHOULD come before older ones.

The server SHALL then send a SELECT command. This command SHALL have a property named "Suite", with the name of the chosen suite.

If there is no suite that it can choose, the server SHALL close the connection. It SHALL NOT send an ERROR command, since nothing protects commands at this point and an attacker could forge one. The implementation SHOULD report the reason to the server application.

The client SHALL close the connection if the chosen suite is not one that it offered.

#### Extending the Negotiation

A peer SHALL ignore suite names and properties that it does not know, in both commands. We can thus add suites and properties without breaking older peers.

The OFFER and SELECT commands are sent in clear text, and the peers are not authenticated yet. They SHALL NOT hold sensitive data. They SHALL NOT be larger than 4096 octets each, and a peer SHALL close the connection if it receives a larger one.

### The Transcript Hash

Negotiation has a known weakness. An attacker who sits between two peers can change what they say, for example by removing the stronger suites from the offer. The peers then use a weaker suite than they could, and do not know it.

To prevent this, each peer calculates a hash of everything that the two peers sent, as it saw it. The session keys depend on this hash. If both peers saw the same data, they calculate the same keys. If an attacker changed anything, they calculate different keys, and the next box does not open.

The transcript hash H is calculated using the hash function of the chosen suite:

```
MixHash (data):   H = Hash (H || data)

H = Hash ("CRYPT " || suite-name)
MixHash (prologue)
MixHash (OFFER)
MixHash (SELECT)
```

where "||" means concatenation. The peers then continue with the handshake, as defined by the suite. All handshake commands SHALL be included, in the order in which they are sent.

OFFER and SELECT are the whole commands, exactly as they were sent, including properties that the receiver does not know. The client has to keep its OFFER command until it knows the chosen suite.

The *prologue* covers what the peers sent before the OFFER command. It depends on the transport, see "Using CRYPT with ZMTP" below. Another transport SHALL define its own prologue, which SHOULD cover all data that the peers used to agree on CRYPT. For WebSocket this is defined by [45/ZWS](http://rfc.zeromq.org/spec:45).

The transcript hash is not a secret, and the peers never send it.

This method is taken from two protocols that are widely used and studied. The name "transcript hash" and its use in calculating keys come from [TLS 1.3](http://tools.ietf.org/html/rfc8446), and the running hash and the prologue come from the [Noise Protocol Framework](https://noiseprotocol.org/noise.html).

### Session

#### Boxes

When the handshake is done, both peers have two session keys: K-client, which encrypts the data that the client sends, and K-server, which encrypts the data that the server sends.

We write "Box [X](K, name, n)" to mean a box that encrypts and authenticates the data X, using the key K, the name of the command that holds the box, and the number n. The suite defines how to do this. A box opens only with the same key, name, and number.

Each peer SHALL number the boxes that it sends with its session key. The number is 0 for the first box, and increases by 1 for each further box. The peers do not send these numbers, since ZMTP runs over a transport that keeps the order of commands. The recipient counts the boxes that it receives.

Thus, if an attacker replays, reorders, removes, or renames a command, the box does not open. A peer SHALL close the connection if it cannot open a box. A peer SHALL NOT use the same number twice with the same key, and SHALL close the connection before the number exceeds 2^64-1.

The peers cannot detect that the last commands of a connection are missing, if the connection is closed.

#### The INITIATE Command

The client SHALL send an INITIATE command when the handshake is done and it has authenticated the server. This is the first box from the client, and holds the client metadata:

```
Box [metadata](K-client, "INITIATE", 0)
```

When the server has opened this box, it knows that the client owns the identity that it has shown in the handshake, if any. A server MUST NOT treat a client as authenticated before this.

The server SHALL then decide whether it accepts the client, and respond as follows:

* If it accepts the client, it SHALL send a READY command.

* If it refuses the client, or does not accept its metadata, it SHALL send an ERROR command.

* If it cannot decide because of a temporary problem, it SHALL close the connection without sending an ERROR command, so that the client can try again.

#### The READY Command

This is the first box from the server, and holds the server metadata:

```
Box [metadata](K-server, "READY", 0)
```

The server MAY send MESSAGE commands when it has sent a READY command. The client MAY do so when it has received a valid READY command and accepts the metadata.

#### The ERROR Command

The server sends this command in place of READY. It is then the first and only box from the server:

```
Box [error-reason](K-server, "ERROR", 0)
```

The client SHALL accept an ERROR command only in response to its INITIATE command, and only if the box opens. It SHALL then close the connection, and SHALL NOT connect again using the same credentials. In all other cases in which the connection is closed, the client MAY connect again.

The server SHOULD wait for the client to close the connection, since the client may not receive the ERROR command if the server closes the connection first. It SHOULD close the connection itself if the client does not do so within a reasonable time. A client SHALL NOT send an ERROR command.

#### The MESSAGE Command

This command holds one frame of a message, or one ZMTP command:

```
Box [payload](K-client, "MESSAGE", n)       ; From the client, n is 1 or higher
Box [payload](K-server, "MESSAGE", n)       ; From the server, n is 1 or higher
```

The payload is an octet with flags, followed by zero or more octets of data. Bit 0 is the least significant bit:

* Bits 7-2: *Reserved*. The sender SHALL set these bits to zero, and the recipient SHALL ignore them.

* Bit 1 (COMMAND): *ZMTP command*. A value of 1 indicates that the data is the body of a ZMTP command, such as SUBSCRIBE or PING. A value of 0 indicates that the data is a message frame.

* Bit 0 (MORE): *More frames to follow*. A value of 1 indicates that more frames of the same message will follow. A value of 0 indicates that this is the last one. This bit SHALL be zero if the COMMAND bit is 1.

### Using CRYPT with ZMTP

The mechanism name SHALL be the 5 characters "CRYPT". [ZMTP 3.2](http://rfc.zeromq.org/spec:55) defines how a peer that supports both CURVE and CRYPT chooses between these.

The prologue SHALL be 108 octets. It consists of octets 10 to 63 of the greeting sent by the client, followed by octets 10 to 63 of the greeting sent by the server. That is, the whole of each greeting except for the signature.

Each MESSAGE command SHALL be sent as a single ZMTP message frame, with the MORE bit of the frame set to zero. All other commands, including those defined by the suite, SHALL be sent as ZMTP command frames.

ZMTP commands that are sent after the READY command SHALL be sent in MESSAGE commands, with the COMMAND bit set to 1.

### Authentication Using ZAP

A server MAY use the [ZeroMQ Authentication Protocol](http://rfc.zeromq.org/spec:27) to decide whether it accepts a client. It SHALL send the request only after it has opened the INITIATE box.

* The mechanism SHALL be the 5 characters "CRYPT".
* The first credentials frame SHALL hold the name of the suite.
* The suite defines the credentials frames that follow.

The server SHALL act on the status code as follows:

* If the status code is "200", the server SHALL send a READY command.
* If the status code is "300" or "500", the server SHALL close the connection without sending an ERROR command, so that the client can try again.
* If the status code is "400", the server SHALL send an ERROR command, with the status code as the error reason.

A handler SHALL refuse a request if it does not know the mechanism or the suite. It MUST NOT accept an anonymous client unless it is configured to do so.

### Defining a Suite

A suite is everything between the SELECT command and the session keys. It is a fixed set of algorithms, without any options. To change any part of a suite, we define a new suite with a new name.

Each suite SHALL have its own specification, so that we can add a suite without changing this document. All suites intended for public interoperability SHALL be defined as ZeroMQ RFCs.

The specification of a suite SHALL define:

* The name of the suite.

* The hash function for the transcript hash.

* The format of a box, and how it uses the key, the name of the command, and the number.

* Any limit on the size of a box, or on the amount of data that is safe with one session key. The session has no command that changes the keys, so the suite SHALL define what the peers do before they reach such a limit. For example, both peers can calculate a new key from the old one after a fixed number of boxes, or the sender can close the connection. AES-GCM has both limits. XSalsa20-Poly1305 has neither in practice.

* The handshake commands. There can be any number of these, from both peers. Their names SHALL be different from the names of the commands that the protocol defines.

* How the client authenticates the server, whether the server can authenticate the client, and the ZAP credentials that describe the client.

* How the peers calculate K-client and K-server.

* The type of the permanent keys, if the suite has any, and whether these may be keys that are also used with another suite. It SHALL only allow this if it does not weaken either suite.

Each suite SHALL have these properties:

* The session keys depend on the transcript hash, which covers all handshake commands.

* The session keys are different for each connection, even if one of the peers does not generate random data correctly or is an attacker who repeats old commands.

* An attacker who records a connection, and later steals the permanent keys of both peers, cannot calculate the session keys.

* The client has authenticated the server when the handshake is done. If the client shows an identity, only the owner of this identity can calculate the session keys, or the handshake proves this in another way.

* The identity of the client is not sent in clear text.

The specification SHOULD have test vectors for a whole connection, from the negotiation to the first messages.

For example, a suite can use certificates. The client then does not know the public key of the server when it connects. The server sends its certificate during the handshake, and proves that it owns the key in the certificate. Such a suite needs other handshake commands, but the negotiation and the session do not change.

## Security Considerations

* The transcript hash protects the negotiation only while the suites are secure. If an attacker can break a suite during the handshake, and both peers accept this suite, then the attacker can make them use it, and can calculate the transcript hash and the keys that they expect. The only defense is to stop accepting the suite. An application SHOULD thus remove a vulnerable suite from its peers as soon as it can.

* To move to a new suite, first add it to all servers, then replace the old suite on the clients, and finally remove the old suite from the servers. The same works in the other direction. Peers need to accept both suites only during the move.

* An application that is moving to a new suite may forget to remove the old one. An implementation SHOULD let the application discover the suite used by each connection.

* A peer is not authenticated until the handshake is done, and anyone can connect to a server. An implementation SHOULD limit the number of handshakes in progress, and SHOULD close connections that do not complete the handshake after a suitable interval. It SHOULD refuse handshake, INITIATE, and READY commands that are larger than it needs, before it processes them. We suggest a limit of 65536 octets.

* If an implementation lets the application limit the size of messages, and this limit also applies to the commands before READY, it SHOULD refuse a limit that is too low for the suites that the application has configured.

* An implementation MUST NOT show the other peer why it closes a connection, neither by what it sends nor by the time that it takes. It SHALL compare secret data, and the authenticators of boxes, in constant time.

* An implementation MUST use a cryptographically secure random number generator.

* An observer can see the suites that the client offers, the chosen suite, and the sizes of all messages.

* This protocol has not yet had an independent security review, and this specification SHOULD NOT become stable before it has.
