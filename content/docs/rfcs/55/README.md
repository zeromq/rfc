---
slug: 55
title: 55/ZMTP
name: ZeroMQ Message Transport Protocol
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

The ZeroMQ Message Transport Protocol (ZMTP) is a transport layer protocol for exchanging messages between two peers over a connected transport layer such as TCP. This document describes ZMTP 3.2. This version adds the post-quantum CURVE2 security mechanism, and defines how two peers choose between CURVE and CURVE2.

This document describes only the changes from [ZMTP 3.1](http://rfc.zeromq.org/spec:37).

## Preamble

Copyright (c) 2009-2015 iMatix Corporation & Contributors
Copyright (c) 2026 Doron Somech & Contributors

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

This Specification is a [free and open standard](http://www.digistan.org/open-standard:definition) and is governed by the Digital Standards Organization's [Consensus-Oriented Specification System](http://www.digistan.org/spec:1/COSS).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Goals

CURVE uses elliptic curve cryptography, which a large quantum computer will be able to break. We need security that will survive the arrival of these computers, and we need it before they arrive, since traffic that is recorded today can be decrypted later. We also need to deploy this without breaking existing applications.

ZMTP 3.2 thus lets a peer use the post-quantum CURVE2 mechanism with peers that support it, and the CURVE mechanism with older peers.

### Changes from ZMTP 3.1

* ZMTP defines the CURVE2 security mechanism, which is specified by http://rfc.zeromq.org/spec:56/ZMTP-CURVE2.

* A peer that supports both CURVE and CURVE2 chooses the mechanism according to the version number of the other peer.

### Related Specifications

* http://rfc.zeromq.org/spec:23/ZMTP defines ZMTP v3.0.
* http://rfc.zeromq.org/spec:37/ZMTP defines ZMTP v3.1.
* http://rfc.zeromq.org/spec:25/ZMTP-CURVE defines the ZMTP-CURVE security mechanism.
* http://rfc.zeromq.org/spec:56/ZMTP-CURVE2 defines the ZMTP-CURVE2 security mechanism.

## Implementation

An implementation of ZMTP 3.2 SHALL follow the [ZMTP 3.1](http://rfc.zeromq.org/spec:37) specification, except where this document says otherwise. In particular, the framing, the commands, and the socket semantics do not change.

### Greeting

The greeting has the same size and format as in ZMTP 3.1. Only the minor version number changes:

```
version-major = %x03
version-minor = %x02 | %x01 ; See "Choosing Between CURVE and CURVE2"
```

A peer MUST accept higher protocol versions as valid. That is, a ZMTP peer MUST accept protocol versions greater or equal to 3.2. A peer MUST also accept versions 3.0 and 3.1, see "Working with ZMTP 3.0 and 3.1 Peers".

### Security Mechanisms

In addition to the mechanisms defined by ZMTP 3.1, a peer MAY support this mechanism:

* "CURVE2", specified by [rfc.zeromq.org/spec:56/ZMTP-CURVE2](http://rfc.zeromq.org/spec:56/), which implements full authentication and confidentiality, and is designed to resist attackers who have a quantum computer.

ZMTP 3.1 requires that all peers on a given socket have the same level of security. The single exception is a socket that the application has explicitly configured for both CURVE and CURVE2, which is explained below. Such a socket still announces precisely one mechanism on each connection.

A mechanism MAY define which peer can send an ERROR command, and when. A peer SHALL send an ERROR command only if the mechanism allows this, and SHALL treat an incoming ERROR command as fatal only if it is valid according to the mechanism.

### Choosing Between CURVE and CURVE2

CURVE and CURVE2 use different permanent keys. The application chooses the mechanisms that a socket supports by configuring the keys for CURVE, for CURVE2, or for both. There is no other setting. In particular, an application that wants to refuse all CURVE connections does this by not configuring any CURVE keys.

An implementation SHALL treat a mechanism as supported only if the application has explicitly configured the keys that the mechanism needs. It MUST NOT use CURVE with default, empty, or generated keys as a fallback for CURVE2.

The version number and mechanism that a peer sends depend on the configured keys, and on the version number it received from the other peer:

| Configured keys | Version sent | Mechanism sent to 3.2 or higher | Mechanism sent to 3.0 or 3.1 |
|-----------------|--------------|---------------------------------|------------------------------|
| CURVE only      | 3.1          | "CURVE"                         | "CURVE"                      |
| CURVE and CURVE2 | 3.2         | "CURVE2"                        | "CURVE"                      |
| CURVE2 only     | 3.2          | "CURVE2"                        | "CURVE2"                     |

The following rules apply:

* A peer that uses the CURVE mechanism and does not support CURVE2 SHALL send the version number 3.1. Thus, when two peers that use these mechanisms both send version 3.2 or higher, they SHALL always use CURVE2. This rule lets an application upgrade to an implementation of ZMTP 3.2 without configuring new keys, and still talk to all its peers.

* A peer that supports only CURVE2 always sends "CURVE2". A ZMTP 3.0 or 3.1 peer will then close the connection, since the mechanisms do not match.

* A peer that uses any mechanism except CURVE SHALL send the version number 3.2.

A peer that supports both CURVE and CURVE2 SHALL use this strategy:

* Send the signature and the major version number (11 octets), and read the first 11 octets of the greeting sent by the other peer.

* If the major version number of the other peer is less than 3, close the connection.

* Send the minor version number, without waiting for the minor version number of the other peer. This avoids a deadlock in which two peers each wait for the other.

* Read the minor version number of the other peer (the 12th octet).

* If the version number of the other peer is 3.2 or higher, send the mechanism "CURVE2" and the rest of the greeting. Otherwise, send the mechanism "CURVE" and the rest of the greeting.

This strategy works with ZMTP 3.0 and 3.1 peers, since such a peer sends its minor version number when it has read no more than 11 octets from the other peer.

The greeting is sent in clear text and an attacker can modify it, to force two peers that both support CURVE to use this mechanism. The server detects this, see "Detecting a Downgrade to CURVE" below. Supporting both mechanisms is still meant only for the time it takes to upgrade all peers, see "Security Considerations".

Here is the sequence of commands when both peers support CURVE and CURVE2:

```
C:signature + major-version             S:signature + major-version
C:minor-version                         S:minor-version
C:rest of greeting ("CURVE2")           S:rest of greeting ("CURVE2")
C:hello
                                        S:welcome
C:initiate
                                        S:ready
C:message...                            S:message...
```

### Detecting a Downgrade to CURVE

Two peers that both support CURVE and CURVE2 always use CURVE2, unless an attacker has modified the version numbers in their greetings. The peers detect this as follows:

* A client that supports both mechanisms, and uses CURVE since the server sent the version number 3.0 or 3.1, SHALL add a property with the name "Curve2-Supported" and an empty value to the metadata of its INITIATE command.

* A server that supports both mechanisms, and uses CURVE since the client sent the version number 3.0 or 3.1, SHALL look for this property when it has opened the INITIATE command. If the property is there, whatever its value, the server SHALL close the connection. It SHALL do this before it authenticates the client, and SHALL NOT send a READY or an ERROR command.

* A server that does not support CURVE2 ignores the property, as it does for any property that it does not know.

This works since CURVE encrypts and authenticates the metadata, so the attacker cannot remove the property. The server closes the connection before either peer has sent a message, and the attacker gets only the metadata of the client. The client MAY connect again.

A peer SHALL use this property only when the mechanism was chosen by the ZMTP greeting, as this document specifies.

### Working with ZMTP 3.0 and 3.1 Peers

ZMTP 3.2 uses the same framing as ZMTP 3.0 and 3.1, and the greeting has the same size and format. A peer reads the minor version number of the other peer and then acts as follows:

* If the version number is 3.1, the peer SHALL continue as specified by [ZMTP 3.1](http://rfc.zeromq.org/spec:37).

* If the version number is 3.0, the peer SHALL continue as specified by [ZMTP 3.0](http://rfc.zeromq.org/spec:23). In particular, it SHALL send subscriptions as messages, and not as SUBSCRIBE and CANCEL commands.

In both cases a peer that supports CURVE2 uses the CURVE mechanism, if it also supports this, or else fails to connect. See "Choosing Between CURVE and CURVE2" above.

## Security Considerations

The security considerations of ZMTP 3.1 apply, together with these:

* A peer that supports both CURVE and CURVE2 is not safe from an attacker who has, or will have, a quantum computer. An attacker who has a quantum computer can calculate a permanent CURVE secret key from the public key, and then impersonate that peer, or make two such peers use CURVE and remove the "Curve2-Supported" property. ZMTP 3.2 does not detect this. An attacker who has no quantum computer yet cannot make two such peers use CURVE in order to record their messages, since the server detects this. It can still record the messages that such a peer exchanges with a peer that supports only CURVE. The only defense is to stop using CURVE. Thus, an application SHOULD remove the CURVE keys from each client and each server as soon as it can.

* A peer uses CURVE only if the other peer does not support CURVE2, or if an attacker can break CURVE. An application can avoid both by upgrading all servers first. It deploys servers that support both mechanisms, then clients that support only CURVE2, and finally removes the CURVE keys from the servers. The same works if it upgrades all clients first. A new client SHOULD NOT support CURVE if all its servers support CURVE2, and a new server SHOULD NOT support CURVE if all its clients support CURVE2.

* An application that is moving from CURVE to CURVE2 may forget to remove its CURVE keys, and thus continue to accept CURVE connections. An implementation SHOULD let the application discover the mechanism used by each connection.

* CURVE2 handshake commands are larger than those of other mechanisms. If an implementation lets the application limit the size of incoming messages, and this limit also applies to handshake commands, the implementation SHOULD refuse a limit that is too low for the CURVE2 handshake.

## Topics for Discussion

This draft is open for discussion. The following topics at least are still on the table:

* [45/ZWS](http://rfc.zeromq.org/spec:45) selects the mechanism using a WebSocket sub-protocol, and not a ZMTP greeting. It needs a "ZWS2.0/CURVE2" sub-protocol, and rules for choosing between this and "ZWS2.0/CURVE".
