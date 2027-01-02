---
slug: 56
title: 56/ZMTP-CRYPT
name: ZMTP CRYPT
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

The ZMTP CRYPT mechanism provides authentication and confidentiality for [ZMTP 3.2](http://rfc.zeromq.org/spec:55). The two peers start by agreeing on a *suite*, which defines the cryptographic algorithms and how the peers authenticate each other. This lets us replace the algorithms without replacing the protocol. This document specifies the protocol, and a first suite that is designed to resist attackers who have a quantum computer.

See also: http://rfc.zeromq.org/spec:55/ZMTP, http://rfc.zeromq.org/spec:25/ZMTP-CURVE, http://rfc.zeromq.org/spec:27/ZAP, http://rfc.zeromq.org/spec:45/ZWS.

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

* Support different ways to authenticate peers. In the suite that we define here, each client knows the public key of its server. A later suite can use certificates instead.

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

All suites intended for public interoperability SHALL be defined as ZeroMQ RFCs.

For example, a suite can use certificates. The client then does not know the public key of the server when it connects. The server sends its certificate during the handshake, and proves that it owns the key in the certificate. Such a suite needs other handshake commands, but the negotiation and the session do not change.

## The XWING-KEY Suite

In this suite, the client knows the public key of the server before it connects, as in CURVE. The client MAY have a permanent key of its own, which the server can use to authenticate it. A client that has no permanent key is *anonymous*: it knows that it talks to the correct server, but the server does not know who the client is.

The name of this suite is "XWING-KEY". An implementation of CRYPT SHOULD support it.

### Algorithms

| Purpose | Algorithm | libsodium functions |
|---------|-----------|---------------------|
| Key encapsulation | X-Wing | crypto_kem_xwing_* |
| Hash | SHA-256 | crypto_hash_sha256 |
| Key derivation | HKDF-SHA-256 | crypto_kdf_hkdf_sha256_* |
| Box | XSalsa20-Poly1305 | crypto_secretbox_easy |

**X-Wing** is a *key encapsulation mechanism*, or KEM. Anyone who has a public key can create a random secret, together with a *ciphertext* that carries it. Only the owner of the secret key can recover the secret from the ciphertext. X-Wing combines ML-KEM-768, which is designed to resist quantum computers, with X25519. It remains secure if one of these is broken, but not both.

X-Wing SHALL be implemented as defined by [draft-connolly-cfrg-xwing-kem-11](https://www.ietf.org/archive/id/draft-connolly-cfrg-xwing-kem-11.html). Later changes to X-Wing do not affect this suite. A public key is 1216 octets, a secret key is 32 octets, a ciphertext is 1120 octets, and a secret is 32 octets. A peer SHALL make these checks, which the libsodium functions do:

* The first 1184 octets of a public key are an ML-KEM-768 public key. A peer SHALL check this key as section 7.2 of [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203) requires, and SHALL reject a public key that fails the check.

* The last 32 octets of a public key or a ciphertext are an X25519 public key. A peer SHALL reject a public key or a ciphertext if X25519 returns all zeros.

**HKDF** is defined by [RFC 5869](http://tools.ietf.org/html/rfc5869). We write HKDF-Extract (salt, secret) and HKDF-Expand (key, info), where the output is always 32 octets.

**The box** is XSalsa20-Poly1305, and is 16 octets larger than the data it holds. The 24-octet nonce consists of the name of the command, padded with zero octets to 16 octets, followed by the number of the box as an 8-octet integer in network order.

### Handshake

The handshake uses up to three key pairs:

* The server has a permanent key pair, called S (public) and s (secret).
* The client MAY have a permanent key pair, called C and c.
* The client generates a transient key pair for the connection, called C' and c'.

It consists of a HELLO command from the client and a WELCOME command from the server:

```
hello = %d5 "HELLO" hello-client hello-ciphertext hello-box
hello-client = 1216OCTET            ; Client public transient key C'
hello-ciphertext = 1120OCTET        ; Ciphertext for S
hello-box = 16OCTET | 1232OCTET     ; Box [client-key](K-hello, "HELLO", 0)
client-key = 0OCTET | 1216OCTET     ; Empty, or client public permanent key C

welcome = %d7 "WELCOME" welcome-ciphertext welcome-box
welcome-ciphertext = 1120OCTET      ; Ciphertext for C'
welcome-box = 16OCTET | 1136OCTET   ; Box [client-ciphertext](K-welcome, "WELCOME", 0)
client-ciphertext = 0OCTET | 1120OCTET  ; Empty, or ciphertext for C
```

Each ciphertext carries a secret. The peers combine the secrets to calculate the session keys, and each secret has its own purpose:

* Only the server can recover the secret for S. This authenticates the server.
* Only the client can recover the secret for C', and C' exists only for this connection. This protects recorded connections if the permanent keys are stolen later.
* Only the owner of c can recover the secret for C. This authenticates the client.

#### The HELLO Command

The client SHALL send a HELLO command when it has received the SELECT command. This command is 2358 octets if the client is anonymous, and 3574 octets if it has a permanent key. The client SHALL generate a new key pair C' and a new ciphertext for each connection.

At this point the client has not proven that it owns the permanent key C.

#### The WELCOME Command

The server SHALL respond to a valid HELLO command with a WELCOME command. This command is 1144 octets if the client is anonymous, and 2264 octets if it sent a permanent key. The server SHALL create new ciphertexts for each connection. If it cannot create a ciphertext, since a key that the client sent is not valid, it SHALL close the connection.

A client that has a permanent key SHALL close the connection if the welcome box is empty, and an anonymous client SHALL close the connection if it is not.

When the client has opened the welcome box, it has authenticated the server. It calculates the session keys and sends the INITIATE command.

### Calculating the Keys

Each peer has a *chaining key* CK, which covers all the secrets, in addition to the transcript hash H. We define two operations:

```
MixKey (secret):    CK = HKDF-Extract (HKDF-Expand (CK, "CHAIN"), secret)
DeriveKey (label):  HKDF-Expand (CK, label || H)
```

Both peers SHALL perform these steps, in this order. H already covers the negotiation:

```
CK = H
MixHash (S)

;   HELLO
MixHash (first 2342 octets of HELLO)    ; Everything before hello-box
MixKey (secret for S)
K-hello = DeriveKey ("HELLO")
MixHash (hello-box)

;   WELCOME
MixHash (first 1128 octets of WELCOME)  ; Everything before welcome-box
MixKey (secret for C')
K-welcome = DeriveKey ("WELCOME")
MixHash (welcome-box)

;   Session keys
MixKey (secret for C)                   ; 32 zero octets if anonymous
K-client = DeriveKey ("CLIENT")
K-server = DeriveKey ("SERVER")
```

The peers SHALL discard H, CK, K-hello, K-welcome, all the secrets, and the transient secret key c' as soon as they have calculated the session keys. They SHALL discard the session keys when they close the connection. They MUST NOT store any of these in permanent storage, nor share them in any way.

### ZAP Credentials

The name of the suite is followed by one credentials frame, which holds the 1216-octet permanent public key C. If the client is anonymous this frame SHALL be empty.

### Permanent Keys

A permanent key pair SHALL be generated as defined by X-Wing. The secret key is 32 random octets, and the public key is calculated from the secret key. The secret key MUST come from a cryptographically secure random number generator, and MUST NOT be derived from a password.

The owner of the key pair SHALL keep the secret key private. The peers MUST receive the public key in a way that an attacker cannot modify.

A key pair MUST NOT be used for any other purpose. It MUST NOT be used with another suite, unless the specification of that suite allows this.

When keys are represented as printable text, they SHALL be encoded using [32/Z85](http://rfc.zeromq.org/spec:32). A public key is 1520 characters and a secret key is 40 characters. A CURVE secret key also has 40 characters, so applications SHOULD store the type of the key together with the key.

Implementations SHOULD provide a tool and a function that generate a key pair, and a function that calculates the public key from a secret key.

#### Generating Keys Using libzmq

The *curve_keygen* command-line tool of libzmq generates a key pair, and prints it in Z85 format:

```
curve_keygen --xwing
```

Without the *--xwing* option it generates a CURVE key pair, which cannot be used for this suite.

An application can do the same using the *zmq_crypt_xwing_keypair* function:

```
char public_key[1521];
char secret_key[41];
int rc = zmq_crypt_xwing_keypair (public_key, secret_key);
assert (rc == 0);
```

To calculate the public key from an existing secret key, use the *zmq_crypt_xwing_public* function. The tool and the functions need a libzmq that was built with CRYPT (*--enable-crypt*) and libsodium 1.0.22 or later.

#### Generating Keys Using libsodium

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

#### Generating Keys Using OpenSSL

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

## Security Considerations

### The Protocol

* The transcript hash protects the negotiation only while the suites are secure. If an attacker can break a suite during the handshake, and both peers accept this suite, then the attacker can make them use it, and can calculate the transcript hash and the keys that they expect. The only defense is to stop accepting the suite. An application SHOULD thus remove a suite from its peers as soon as it can.

* To move to a new suite, first add it to all servers, then replace the old suite on the clients, and finally remove the old suite from the servers. The same works in the other direction. Peers need to accept both suites only during the move.

* An application that is moving to a new suite may forget to remove the old one. An implementation SHOULD let the application discover the suite used by each connection.

* A peer is not authenticated until the handshake is done, and anyone can connect to a server. An implementation SHOULD limit the number of handshakes in progress, and SHOULD close connections that do not complete the handshake after a suitable interval. It SHOULD refuse handshake, INITIATE, and READY commands that are larger than it needs, before it processes them. We suggest a limit of 65536 octets.

* If an implementation lets the application limit the size of messages, and this limit also applies to the commands before READY, it SHOULD refuse a limit that is too low for the suites that the application has configured.

* An implementation MUST NOT show the other peer why it closes a connection, neither by what it sends nor by the time that it takes. It SHALL compare secret data, and the authenticators of boxes, in constant time.

* An implementation MUST use a cryptographically secure random number generator.

* An observer can see the suites that the client offers, the chosen suite, and the sizes of all messages.

### The XWING-KEY Suite

This suite has defenses against these specific attacks:

* *Recording data for later decryption,* in which an attacker stores traffic until it has a quantum computer. The attacker would need to break both ML-KEM-768 and X25519.

* *Man-in-the-middle attacks,* in which an attacker sits between the client and the server. The attacker cannot recover the secret for S, so cannot create a valid WELCOME command.

* *Client impersonation,* in which an attacker has the public key of a client. The attacker cannot recover the secret for C, so cannot create a valid INITIATE command. This holds even if the attacker has stolen the secret key of the server.

* *Key theft,* in which an attacker records traffic and later steals the permanent keys. The session keys also depend on the secret for C', and c' no longer exists.

* *Replaying data,* in which an attacker captures commands and sends them again later. The server creates new secrets for each connection, so a repeated HELLO command leads to different session keys.

These are its limits:

* X-Wing does not report all invalid ciphertexts. It may instead return a random secret. An implementation MUST NOT treat a peer as valid until it has opened a box.

* The server performs one decapsulation and up to two encapsulations for each HELLO command, before it knows who the client is.

* An attacker who steals the secret key of the server can decrypt the HELLO commands that it has recorded, and discover the permanent public keys of the clients. It cannot decrypt any metadata or messages.

* An observer can see from the size of the HELLO command whether a client is anonymous.

* The handshake is based on the "pqIK" pattern of [Post Quantum Noise](https://eprint.iacr.org/2022/539), but is not identical to it. It has not yet had an independent security review, and this specification SHOULD NOT become stable before it has.

## Test Vectors

These test vectors let implementations verify that they calculate the same keys and commands for the XWING-KEY suite. We write "seq (a, n)" to mean n octets, where the first octet has value a and each following octet increases by 1.

The X-Wing key pairs are generated from these seeds (crypto_kem_xwing_seed_keypair):

* Server permanent key S: seq (0, 32)
* Client permanent key C: seq (32, 32)
* Client transient key C': seq (64, 32)

The ciphertexts are created using these seeds (crypto_kem_xwing_enc_deterministic):

* Ciphertext for S: seq (96, 64)
* Ciphertext for C': seq (160, 64)
* Ciphertext for C: seq (16, 64)

An implementation MUST NOT use fixed seeds for any other purpose than testing.

The greetings have version 3.2, mechanism "CRYPT", and as-server 0. The client offers only "XWING-KEY". The INITIATE metadata is a Socket-Type of "DEALER" followed by an empty Identity. The READY metadata is a Socket-Type of "ROUTER". The ERROR reason is "400". MESSAGE 1 and MESSAGE 2 are the first two sent by the client, with flags 1 and data "Hello", then flags 0 and data "World". MESSAGE 3 is the first one sent by the server, with flags 2 (COMMAND), and holds a PING command with a TTL of zero and no context. READY and ERROR are alternatives, and are never both sent on one connection.

All values are in hexadecimal. H is the transcript hash after the negotiation. Public keys, HELLO, and WELCOME are given as the SHA-256 hash of the whole value.

```
SHA-256 (S)         c9a3565ffde4f72b51661be391ee13e46378d7f06dd5c8bf5af9d2cfb5b8336b
SHA-256 (C)         a1f324bc0701f1234fbba7b11901023b3644f3bb8c6eb4ee4368d7e859eb6228
SHA-256 (C')        16d45093092340243d45658677c5da16fdb08ba7cfdbfcf24f43f1535a84ab27
Prologue            0302435259505400000000000000000000000000000000000000000000000000
                    0000000000000000000000000000000000000000000003024352595054000000
                    0000000000000000000000000000000000000000000000000000000000000000
                    000000000000000000000000
OFFER               054f4646455206537569746573000000095857494e472d4b4559
SELECT              0653454c454354055375697465000000095857494e472d4b4559
H                   5182f57fb72209b0024b43b9e1c93127d9789e9c1141e16e5ed1e9230b851499

;   Anonymous client
SHA-256 (HELLO)     925c9fbf5cb0de7f0f3ebc83a32138936268288c78f32be1c06aa97be597d4b9
K-hello             ac1483887a22f418fe1bca8a630a89c9ae46bf3498eec27b72acbf18da7f53de
SHA-256 (WELCOME)   2054a803db3e088bafc7d8fd8dfaeb17b344a2ff89505669d824cd45067c909c
K-welcome           dffadf096a775dfbf8ce86bb52d280920edb755e908708703c1c6b3d460a3311
K-client            3a7a6efda33cd31af04302112ef90e70ab01e336360918cb1ee012e547ce4b10
K-server            d3d258504990a367d5d0aaaf298799abd1b085e8838146e0748f57ca1d1f1f54
INITIATE            08494e495449415445e8d0df87e11d9252e4235260ed0def8d8b49212a5c6c39
                    c54c6d516c9216c6bf67de577d53855336313541ae29516903ab35fa
READY               0552454144591fcfc1da436f3979db9146832a654ff266b27b0e568d107037b5
                    cf666637a1b573141b52c72e
ERROR               054552524f52666a2b2e33d74be5a3ffdcdb3f7bea36310ca83c
MESSAGE 1           074d45535341474504e5d9d8cba51ee3a300d0ef3fe2ff8d8369bfaaab5c
MESSAGE 2           074d455353414745fd3e96a84f1fd6f1a9e0e050c9b58e6982ac99e13de6
MESSAGE 3           074d455353414745489e17eca81d73419306d55e732d86d213fcbb694303b712

;   Client with permanent key
SHA-256 (HELLO)     a1809e5307d03ef9532606935a2e1edc167de4e0965896584797b2618b9d6ea4
K-hello             ac1483887a22f418fe1bca8a630a89c9ae46bf3498eec27b72acbf18da7f53de
SHA-256 (WELCOME)   9f91f01b2f3cc6d69ea9542f238f3f071a008460c0b0e80435a44718d2448a18
K-welcome           e1081e8e4b5aa068c9ae997eeb991fee0dc5b568565aa5e590f660dc0a497852
K-client            d337313ce38f2a4da92eb2458bbb3cd838d9fe10fb279009b35c60e858830d37
K-server            fc9881f89303581689591850fd6c212d3a918237bf6ea33cd966b9e986e1bfaf
INITIATE            08494e495449415445b2e8960e96c511714eaee2e1c968bf0f895042076f391c
                    591dcb1e7a349bb17f86cb4d99b0367f3df456d364f7eda621411e56
READY               05524541445915e27631371110a2fbb0529673102c58048057825c8708370b3f
                    14331f90fc63ef63c52cba80
ERROR               054552524f525bf11736e7ed2467d49dd16337eca7073499712c
MESSAGE 1           074d45535341474545c30c2d5cdf9500331bb7361e4bb81373f6036d8286
MESSAGE 2           074d455353414745af79e23587e8035fc5190cda2cf8d5d663a993bbd19a
MESSAGE 3           074d455353414745eb93efe5574d709930e2808746b277a7cc2142d954e01983
```

An implementation must also reject low-order X25519 keys:

* Replace the last 32 octets of S with zeros. Creating a ciphertext for this key SHALL fail.
* Replace the last 32 octets of the ciphertext for S with zeros. Opening it with the secret key s SHALL fail.
