# Combining Asymmetric and Symmetric Algorithms

## Overview

Asymmetric Cryptography is used in tandem with a symmetric one.
This combination allows you to establish a communication channel, a session.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## Asymmetric and Symmetric Cryptography Combination

Here I list reasons for asymmetric and symmetric cryptography combination:

1. Symmetric ciphers are faster than asymmetric ones.
2. Symmetric ciphers operate in bulk: you can encrypt many blocks of data.

        Recall that RSA encryption allow you to only encrypt 190 bytes of data.

3. Asymmetric keys are used to create short-lived symmetric keys.

        Since symmetric keys are shared between communication parties,
        if one communication session's symmetric key is compromised,
        other session will be affected if the key wasn't unique.

See "Practical Cryptography in Python", Chapter 6, Combining Asymmetric and Symmetric Algorithms.

## RSA and AES combination

Here is a flow of how RSA and AES can be combined:

1. A server presents a digital certificate which contains the server's public key.
2. A client verifies the server's certificate.
3. The client generates a symmetric session key.
4. The client encrypts the symmetric session key with the server's public key.
5. The client transmits the encrypted session key to the server.
6. The server decrypts the symmetric session key with its own private key.

## Diffie-Hellman Key Exchange Overview

There are a classical Diffie-Hellman and an elliptic curve Diffie-Hellman.

Understand:
Unlike RSA, Diffie-Hellman doesn't allow you to encrypt arbitrary data,
but it allows you to generate a common secret,
and usually this secret is a symmetric key.

## Forward Secrecy

If a secret key is compromised, previous communications can'be decrypted.
Usually this means that you use disposable keys for one communication session.

## RSA and Forward Secrecy

RSA doesn't usually has forward secrecy:
if an RSA private key has been compromised,
an entire communication session can be decrypted.

In theory, you may generate a unique RSA key-pair per key exchange session.
However, in practice, you won't do it since RSA key generation is excessively slow.

## Diffie-Hellman and Forward Secrecy

Diffie-Hellman has a Forward Secrecy property:
the algorithm produces ephemeral asymmetric keys,
which are only used once for one key agreement and then disposed of.

Diffie-Hellman is fast when it comes to the usage of ephemeral key generation.
The possibility for ephemeral keys is reflected in the names of the algorithms: DHE, ECDHE.
