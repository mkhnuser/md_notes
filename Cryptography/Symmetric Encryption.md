# Symmetric Encryption

## Overview

Symmetric Encryption can be summarized as: one shared key, two sides of communication.
In modern practice, a protocol will derive two separate keys for each communication direction.

## Block ciphers and stream ciphers

Blocks ciphers encrypt data in blocks,
whereas stream ciphers encrypt a continuous stream of data.
Some block ciphers require padding.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## Padding Usage

Padding is added before the encryption and is removed after decryption.

## AES

AES is a symmetric block cipher which stands for an advanced encryption standard.
As for the time of writing, AES is a recommended encryption algorithm.
Modern hardware implements AES, so data encryption happens fast.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES modes

AES operates in many modes, some of which are inadequete in modern practice.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES ECB mode

ECB mode breaks plaintext into blocks of 16 bytes.
Given identically aligned blocks of plaintext data, the same ciphertext is produced.
Because of this, it's possible to test your AES implementation using known answer tests:
https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Algorithm-Validation-Program/documents/aes/KAT_AES.zip

Because of the ECB mode predictable nature, a cut-and-paste attack is possible.
A cut-and-paste attack relies on two almost identical plaintexts,
which produces two almost identical ciphertexts.

Observe: a cut-and-paste attack introduces the need for a message integrity checks.

## AES ECB mode consequences

Disadvantages of an ECB mode force us to think of a way to:

1. Encrypt the same messages each time in a different way.

        The concept of initialization vector appears.

2. How do you eliminate predictability between blocks?

        AES CTR mode to the rescue.

To resolve the disadvantages of AES ECB mode, AES CBC mode can be used.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES and IV usage

While AES always needs a key, the usage of IV depends on the mode.

## The Kerckhoff’s principle

A cryptographic system must be secure even if it's implementation is known.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## XOR self-inverse property

A self-inverse property: `(A XOR B) XOR B = A`.
A self-inverse property has a wonderful application in AES.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES CBC mode

AES CBC mode, just as ECB mode, operates on blocks of 16 bytes.
AES CBC mode relies on the XOR operator and an initialization vector - an IV.
In particular, a XOR operator identity property is used.

## AES CBC mode operation

Here is an outline of how this mode works for encryption:

1. XOR the current block of plaintext data with a previously encrypted block.
2. Encrypt the result of the XOR operation.

Here is an outline of how this mode works for decryption:

1. Decrypt the ciphertext.
2. XOR the decryption result with a previously encrypted block.
3. Observe a genuine block of plaintext.

If a previous encryption block is not available, an initialization vector is used instead.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## AES CBC mode and Initialization Vectors

In AES CBC mode,
initialization vectors are 16 bytes long,
since they are applied to the first plaintext block.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## Initialization Vectors Security

Unlike an encryption key,
initialization vectors shouldn't be kept secret,
they can be publicly known and potentially be sent over an unencrypted communication channel.

However, there should never be identical (key, IV) pair per two distinct messages.
So, either a key should be rotated, or IV be generated on a per-message basis.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.
See "Practical Cryptography in Python", exercise 3.10, on the important of a per-message IV.

## AES CTR mode

AES in CTR mode turns AES into a stream cipher.

1. One encrypts a (counter + IV) and XORs a block of data to obtain a ciphertext.
2. One decrypts a ciphertext by XORing a block of ciphertext with an encrypted (counter + IV).

Note: encryption and decryption is the same and relies on XOR's identity property.
Note: because of the nature of the XOR operator, no block padding is needed.

A counter ensures that two identical plaintext blocks produce different ciphertext output.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.

## Key generation

Randomness != pseudorandomness.
Seeds be can unsafe.

See "Practical Cryptography in Python", Chapter 3, Symmetric Encryption: Two Sides, One Key.
