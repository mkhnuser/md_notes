# Asymmetric Encryption

## Overview

Understand:
RSA asymmetric encryption, RSA digital signatures, and RSA digital certificate are different things.
Here we discuss only RSA encryption.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA key generation

In RSA encryption scheme:

1. A private key is generated first.
2. A public key is obtained from the private key.

        And not the other way around, hence asymmetry.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA encryption flow

In RSA encryption, a private key is used to decrypt data, and a public key is used to encrypt data.
A private key is always kept in secret.

Alice generates her private / public key pair, and Bob does the same.
Then they exchange their public keys with each other, where the public keys are used for encryption.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA private key for encryption

Understand: when RSA is used for digital signatures, a private key is used for encryption.
See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## RSA limitation

Understand:
RSA can't encrypt large messages and operates only on integers:
see RSA digital signatures.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## RSA Encryption and authentication

Anyone who possesses a corresponding public key can encrypt messages - no authentication is done.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## Textbook's RSA ciphertext output determinism

Textbook's RSA ciphertext output is deterministic if no random padding is added.
The deterministic nature of RSA encryption opens an avenue for various attacks.
Because of this, padding has to be used.

If a plaintext is given and OAEP padding is added,
you will obtain a different ciphertext every time you perform an encryption.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## Privacy Enhanced Mail file format

PEM file format which wraps a base64-encoded text with `---BEGIN---` and `---END---` headers.

A base64-encoded text, in particular, can be:

* Keys.
* Certificates.
* Certificate revocation lists.
* Certificate signing requests.

Roughly, PEM allows you to transform code entities into a file.
The file can then be transferred over a wire or stored on a disk.
Observe: everything that can be converted to base64 can be a content of a PEM file.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.
