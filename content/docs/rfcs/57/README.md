---
slug: 57
title: 57/CRYPT-XWING-KEY
name: CRYPT XWING-KEY Suite
status: draft
editor: Doron Somech <somdoron@gmail.com>
---

This document specifies XWING-KEY, a suite for the [ZMTP CRYPT](http://rfc.zeromq.org/spec:56) mechanism. It is designed to resist attackers who have a quantum computer. The peers authenticate each other using public keys that they know in advance.

See also: http://rfc.zeromq.org/spec:56/ZMTP-CRYPT, http://rfc.zeromq.org/spec:55/ZMTP, http://rfc.zeromq.org/spec:27/ZAP, http://rfc.zeromq.org/spec:32/Z85.

## Preamble

Copyright (c) 2026 Doron Somech.

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details. You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

This Specification is a [free and open standard](http://www.digistan.org/open-standard:definition) and is governed by the Digital Standards Organization's [Consensus-Oriented Specification System](http://www.digistan.org/spec:1/COSS).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Overview

In this suite, the client knows the public key of the server before it connects, as in CURVE. The client MAY have a permanent key of its own, which the server can use to authenticate it. A client that has no permanent key is *anonymous*: it knows that it talks to the correct server, but the server does not know who the client is.

The name of this suite is "XWING-KEY". An implementation of CRYPT SHOULD support it.

CRYPT defines the negotiation that comes before the handshake of this suite, and the session that comes after it. This document uses the terms and the notation of CRYPT, in particular the transcript hash H, the MixHash operation, and "Box [X](K, name, n)".

## Algorithms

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

**The box** is XSalsa20-Poly1305, and is 16 octets larger than the data it holds. The 24-octet nonce consists of the name of the command, padded with zero octets to 16 octets, followed by the number of the box as an 8-octet integer in network order. It needs no limit on the size of a box, or on the amount of data that a session key encrypts.

## Handshake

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

### The HELLO Command

The client SHALL send a HELLO command when it has received the SELECT command. This command is 2358 octets if the client is anonymous, and 3574 octets if it has a permanent key. The client SHALL generate a new key pair C' and a new ciphertext for each connection.

At this point the client has not proven that it owns the permanent key C.

### The WELCOME Command

The server SHALL respond to a valid HELLO command with a WELCOME command. This command is 1144 octets if the client is anonymous, and 2264 octets if it sent a permanent key. The server SHALL create new ciphertexts for each connection. If it cannot create a ciphertext, since a key that the client sent is not valid, it SHALL close the connection.

A client that has a permanent key SHALL close the connection if the welcome box is empty, and an anonymous client SHALL close the connection if it is not.

When the client has opened the welcome box, it has authenticated the server. It calculates the session keys and sends the INITIATE command.

## Calculating the Keys

Each peer has a *chaining key* CK, which covers all the secrets, in addition to the transcript hash H. We define two operations, in addition to MixHash:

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

## ZAP Credentials

The name of the suite is followed by one credentials frame, which holds the 1216-octet permanent public key C. If the client is anonymous this frame SHALL be empty.

## Permanent Keys

A permanent key pair SHALL be generated as defined by X-Wing. The secret key is 32 random octets, and the public key is calculated from the secret key. The secret key MUST come from a cryptographically secure random number generator, and MUST NOT be derived from a password.

The owner of the key pair SHALL keep the secret key private. The peers MUST receive the public key in a way that an attacker cannot modify.

A key pair MUST NOT be used for any other purpose. It MUST NOT be used with another suite, unless the specification of that suite allows this.

When keys are represented as printable text, they SHALL be encoded using [32/Z85](http://rfc.zeromq.org/spec:32). A public key is 1520 characters and a secret key is 40 characters. A CURVE secret key also has 40 characters, so applications SHOULD store the type of the key together with the key.

Implementations SHOULD provide a tool and a function that generate a key pair, and a function that calculates the public key from a secret key.

### Generating Keys Using libzmq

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

### Generating Keys Using libsodium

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

### Generating Keys Using OpenSSL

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

The security considerations of CRYPT apply, together with those below.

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

These test vectors let implementations verify that they calculate the same keys and commands, from the negotiation to the first messages. We write "seq (a, n)" to mean n octets, where the first octet has value a and each following octet increases by 1.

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
