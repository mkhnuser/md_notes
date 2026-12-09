# Asymmetric Encryption

## Overview

Understand:
asymmetric encryption, digital signatures, and certificate verification are different things.

Here we discuss only encryption.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA

In RSA, a private key is generated first,
and then a public key is obtained from it, but not the other way around, hence asymmetry.

RSA can't encrypt large messages and operates on integers: see how RSA digital signatures work.

Alice generates her own private / public key pair, and Bob does the same.
Then they exchange their public keys with each other, while keeping their private keys in secret.

Anyone who possesses a public key can encrypt messages,
so, perhaps, authentication process has to be implemented.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA Encryption and Decryption

In RSA, a private key is used to decrypt data, and a public key is used to encrypt data.

Observe: a message can be decrypted using only a private key,
so once you've encrypted a message with a public key,
you won't be able to decrypt it with the public key.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## RSA and digital certificates

Just as the RSA can be used for messages encryption, it can also be used for digital signatures:
a private key is used for signature signing, and a public key is used for a signature verification.
So, it's important to differentiate in which context RSA is used.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.

## Textbook RSA's ciphertext output determinism

Textbook RSA's ciphertext output is deterministic if no random padding is added.
Because of the determinism, the following attacks are possible:

* Chosen ciphertext attack.
* Common modulus attack.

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

Roughtly, PEM allows you to transform code entities into a file.
The file can then be transferred over a wire or stored on a disk.
Observe: everything that can be converted to base64 can be a content of a PEM file.

See "Practical Cryptography in Python", Chapter 4 Asymmetric Encryption: public / private keys.
