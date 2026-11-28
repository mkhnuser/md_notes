# Symmetric Encryption

## Overview

Symmetric Encryption can be summarized as: one shared key, two sides of communication.

## Block cyphers and stream cyphers

Blocks cyphers encrypt data in blocks, and blocks must be full,
whereas stream cyphers can encrypt data one byte at a time.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES

AES is a symmetric block cypher which stands for an advanced encryption standard.
As for the time of writing, AES is a recommended encryption algorithm.
Modern hardware implements AES, so data encryption happens fast.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## Padding

Padding is added before the encryption and is removed after decryption.

## AES modes

1. Electronic code book (ECB).

        It's not safe anymore and shouldn't be used.
        ECB requires padding.

2. Cipher block chaining (CBC).

        CBC requires padding as well.

3. Counter mode (CTR).

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES ECB mode

ECB mode treats blocks of plaintext independently,
the whole message has to be a multiple of 16 bytes in size,
and so the padding has to be applied.

Because of the block-to-ciphertext deterministic nature,
it's possible to test AES implementation using "known answer tests" - KATs:
https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Algorithm-Validation-Program/documents/aes/KAT_AES.zip

Since ECB mode treats each plaintext block independently,
and since it generates deterministic ciphertext output for a given plaintext block,
and so if two separate messages contain two large identical parts,
their obtained ciphertext will be almost identical and therefore not secure:
a cut-and-paste attack is possible.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## Kerckhoff’s principle

A cryptographic system must be secure even if it's implementation is known.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.
