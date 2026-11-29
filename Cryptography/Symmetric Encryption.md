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

        The mode is not safe anymore and it shouldn't be used.
        ECB operates on blocks of 16 bytes and requires padding.

2. Cipher block chaining (CBC).

        CBC operates on blocks of 16 bytes and requires padding.
        In addition to a key, an initialization vector has to be provided.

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

Observe: a cut-and-paste attack introduces the need for a message integrity checks.

Disadvantages of an ECB mode force us to think of a way to:

1. Encrypt the same messages each time in a different way.
2. Eliminate predictable patterns between blocks.

AES CBC mode can be used to obtain these properties.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## The Kerckhoff’s principle

A cryptographic system must be secure even if it's implementation is known.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## XOR properties

An identity property: `(A XOR B) XOR B = A`.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES CBC mode

AES CBC mode, just as ECB mode, operates on blocks of 16 bytes.
AES CBC mode relies on the XOR operator and an initialization vector - an IV.
In particular, a XOR operator identity property is used.
While AES always needs a key, the usage of IV depends on the mode.

Here is an outline of how this mode works for encryption:

1. Obtain a block of plaintext data.
2. XOR the block of plaintext data with a previously encrypted block.
3. Encrypt the result of the XOR operation.

Here is an outline of how this mode works for decryption:

1. Decrypt the ciphertext.
2. XOR the decryption result with a previously encrypted block.
3. Observe a genuine block of plaintext.

If a previous encryption block is not available,
a publicly known initialization vector is used instead.

In this way, in CBC mode you encrypt and obtain after decryption an "intermediate" block,
a block which was obtained with the XOR operator, and so to obtain an original block of data,
you have to reverse the XOR operator by relying on its identity property.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES CBC mode Initialization Vectors

In AES CBC mode, initialization vectors are 128 bits or 16 bytes long,
since they are applied to the first block.
