# Combining Asymmetric and Symmetric Algorithms

## Overview

Asymmetric Cryptography is used in tandem with a symmetric one.
This combination allows you to establish a communication channel, a session.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Asymmetric and Symmetric Cryptography Comparison

1. Symmetric ciphers are usually faster than asymmetric ones.
2. Symmetric ciphers operate on data in bulk: you can encrypt many blocks of data.

        Recall that RSA encryption allow you to only encrypt 190 bytes of data,
        whereas AES-CTR operates on a stream of data.

3. Asymmetric keys are used to create short-lived symmetric keys.

        Since symmetric keys are shared between communication parties,
        if one communication session's symmetric key is compromised,
        other session will be affected if the key wasn't unique.
        Hence the need for asymmetric cryptography.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## RSA and AES combination

Here is a flow of how RSA and AES can be combined:

1. A server presents a digital certificate which contains the server's public key.
2. A client verifies the server's certificate.
3. The client generates a symmetric session key.
4. The client encrypts the symmetric session key with the server's public key.
5. The client transmits the encrypted session key to the server.
6. The server decrypts the symmetric session key with its own private key.

See notes on forward secrecy to understand the disadvantage of this approach.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Diffie-Hellman Key Exchange Overview

There are a classical Diffie-Hellman and an elliptic curve Diffie-Hellman.

Understand:
Unlike RSA, Diffie-Hellman doesn't allow you to encrypt arbitrary data,
but it allows you to generate a common secret,
and usually this secret is a symmetric key.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Forward Secrecy

A forward secrecy principles says:
if a secret key is compromised, previous communications can'be decrypted.

To achieve forward secrecy, generate a new ephemeral key per one key agreement,
and so you've got two ephemeral keys at this point:
an assymetric one, which is used for a symmetric session key generation,
and a symmetric session key, which is used for a session encryption.

Once communication session is done,
dispose of the assymetric ephemeral key and the symmetric session key,
so that no decryption is or will be possible.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## RSA and Forward Secrecy

RSA doesn't usually has forward secrecy:
if an RSA private key has been compromised,
an entire communication session can be decrypted.

In theory, you may generate a unique RSA key-pair per key exchange session.
However, in practice, you won't do it since RSA key generation is excessively slow.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Diffie-Hellman and Forward Secrecy

Diffie-Hellman has a forward secrecy property:
the algorithm produces an ephemeral asymmetric key,
which is only used once for one symmetric key generation and then disposed of.

Diffie-Hellman is fast when it comes to the ephemeral key generation for a shared secret.
The possibility for ephemeral keys is reflected in the names of the algorithms: DHE, ECDHE.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Diffie-Hellman and Authentication

The Diffie-Hellman scheme has no authentication:
that's why it is used in combination with signatures:
we use a digital signature to authenticate a communication party,
and actual encryption happens with a Diffie-Hellman key agreement scheme.

The signature is applied to the public bytes Diffie-Hellman scheme sends.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Challenge-Response Protocols

Challenge-Response protocols allow one party to verify that another party:

* Has a shared secret.
* Has a private key.

See notes on digital certificates.
See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Real-world symmetric key generation

Understand: modern TLS generate two symmetric keys for a dull-duplex communication
between two communication parties:

1. A client write key.
2. A server write key.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.
