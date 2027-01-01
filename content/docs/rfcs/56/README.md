---
slug: 56
title: 56/ZMTP-CURVE2
name: ZMTP CURVE2
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

The ZMTP CURVE2 mechanism provides secure authentication and confidentiality for [ZMTP 3.2](http://rfc.zeromq.org/spec:55), and is designed to resist attackers who have a quantum computer. It is the successor of [CurveZMQ](http://rfc.zeromq.org/spec:26), and replaces the elliptic curve key exchange with a hybrid post-quantum key encapsulation mechanism. It is intended for use on public networks where security requirements are high.

See also: http://rfc.zeromq.org/spec:55/ZMTP, http://rfc.zeromq.org/spec:25/ZMTP-CURVE, http://rfc.zeromq.org/spec:26/CURVEZMQ, http://rfc.zeromq.org/spec:27/ZAP.

## Preamble

Copyright (c) 2026 Doron Somech.

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

This Specification is a [free and open standard](http://www.digistan.org/open-standard:definition) and is governed by the Digital Standards Organization's [Consensus-Oriented Specification System](http://www.digistan.org/spec:1/COSS).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Goals

CURVE2 aims to provide at least the same level of security as CurveZMQ, and to keep this level of security against an attacker who has a quantum computer. That is, it aims to prevent eavesdropping, fraudulent data, altered data, replay attacks, amplification attacks, man-in-the-middle attacks, key theft attacks, identity attacks, and certain denial-of-service attacks.

Additionally, it aims to:

* Protect traffic that an attacker records today, in order to decrypt it when quantum computers become available.

* Remain secure if either the post-quantum algorithm or the elliptic curve algorithm is broken, but not both.

* Detect an attacker who modifies any part of the handshake, including the ZMTP greeting.

* Make client authentication optional, so that a client that has no permanent key can still talk securely to a server.

* Provide interoperability between implementations written in arbitrary languages, by defining a specific command syntax and semantics that guarantee a command sent by one implementation can be correctly processed by another implementation.

* Be simple to implement, given libsodium 1.0.22 or later, or an equivalent library, in a given language.

* Reuse the format of the CurveZMQ MESSAGE command, so that implementations can share this code.

CURVE2 has no options and no negotiation of algorithms. If we need to change any algorithm, we will define a new mechanism with a new name.

## Implementation

### Overall Operation of CURVE2

CURVE2 is built on a *key encapsulation mechanism*, or KEM. A KEM key is a public/secret keypair. Anyone who has the public key can create a random secret, together with a *ciphertext* that carries this secret. Only the owner of the secret key can recover the secret from the ciphertext. Both sides then share a secret, and can use it to encrypt data.

A KEM ciphertext does not identify the peer that created it. Thus, a peer proves its identity by showing that it can recover a secret that was sent to its public key.

Servers have a long-term permanent key. Clients MAY have a long-term permanent key. For each connection, the client creates a short-term transient key. The server does not need a transient key.

To start a secure connection the client needs the server permanent public key. It generates a transient key pair, and creates a secret for the server permanent key. It then sends a HELLO command to the server that contains its transient public key, and the ciphertext for the server. If the client has a permanent key, the HELLO command also contains the client permanent public key, encrypted so only the server can read it.

The server, when it gets a HELLO, creates a secret for the client transient key. If the client sent a permanent public key, the server creates another secret for this key. It sends the ciphertexts back to the client in a WELCOME command. Both sides now have all the secrets, and calculate the session key from these. As far as the client is concerned, the server is now authenticated, since only the owner of the server permanent key can create a valid WELCOME.

The client comes back with an INITIATE command that contains its metadata, encrypted with the session key. When the server opens this command, the client is authenticated, since only the owner of the client permanent key can calculate the session key. The server can then accept or refuse the client. If it accepts the client, it responds with a READY command that contains its own metadata. Both sides can then send messages and commands.

This handshake provides a number of protections but mainly, *perfect forward security* (you cannot crack data encrypted using the session key even if you record it, and then later get access to the permanent keys) and *protection of client identity* (the client permanent public key is not sent in clear-text).

### General Design

CURVE2 has these commands: HELLO, WELCOME, INITIATE, READY, MESSAGE, and ERROR. A connection always starts with the client sending HELLO to the server, which responds with WELCOME:

```
C:HELLO
S:WELCOME
```

The client then sends an INITIATE command, and the server responds with READY:

```
C:INITIATE
S:READY
```

After this exchange each side has authenticated the other and exchanged metadata for the connection. They can now send messages as MESSAGE commands, in any order and without any further synchronization:

```
C:MESSAGE | S:MESSAGE
```

Either peer can silently close their side of the connection at any time, and this can also happen due to network behavior. This is considered a soft error, and the disconnected peer MAY retry a connection after some suitable interval.

To reject a client explicitly, a server SHALL send an ERROR command in place of READY:

```
S:ERROR
```

This is considered a hard error, and the client SHALL NOT try to reconnect using the same credentials. A client peer SHALL NOT send ERROR to the server.

As in CurveZMQ, the clients MUST know the server public key before they can connect. This is not a change of behavior for ZeroMQ applications, since CURVE works in the same way. The possible security models are also the same as in CurveZMQ, except that a client that does not identify itself no longer needs a permanent key:

* Where clients do not have permanent keys. In this case the clients can be certain they are talking securely to the correct server, but the server does not know who the clients are. We call these *anonymous* clients. This fits the conventional Internet model where a browser talks securely to a website.

* Where all clients share the same permanent key, that the server checks. In this case access to the server will be restricted to authorized clients. This fits the model of a private network over public infrastructure.

* Where each client has its own permanent key, that the server checks. In this case the server can grant access to clients according to their authenticated identity.

An attacker may steal a client public key but cannot do anything with this unless it can also steal the client's secret key.

### High-level Grammar

The following ABNF grammar defines the CURVE2 protocol from a high level:

```
curve2 = C:hello S:welcome
         C:initiate ( S:ready *message | S:error )

;   HELLO command, 2360 octets (anonymous) or 3576 octets
hello = %d5 "HELLO" hello-version hello-client hello-ciphertext hello-box
hello-version = %x2 %x0         ; CURVE2 major-minor version
hello-client = 1216OCTET        ; Client public transient key C'
hello-ciphertext = 1120OCTET    ; Ciphertext for server permanent key S
hello-box = 16OCTET | 1232OCTET ; Box [client-key](K-hello)
;   This is the text sent encrypted in the box
client-key = 0OCTET | 1216OCTET ; Empty, or client public permanent key C

;   WELCOME command, 1144 octets (anonymous) or 2264 octets
welcome = %d7 "WELCOME" welcome-ciphertext welcome-box
welcome-ciphertext = 1120OCTET  ; Ciphertext for client transient key C'
welcome-box = 16OCTET | 1136OCTET   ; Box [client-ciphertext](K-welcome)
;   This is the text sent encrypted in the box
client-ciphertext = 0OCTET | 1120OCTET  ; Empty, or ciphertext for C

;   INITIATE command, 25+ octets
initiate = %d8 "INITIATE" initiate-box
initiate-box = 16*OCTET         ; Box [metadata](K)
;   This is the text sent encrypted in the box
metadata = *property
property = name value
name = OCTET 1*255name-char
name-char = ALPHA | DIGIT | "-" | "_" | "." | "+"
value = value-size value-data
value-size = 4OCTET             ; Size in network order
value-data = *OCTET             ; 0 or more octets

;   READY command, 22+ octets
ready = %d5 "READY" ready-box
ready-box = 16*OCTET            ; Box [metadata](K)

;   ERROR command, 23+ octets
error = %d5 "ERROR" error-box
error-box = 17*OCTET            ; Box [error-reason](K)
;   This is the text sent encrypted in the box
error-reason = OCTET 0*255( SP | VCHAR )

;   MESSAGE command, 33+ octets
message = %d7 "MESSAGE" message-nonce message-box
message-nonce = 8OCTET          ; Short nonce, see below
message-box = 17*OCTET          ; Box [payload](K)
;   This is the text sent encrypted in the box
payload = payload-flags payload-data
payload-flags = OCTET           ; Explained below
payload-data = *OCTET           ; 0 or more octets
```

The command size is not part of the command encoding but is assumed to be a property of the command (in other words, known to the implementation when it encodes or decodes a command). [ZMTP 3.1](http://rfc.zeromq.org/spec:37) defines the grammar for the command size.

### Cryptographic Primitives

CURVE2 uses these primitives. The sizes are not configurable, and act as universal constants for CURVE2 implementations.

| Purpose | Algorithm | libsodium functions |
|---------|-----------|---------------------|
| Key encapsulation | X-Wing | crypto_kem_xwing_* |
| Hash | SHA-256 | crypto_hash_sha256 |
| Key derivation | HKDF-SHA-256 | crypto_kdf_hkdf_sha256_* |
| Box | XSalsa20-Poly1305 | crypto_secretbox_easy |

X-Wing is a hybrid KEM that combines ML-KEM-768 and X25519. It SHALL be implemented as defined by [draft-connolly-cfrg-xwing-kem-11](https://www.ietf.org/archive/id/draft-connolly-cfrg-xwing-kem-11.html). Later changes to X-Wing do not affect this specification. A public key is 1216 octets, a secret key is 32 octets, a ciphertext is 1120 octets, and a secret is 32 octets.

The last 32 octets of a public key or a ciphertext are an X25519 public key. An attacker can choose a low-order key, so that X25519 returns 32 zero octets. The X-Wing draft does not say what to do in this case. A peer SHALL reject a public key or a ciphertext if X25519 returns all zeros. The libsodium functions do this.

The first 1184 octets of a public key are an ML-KEM-768 public key. A peer SHALL check this key as section 7.2 of [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203) requires, and SHALL reject a public key that fails the check. The libsodium functions do this.

HKDF is defined by [RFC 5869](http://tools.ietf.org/html/rfc5869). We write HKDF-Extract (salt, secret) and HKDF-Expand (key, info), where the output is always 32 octets.

We use the notation "Box [X](K)" to mean a cryptographic box that encrypts and authenticates X using the 32-octet symmetric key K, and a 24-octet nonce. An encrypted box is always 16 octets larger than the clear-text data it holds. This is the same box that CurveZMQ uses, once the CurveZMQ peers have calculated their shared key.

#### Nonces

The nonce for each box SHALL consist of a 16-character prefix followed by a short nonce, which is an 8-octet integer in network order:

| Box | Prefix | Short nonce |
|-----|--------|-------------|
| hello-box | "CurveZMQHELLO---" | 1 |
| welcome-box | "CurveZMQWELCOME-" | 1 |
| initiate-box | "CurveZMQINITIATE" | 1 |
| ready-box | "CurveZMQREADY---" | 1 |
| error-box | "CurveZMQERROR---" | 1 |
| message-box from client | "CurveZMQMESSAGEC" | 2 or higher |
| message-box from server | "CurveZMQMESSAGES" | 2 or higher |

Only the MESSAGE command carries its short nonce, since the others are constant.

### The Transcript Hash

CURVE2 protects the handshake with a *transcript hash*. This is a property that CurveZMQ does not have.

The problem that this solves is that a connection starts in clear text. An attacker who sits between the client and the server can modify the ZMTP greeting, and neither peer can see this. For example, imagine that a future version of ZMTP adds a stronger mechanism, and that both peers support it. The attacker changes the version number in both greetings, so that each peer believes the other is older. The peers then use a weaker mechanism than they could, and do not know it.

To prevent this, each peer calculates a hash of the conversation, as it saw it. This covers:

* The greeting sent by the client and the greeting sent by the server, except for the signatures. This is the prologue.
* The server public permanent key.
* The HELLO command and the WELCOME command.

Each peer then uses this hash, together with the shared secrets, to calculate the session key. If both peers saw the same conversation, they calculate the same session key. If an attacker modified any part of it, the peers calculate different keys. The next box does not open, and the peer that received it closes the connection.

The transcript hash is not a secret, and the peers never send it. An attacker may be able to calculate it, but this does not help, since the session key also depends on the shared secrets.

The transcript hash does not need to cover the commands that follow WELCOME, since these are encrypted and authenticated with the session key.

CurveZMQ has no equivalent. Its vouch ties the client transient key to the server permanent key, but nothing protects the greeting. The transcript hash protects only peers that use CURVE2. If both peers also support CURVE, an attacker can make them use that mechanism. [ZMTP 3.2](http://rfc.zeromq.org/spec:55) explains how the server detects this.

This design is not new, and is taken from two protocols that are widely used and studied:

* The [Noise Protocol Framework](https://noiseprotocol.org/noise.html), by Trevor Perrin, is the source of the running hash, the chaining key, and the prologue. Noise authenticates the hash as associated data of each encrypted message.

* [TLS 1.3](http://tools.ietf.org/html/rfc8446) is the source of the name "transcript hash", and of the method we use to calculate keys from a chaining secret, a label, and the hash (see sections 4.4.1 and 7.1).

### Calculating the Keys

Each peer SHALL maintain two 32-octet values during the handshake. The transcript hash H covers the conversation, as explained above. The *chaining key* CK covers all the secrets the peers have shared. We define two operations on these values:

```
MixHash (data):   H = SHA-256 (H || data)
MixKey (secret):  CK = HKDF-Extract (HKDF-Expand (CK, "CHAIN"), secret)
```

Where "||" means concatenation. And we define how to derive a key:

```
DeriveKey (label):  HKDF-Expand (CK, label || H)
```

MixKey calculates the salt for HKDF-Extract using a label of its own, "CHAIN". CK is thus used only as a key for HKDF-Expand, each time with a different label. TLS 1.3 does the same when it moves from one secret to the next.

Both peers SHALL perform these steps, in this order:

```
;   Start
H = SHA-256 ("CURVE2_X-Wing_HKDF-SHA256_XSalsa20-Poly1305")
CK = H
MixHash (prologue)
MixHash (S)                     ; Server public permanent key

;   HELLO
MixHash (first 2344 octets of HELLO)    ; Everything before hello-box
MixKey (secret from hello-ciphertext)
K-hello = DeriveKey ("HELLO")
MixHash (hello-box)

;   WELCOME
MixHash (first 1128 octets of WELCOME)  ; Everything before welcome-box
MixKey (secret from welcome-ciphertext)
K-welcome = DeriveKey ("WELCOME")
MixHash (welcome-box)

;   Session key
MixKey (secret from client-ciphertext)  ; 32 zero octets if anonymous
K = DeriveKey ("SESSION")
```

The octets of a command start with the size of the command name, and do not include the ZMTP command size.

The prologue binds the handshake to its context. For ZMTP, this is defined in "Using CURVE2 with ZMTP" below. The peers SHALL use the same prologue, or the handshake will fail.

The peers SHALL discard H, CK, K-hello, K-welcome, all the secrets, and the client transient secret key c' as soon as they have calculated the session key K. They SHALL discard K when they close the connection. They MUST NOT store any of these in permanent storage, nor share them in any way.

### CURVE2 Commands

We explain how each command is encrypted, the contents of each command, and the semantics of each command. Note that we work with up to three pairs of keys:

* The server has a permanent key pair, called S (public) and s (secret).
* The client MAY have a permanent key pair, called C and c.
* The client generates a transient key pair for the connection, called C' and c'.

#### The HELLO Command

The first command on a CURVE2 connection is the HELLO command. The client SHALL send a HELLO command after opening the stream connection. This command SHALL be 2360 octets long if the client is anonymous, and 3576 octets long if the client has a permanent key. It has the following fields:

* The command ID, which is [5]"HELLO".

* The CURVE2 version number, which SHALL be the two octets 2 and 0.

* The client's public transient key C' (1216 octets). The client SHALL generate a unique key pair for each connection it creates to a server.

* A ciphertext (1120 octets), that the client SHALL create using the server's permanent key S.

* The hello box (16 or 1232 octets). This SHALL contain the client's public permanent key C (1216 octets) or, if the client is anonymous, SHALL be empty. It is encrypted with the key K-hello.

The server SHALL validate all fields and SHALL reject and disconnect clients who send malformed HELLO commands. The server SHALL NOT send an ERROR command in this case.

At this stage the client has not proven that it owns the permanent key C. The server MUST NOT treat the client as authenticated, and MUST NOT ask for any authentication decision, until it has received a valid INITIATE command.

#### The WELCOME Command

The server SHALL respond to a valid HELLO command with a WELCOME command. This command SHALL be 1144 octets long if the client is anonymous, and 2264 octets long if the client sent a permanent key. It has the following fields:

* The command ID, which is [7]"WELCOME".

* A ciphertext (1120 octets), that the server SHALL create using the client's transient key C'.

* The welcome box (16 or 1136 octets). This SHALL contain a ciphertext (1120 octets) that the server creates using the client's permanent key C or, if the client is anonymous, SHALL be empty. It is encrypted with the key K-welcome.

The server SHALL create new ciphertexts for each WELCOME command it sends.

If a public key that the client sent is not valid, so that the server cannot create a ciphertext, the server SHALL disconnect the client.

The WELCOME command is always smaller than the HELLO command, so an attacker who spoofs a sender IP address cannot use the server to overwhelm an innocent 3rd party with response data.

The client SHALL validate all fields and SHALL disconnect from servers that send malformed WELCOME commands. A client that has a permanent key MUST disconnect if the welcome box is empty, and an anonymous client MUST disconnect if it is not.

#### The INITIATE Command

The client SHALL respond to a valid WELCOME with an INITIATE command. This command SHALL be at least 25 octets long and have the following fields:

* The command ID, which is [8]"INITIATE".

* The initiate box (16 or more octets), which contains the client metadata (0 or more octets), encrypted with the session key K.

The metadata consists of a list of properties consisting of name and value as size-specified strings. The name SHALL be 1 to 255 characters. Zero-sized names are not valid. The case (upper or lower) of names SHALL NOT be significant. The value SHALL be 0 to 2^31-1 octets of opaque binary data. Zero-sized values are allowed. The semantics of the value depend on the property. The value size field SHALL be four octets, in network order. Note that this size field will mostly not be aligned in memory.

The server SHALL validate all fields and SHALL reject and disconnect clients who send malformed INITIATE commands. The server SHALL NOT send an ERROR command in this case.

When the server has opened the initiate box, it knows that the client owns the permanent key C, if it sent one. The server MAY then authenticate the client based on this key. If the client does not pass authentication, or if the server does not accept the client metadata, the server SHALL respond with an ERROR command. If the server cannot make a decision because of a temporary problem, it SHALL close the connection without sending an ERROR command, so that the client can try again. If the client passes authentication the server SHALL send a READY command and MAY then immediately send MESSAGE commands.

#### The READY Command

The server SHALL respond to a valid INITIATE command from a client that passes authentication with a READY command. This command SHALL be at least 22 octets long and have the following fields:

* The command ID, which is [5]"READY".

* The ready box (16 or more octets). This SHALL contain metadata of the same format as sent in the INITIATE command, encrypted with the session key K.

The client SHALL validate all fields and SHALL disconnect from servers who send malformed READY commands.

The client MAY validate the meta-data. If the client accepts the meta-data, it SHALL then expect MESSAGE commands from the server.

#### The MESSAGE Command

The client MAY send MESSAGE commands when it has received a valid READY command. The server MAY send MESSAGE commands when it has sent a READY command. This command SHALL be at least 33 octets long and have the following fields:

* The command ID, which is [7]"MESSAGE".

* A short nonce (8 octets). The nonce SHALL be implicitly prefixed with the 16 characters "CurveZMQMESSAGES" (from server) or "CurveZMQMESSAGEC" (from client) to form the 24-octet nonce used to encrypt and decrypt the message box.

* The message box (17 or more octets). This SHALL contain the message data, encrypted with the session key K.

The short nonce SHALL be 2 for the first MESSAGE command that a peer sends, and SHALL increase by exactly 1 for each further MESSAGE command. A peer SHALL NOT send more than 2^64-2 MESSAGE commands in one connection. The recipient SHALL verify that each short nonce has the expected value, and SHALL disconnect from a peer that sends any other value. This detects an attacker who replays, reorders, or removes MESSAGE commands. It does not detect that the last MESSAGE commands of a connection are missing, if the connection is closed.

The message payload consists of a flags field (1 octet) followed by zero or more octets of payload data. The flags field consists of a single octet containing various control flags. Bit 0 is the least significant bit (rightmost bit):

* Bits 7-2: *Reserved*. These bits are reserved for future use. The sender SHALL set them to zero, and the recipient SHALL ignore them.

* Bit 1 (COMMAND): *ZMTP command*. A value of 1 indicates that the payload data is the body of a ZMTP command, such as SUBSCRIBE or PING. A value of 0 indicates that the payload data is message data.

* Bit 0 (MORE): *More messages to follow*. A value of 1 indicates that more messages will follow. A value of 0 indicates that there are no more messages to follow. The sender SHALL set this bit to zero if the COMMAND bit is 1.

The recipient SHALL validate the size, the short nonce, and the message box of each MESSAGE command, and SHALL disconnect from peers who send malformed MESSAGE commands. A server SHALL NOT send an ERROR command in response to an invalid MESSAGE command.

#### The ERROR Command

A server SHALL indicate that it refuses a client by sending an ERROR command back to the client, in response to a valid INITIATE command. The server SHALL disconnect the client silently in all other failure cases. This command SHALL be 23 or more octets long and have the following fields:

* The command ID, which is [5]"ERROR".

* The error box (17 or more octets). This SHALL contain the error reason, which is a length-specified string of 0 to 255 ASCII characters, encrypted with the session key K.

The client SHALL accept an ERROR command only when it is waiting for a READY command, and only if it can open the error box. In all other cases the client SHALL treat the ERROR command as malformed, and disconnect. This is a soft error, and the client MAY retry a connection.

When the client has accepted an ERROR command it SHALL close the connection. The server SHALL NOT send any command after ERROR, and SHALL disconnect the client if it receives another command. The server SHOULD wait for the client to close the connection, since the client may not receive the ERROR command if the server closes the connection first. The server SHOULD close the connection itself if the client does not do this within a reasonable time.

### Differences from CurveZMQ

* Permanent and transient keys are X-Wing keys, and not Curve25519 keys. CurveZMQ keys cannot be used with CURVE2.

* The server does not have a transient key. The fresh secrets that it creates for the client serve the same purpose.

* The client permanent key is optional. In CurveZMQ a client that does not want to identify itself must still generate a permanent key.

* The client sends its permanent public key in the HELLO command, and not in the INITIATE command. This lets the server authenticate the client without an extra round-trip. The cost is that client identity has weaker protection, see "Known Issues" below.

* There is no vouch. The client proves that it owns its permanent key by calculating the session key.

* There is no cookie. The server must keep state for the client after it receives a HELLO command. CurveCP uses the cookie to protect against clients that spoof their IP address over UDP. CURVE2 runs over a connected protocol, which already protects against this.

* The session key depends on a hash of the ZMTP greetings and of the whole HELLO and WELCOME commands. If an attacker modifies any of these, the handshake fails. See "The Transcript Hash" above.

* The HELLO, WELCOME, INITIATE, and READY commands do not carry nonces, since each box has a unique key and nonce prefix.

* The ERROR command is encrypted and authenticated, so an attacker cannot send a false ERROR command to make a client stop connecting.

* The recipient of a MESSAGE command checks that short nonces increase by exactly 1. The format of the command is the same as in CurveZMQ.

* We document the COMMAND bit in the MESSAGE payload flags. Existing implementations of CurveZMQ already use this bit, but the CurveZMQ specification does not mention it.

## Using CURVE2 with ZMTP

The mechanism name SHALL be the 6 characters "CURVE2".

The prologue SHALL be 108 octets. It consists of octets 10 to 63 of the greeting sent by the client, followed by octets 10 to 63 of the greeting sent by the server. That is, the whole of each greeting except for the signature. Each peer uses the greeting that it sent, and the greeting that it received.

[ZMTP 3.2](http://rfc.zeromq.org/spec:55) defines how a peer that supports both CURVE and CURVE2 chooses between these.

The HELLO, WELCOME, INITIATE, READY, and ERROR commands SHALL be sent as ZMTP command frames. Each MESSAGE command SHALL be sent as a single ZMTP message frame, with the MORE bit of the frame set to zero. The MORE bit of the message is in the payload flags. This is how libzmq uses CURVE.

ZMTP commands that are sent after the handshake SHALL be sent in MESSAGE commands, with the COMMAND bit of the payload flags set to 1.

An application or transport that uses CURVE2 without a ZMTP greeting SHALL define its own prologue. The prologue SHOULD contain any data that the peers have used to agree on CURVE2. For WebSocket, [45/ZWS](http://rfc.zeromq.org/spec:45) does this.

## Authentication Using ZAP

A server MAY use the [ZeroMQ Authentication Protocol](http://rfc.zeromq.org/spec:27) to authenticate clients. The server SHALL send its request only after it has received a valid INITIATE command.

To perform authentication for the CURVE2 mechanism:

* The mechanism SHALL be the 6 characters "CURVE2".
* The credentials SHALL consist of one frame, which holds the 1216-octet permanent public key of the client. If the client is anonymous this frame SHALL be empty.

The server SHALL act on the ZAP status code as follows:

* If the status code is "200", the server SHALL send a READY command.
* If the status code is "300", which is a temporary error, or "500", which is an internal error, the server SHALL close the connection without sending an ERROR command. The client can then try again.
* If the status code is "400", the server SHALL send an ERROR command, with the status code as the error reason.

A handler MUST NOT accept a request with an empty credentials frame unless it is configured to allow anonymous clients.

A handler SHALL refuse a request if it does not know the mechanism. A handler that was written for CURVE will receive requests with the mechanism "CURVE2" when the server starts to use CURVE2, and MUST NOT treat these as it treats NULL or CURVE requests.

## Generating Keys

A permanent key pair SHALL be generated as defined by X-Wing. The secret key is 32 random octets, and the public key is calculated from the secret key. The secret key MUST come from a cryptographically secure random number generator, and MUST NOT be derived from a password.

The key pair is generated once, by its owner. The owner SHALL keep the secret key private, and distributes the public key to its peers. The peers MUST receive the public key in a way that an attacker cannot modify.

### Using ZeroMQ

The *curve_keygen* command-line tool of libzmq generates a CURVE2 key pair, and prints it in Z85 format:

```
curve_keygen --curve2
```

An application can do the same using the *zmq_curve2_keypair* function:

```
char public_key[1521];
char secret_key[41];
int rc = zmq_curve2_keypair (public_key, secret_key);
assert (rc == 0);
```

To calculate the public key from an existing secret key, use the *zmq_curve2_public* function. The tool and the functions need a libzmq that was built with CURVE2 support (*--enable-curve2*) and libsodium 1.0.22 or later.

Without the *--curve2* option, *curve_keygen* generates a CURVE key pair, which cannot be used for CURVE2.

Other implementations of CURVE2 SHOULD provide an equivalent tool and function. These SHOULD produce the public key and the secret key in Z85 format, as explained in "Encoding Keys as Text" below.

### Using libsodium

This C program generates a key pair using libsodium 1.0.22 or later, and prints it in Z85 format using libzmq:

```
#include <sodium.h>
#include <stdio.h>
#include <zmq.h>

int main (void)
{
    unsigned char public_key[crypto_kem_xwing_PUBLICKEYBYTES];
    unsigned char secret_key[crypto_kem_xwing_SECRETKEYBYTES];
    char public_text[1521];
    char secret_text[41];

    if (sodium_init () < 0)
        return 1;
    if (crypto_kem_xwing_keypair (public_key, secret_key) != 0)
        return 1;

    zmq_z85_encode (public_text, public_key, sizeof public_key);
    zmq_z85_encode (secret_text, secret_key, sizeof secret_key);
    printf ("public: %s\nsecret: %s\n", public_text, secret_text);

    sodium_memzero (secret_key, sizeof secret_key);
    sodium_memzero (secret_text, sizeof secret_text);
    return 0;
}
```

To calculate the public key from an existing secret key, use crypto_kem_xwing_seed_keypair with the secret key as the seed.

### Using OpenSSL

OpenSSL 3.5 or later supports ML-KEM-768 and X25519, though not X-Wing itself. These shell commands generate a key pair by calculating each half of the public key separately. They write the binary keys to the files secret.key (32 octets) and public.key (1216 octets):

```
umask 077

#   The secret key is 32 random octets
openssl rand -out secret.key 32

#   Expand it to an ML-KEM-768 seed (64 octets) and an X25519 key (32 octets)
openssl dgst -shake256 -xoflen 96 -binary -out expanded.bin secret.key

#   The first 1184 octets of the public key are the ML-KEM-768 public key
( echo 3054020100300b060960864801650304040204428040 | xxd -r -p
  head -c 64 expanded.bin ) |
    openssl pkey -inform DER -pubout -outform DER | tail -c 1184 > public.key

#   The last 32 octets are the X25519 public key
( echo 302e020100300506032b656e04220420 | xxd -r -p
  tail -c 32 expanded.bin ) |
    openssl pkey -inform DER -pubout -outform DER | tail -c 32 >> public.key

rm expanded.bin
```

The two hexadecimal strings are the fixed PKCS #8 headers for an ML-KEM-768 seed and for an X25519 secret key. The file expanded.bin holds secret data, and must be deleted.

To check this method, use a secret.key that holds the seed of the server permanent key S from "Test Vectors" below. The SHA-256 hash of public.key must then be the value given there.

## Encoding Keys as Text

When keys are represented as printable text, they SHALL be encoded using [32/Z85](http://rfc.zeromq.org/spec:32). A public key is 1520 characters and a secret key is 40 characters.

Note that a CURVE2 secret key has the same size as a CurveZMQ secret key, and that nothing in the key shows which one it is. Applications SHOULD take care to store them under different names. A key pair MUST NOT be used for both mechanisms.

## Security Considerations

### Specific Defenses

CURVE2 has defenses against these specific attacks:

* *Recording data for later decryption,* in which an attacker stores traffic until it has a quantum computer. The session key depends on secrets that are protected by ML-KEM-768. The attacker would need to break both ML-KEM-768 and X25519.

* *Man-in-the-middle attacks,* in which an attacker sits between the client and the server. The attacker cannot recover the secret that the client sends to the server permanent key, so cannot create a valid WELCOME.

* *Client impersonation,* in which an attacker has the client permanent public key. The attacker cannot recover the secret in the WELCOME command, so cannot create a valid INITIATE. This holds even if the attacker has stolen the server permanent secret key.

* *Key theft attacks,* in which an attacker records traffic and later steals the permanent keys. The session key also depends on a secret that the server sends to the client transient key, which no longer exists.

* *Replaying data,* in which an attacker captures commands and re-sends them later to imitate a valid peer. The server creates new secrets for each connection, so a replayed HELLO command leads to a different session key, and the attacker cannot continue.

* *Downgrade attacks,* in which an attacker modifies the greeting. The greeting is part of the prologue, so the handshake fails. If both peers also support CURVE, an attacker can make them use that mechanism, and the server then closes the connection, see ZMTP 3.2.

* *Amplification attacks,* in which an attacker makes small requests that generate large responses. The WELCOME command is always smaller than the HELLO command.

### Implementation Notes

* An implementation MUST use a cryptographically secure random number generator for all keys and ciphertexts.

* X-Wing does not report all invalid ciphertexts. It may instead return a random secret. An implementation MUST NOT treat a peer as valid until it has opened a box successfully.

* An implementation MUST NOT show the peer which check failed when it refuses a command, whether by what it sends or by the time that it takes. It SHALL compare secret data, and the authenticators of boxes, in constant time. The libsodium functions do this.

* The server performs one decapsulation and up to two encapsulations for each HELLO command, before it knows who the client is. An implementation SHOULD limit the number of handshakes in progress, and SHOULD close connections that do not complete the handshake after a suitable interval.

* An implementation MAY apply the limit that the application sets for the size of messages to handshake commands. In this case it SHOULD refuse a limit lower than 3576 octets, which is the size of the largest HELLO command. INITIATE and READY commands may be larger than this if they contain a lot of metadata.

* A peer is not authenticated until the handshake is done, and anyone who has the public key of a server can send it a HELLO command and an INITIATE command. An implementation SHOULD refuse an INITIATE or READY command that is larger than it needs, before it opens the box. libzmq refuses handshake commands larger than 65536 octets.

### Known Issues

* An attacker who steals the server permanent secret key can decrypt the HELLO commands it has recorded, and discover the permanent public keys of the clients. It cannot decrypt any metadata or messages. CurveZMQ protects client identity in this case.

* An observer can see from the size of the HELLO command whether a client is anonymous.

* This protocol is based on the "pqIK" handshake pattern of [Post Quantum Noise](https://eprint.iacr.org/2022/539), but is not identical to it. This protocol has not yet had an independent security review, and SHOULD NOT become a stable specification before it has.

## Test Vectors

These test vectors let implementations verify that they calculate the same keys and commands. We write "seq (a, n)" to mean n octets, where the first octet has value a and each following octet increases by 1.

The X-Wing key pairs are generated from these seeds (crypto_kem_xwing_seed_keypair):

* Server permanent key S: seq (0, 32)
* Client permanent key C: seq (32, 32)
* Client transient key C': seq (64, 32)

The ciphertexts are created using these seeds (crypto_kem_xwing_enc_deterministic):

* Ciphertext for S: seq (96, 64)
* Ciphertext for C': seq (160, 64)
* Ciphertext for C: seq (16, 64)

An implementation MUST NOT use fixed seeds for any other purpose than testing.

The greetings have version 3.2, mechanism "CURVE2", and as-server 0. The INITIATE metadata is a Socket-Type of "DEALER" followed by an empty Identity. The READY metadata is a Socket-Type of "ROUTER". The ERROR reason is "400". MESSAGE 1 and MESSAGE 2 are the first two sent by the client, with flags 1 and payload data "Hello", then flags 0 and payload data "World". MESSAGE 3 is the first one sent by the server, with flags 2 (COMMAND), and holds a PING command with a TTL of zero and no context. READY and ERROR are alternatives, and are never both sent on one connection.

All values are in hexadecimal. Public keys, HELLO, and WELCOME are given as the SHA-256 hash of the whole value.

```
SHA-256 (S)         c9a3565ffde4f72b51661be391ee13e46378d7f06dd5c8bf5af9d2cfb5b8336b
SHA-256 (C)         a1f324bc0701f1234fbba7b11901023b3644f3bb8c6eb4ee4368d7e859eb6228
SHA-256 (C')        16d45093092340243d45658677c5da16fdb08ba7cfdbfcf24f43f1535a84ab27
Prologue            0302435552564532000000000000000000000000000000000000000000000000
                    0000000000000000000000000000000000000000000003024355525645320000
                    0000000000000000000000000000000000000000000000000000000000000000
                    000000000000000000000000

;   Anonymous client
K-hello             226253ce17d4e6086ff3cbf903fb15dde6d26c0da4e4f008f1ca4e16b173c6ef
K-welcome           858fd6be30bdc5d0c8b00b2625ae876d267fa37c17f6ea8fdaacdd7718ccca37
K                   f39ad1e6b50c0aa372da2116fc9f0dd378c3ab2064654cc260ddca959daf8e22
SHA-256 (HELLO)     0a3ef43d97897c5e0ccbfb6ea22c4a7a7e9fb520e432877cde655a423a91a200
SHA-256 (WELCOME)   238fc534dd7d9ca1d8eeb9d5135ab8c99e81087a29439b3c5f294c651fc1b805
INITIATE            08494e495449415445fbc548e02e6361629ea80696399361c9ff379f2ff7d964
                    107c0007e50e3bbc773aabaa225e70b2412c5cc2589572d9cb6a46d8
READY               0552454144590cea0fda903d18b6e408f29dc0a14d6db73ed8dd0d856791109c
                    3bc0ba2abb6bc0439840101e
ERROR               054552524f52c1c1ef0759eb5dfd93638bc2e63553e4f49729c7
MESSAGE 1           074d45535341474500000000000000021c94a2b23b81976733b87a1b188804f6
                    22292ad0743b
MESSAGE 2           074d4553534147450000000000000003ce9a26306326f4ca509170e0329a14ae
                    f4fd8c1cc85b
MESSAGE 3           074d45535341474500000000000000026aced5f6ad7070cda5aca59dc6f21ad9
                    a0052e4091c303ec

;   Client with permanent key
K-hello             226253ce17d4e6086ff3cbf903fb15dde6d26c0da4e4f008f1ca4e16b173c6ef
K-welcome           c72ca6958ce0f1ad433eafee73c28734e3623689dd0674cc8dd219df8d9388de
K                   0a9006972e8c4477c0a8d2f623b90a69f253775a8378399f7d920d02868021f7
SHA-256 (HELLO)     c755f61dbc0fbfb3463eb93d6b62e13670ab04106e34365a385e1209daba5499
SHA-256 (WELCOME)   b5a57a18c90f84f437573563e9a92b1a7d5449e1466aba9fd7163931c845bb06
INITIATE            08494e4954494154458c9f190968bfd38ef8ad5fae957835bcb23332c0966b5a
                    3d4a4c160ac303a84f6ccd33467f5589b83a5641df82c7e68235a87d
READY               055245414459893fcb984e3b972664b66a9d1cdce295f777480d63197b45e1d9
                    d422b8da27a7af38095e7861
ERROR               054552524f52419ea52adcfec3425e13fce0b9f8614eee20461c
MESSAGE 1           074d45535341474500000000000000025a65b2f5924b2b2d53e78485c1cb9160
                    a6a7d2f1d86b
MESSAGE 2           074d4553534147450000000000000003a955be58c9e38368ce2ce6f46348143c
                    7ce09578aaa2
MESSAGE 3           074d455353414745000000000000000272f210bd1c750d64756601f9a0f5c04b
                    c72b4f46fb01b440
```

An implementation must also reject low-order X25519 keys:

* Replace the last 32 octets of S with zeros. Creating a ciphertext for this key SHALL fail.
* Replace the last 32 octets of the ciphertext for S with zeros. Opening it with the secret key s SHALL fail.
