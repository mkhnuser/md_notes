# Authenticated Encryption

## Overview

The goal of the authenticated encryption is to eliminate a manual MAC management.
MAC management is error prone and requires a separate key.
What authenticated encryption does is uses one key for encryption and authentication.

Here are some categories of authenticated encryption:

* AE - Authenticated Encryption.
* AEAD - Authenticated Encryption with Additional Data.

We focus on AEAD category here.
Here is a list of AEAD algorithms:

* AES-GCM.
* ChaCha20-Poly1305.

      ChaCha20 is an encryption algorithm, and Poly1305 is an authentication algorithm.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.

## AES-GCM Overview

GCM stands for Galois / Counter Mode.
AES-GCM allows you to encrypt and authenticate the data and authenticate associated data,
which will be stored in plaintext.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.

## AES-GCM Operation

AES in GCM mode encrypts data and produces an encryption authentication tag.
Then the tag is used during the decryption process.
Additionally, AES-GCM allows you to authenticate the additional associated data.
Consequently, authentication may fail for either the main data or the associated data.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.

## AES-GCM and TLS combination

Every TLS packet is encrypted and authenticated with AES-GCM.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.

## AES-GCM considerations

Recall: a (key, IV/nonce) pair must never be reused.
Understand: the maximum amount of encrypted data with AES-GCM is 64GiB.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.

## Kerberos

# TODO: Investigate deeper.

See "Practical Cryptography in Python",
Chapter 7, More Symmetric Crypto: Authenticated Encryption and Kerberos.
