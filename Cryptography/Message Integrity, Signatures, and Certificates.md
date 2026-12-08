# Message Integrity, Signatures, and Certificates

## Message Authentication Codes

MAC serves two purposes:

1. Prove a message integrity, just like hashing does.
2. Prove a message authenticity, to verify that a message has been sent by a trusted party.

Message integrity is especially important to prevent cut-and-paste attacks.
Message authenticity is important so that you understand that a message comes from a trusted party:
remember, anyone who has an encryption key can encrypt and send a message,
so it's important to verify that a message comes from a trusted party.

MAC is also sometimes called a message tag.
MAC is signed with a pre-shared symmetric secret key and is sent with an actual message.
It's important to sign a MAC with a symmetric secret key so that no MITM attack is possible.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## MAC and AES-GCM

Modern symmetric cryptography combines encryption with integrity and authentication.
This process is called AEAD which stands for authenticated encryption with additional data.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## MAC flows

* Encrypt-then-MAC.

      The recommended option.

* MAC-then-encrypt.
* Encrypt-and-MAC.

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

Understand: HMAC key and encryption key are separate entities.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## CBC MAC

CBC MAC is another mechanism for MAC generation.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.
