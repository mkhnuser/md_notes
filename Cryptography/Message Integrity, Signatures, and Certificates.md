# Message Integrity, Signatures, and Certificates

## Message Authentication Codes

MAC serves two purposes:

1. Prove a message integrity, just like hashing does.
2. Prove a message authenticity, to verify that a message has been sent by a known party.

Message integrity is especially important to prevent attacks on ciphertext in-transit.
Message authenticity is important so that you understand that a message comes from a known party.

MAC is also sometimes called a message tag.
To prevent a MITM attack on MACs, secret keys have to be shared.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## MAC and AES-GCM

Modern symmetric cryptography combines encryption with integrity and authentication.
This process is called AEAD which stands for authenticated encryption with additional data.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Possible MAC flows

* Encrypt-then-MAC.

      The recommended option since an attacker may temper with a ciphertext in transit,
      so it's important to check the integrity of a ciphertext.

* MAC-then-encrypt.

      A disadvantage: an obtained ciphertext can be attacked while in transit.

* Encrypt-and-MAC.

      The approach computes MAC over a plaintext,
      encrypts a plaintext, but does not encrypt the MAC.

## Encrypt-then-MAC flow

Here is an example of encrypt-then-MAC flow:

1. Create a MAC symmetric key which is known to both parties.
2. Create a symmetric encryption key which is known to both parties.
3. Encrypt a plaintext with the encryption key.
4. Compute MAC of the encrypted message.
5. Send the encrypted message and the MAC.
6. Receive the encrypted message and the MAC.
7. Compute MAC of the received encrypted message.
8. Compare the computed MAC with the received one.
9. Decrypt the received encrypted message.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Hash-based Message Authentication Code

HMAC is based on a hash function and a pre-shared symmetric secret key,
and serves as an alternative to digital certificates, which rely on asymmetric cryptography.

Understand: HMAC key and encryption key are two separate entities.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## CBC MAC

CBC MAC is another mechanism for MAC generation.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Digital Signatures Use Cases

https://en.wikipedia.org/wiki/DKIM

## RSA Digital Signatures Flow

Suppose a message to be signed is given.
Suppose further you are about to transfer a plaintext message - no message encryption is used.
To sign a message with RSA private / public key pair, implement the following:

1. Generate RSA private / public key for a message signing.
2. Send the public key to all interested parties.
3. Compute a message hash H of the message.
4. Encrypt the hash H with a private key.

        Remember that RSA operates on integers,
        that's why hash is needed, among other reasons.

5. Send the message and the encrypted hash to all interested parties.

So, the encrypted hash H is a signature of the message.

To verify the signature upon a message arrival:

1. Decrypt the hash H with a public key.

        If the decryption is successful, this proves authenticity,
        that is the message was sent by a party who holds a private key,
        however the second step is needed to fully verify the signature.

2. Compute the messages hash and compare it with the obtained hash H.

        This way, the message integrity is proved.

Important:
observe that a private key is used for signing in this case, unlike in the encryption scheme.

Important:
a reliable hashing function has to be used,
see exercise 5.9 in "Practical Cryptography in Python".

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## RSA Digital Signatures and Message Encryption

Suppose you want to sign a message and also encrypt it.
Separate keys are used for signing and encryption:

1. Sign a document with a private signing key.
2. Bundle together the document and the signature.
3. Encrypt the bundle with the encryption key.

          A shared symmetric key may be used for this.

Once the bundle is received:

1. Decrypt the bundle with the decryption key.
2. Perform the signature validation.

Important: one should sign a plaintext document, but not a ciphertext of the document.
This way, the signature can't be stripped by an attacker and is not exposed to eavesdroppers.

For even greater security,
the encrypted bundle may be signed as well, just like an additional envelope,
to prevent various attacks on ciphertext.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## RSA Encryption vs RSA Digital Signatures

In RSA encryption, a payload is encrypted with a public key.
In RSA Digital signatures, a payload is encrypted with a private key.
In both schemes, public keys are to be shared.

"Practical Cryptography in Python" provides a succinct summary:

        Encryption with the RSA public key keeps the message confidential:
        only the private key owner can read it.

        Encrypting with the RSA private key proves authenticity:
        only the owner could have authored it.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## MAC vs Digital Signature

Here are the differences between MACs and digital signatures:

1. MACs use shared symmetric keys, while digital signature rely on a private / public key pair.

        Once a shared symmetric MAC key is compromised, all messages can be untagged.
        Whereas if a private signing key is compromised, it can be revoked.

2. Digital signatures provide non-repudiation.

        Once a message has been signed, you cannot deny that you haven't signed it.
        In many countries, digital signatures have a legal status, and MACs do not.

## Elliptic Curve Digital Signature Algorithm

Since RSA is largely phased out now,
ECDSA is an alternative to RSA signatures.
To use ECDSA, you choose an elliptic curve:
for example, NIST's P-384 curve can be used.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Public Key Certificate

A certificate binds (subject's identity & subject's other information) and its public key.
A public key certificate contains:

1. Issuer's identity.
2. Subject's identity.
3. Subject's public key.

An issuer digitally signs a certificate with its private key.
Anyone who possesses the issuer's public key can verify the issuer's signature.

Public key certificate is also known as a digital certificate or an identity certificate.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Id verification and a public key certificate

Suppose a certificate is verified.
Then, to verify that an entity is indeed the subject of the certificate:

1. Generate bytes on a server.
2. Let the entity digitally sign the bytes with its private key.
3. On the server, verify the signature with the public key certificate's public key.

Thus, we've showed that an entity is indeed the owner of the certificate.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Public Key Certificate Format

The most popular format for a certificate is the X.509 format, which is used in TLS.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Chain of Certificates

A server usually presents a chain of certificates which contains:

1. A leaf server certificate.
2. All intermediate certificates which link to the leaf certificate.

Each certificate is signed with a private key of a next node up the chain.
Each certificate is verified with a public key of a next certificate up the chain.
A client successively verifies the chain until a self-signed root certificate is encountered.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Replay Attacks

Authenticated messages can be intercepted by resent by an attacker.
To prevent this, you use a combination of a timestamp and nonce over a time window.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## PGP

PGP is decentralized?

https://en.wikipedia.org/wiki/Key_signing_party
