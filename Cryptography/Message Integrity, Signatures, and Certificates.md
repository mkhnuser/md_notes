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

## RSA Digital Signatures

Suppose a message is given.
Then digital signatures are used to prove integrity and authenticity.

To sign a message with RSA private / public key pair, follow this routine:

1. Generate RSA private / public key.
2. Send the public key to all communication parties.
3. Obtain a message you want to digitally sign.
4. Compute a message hash H of the message.
5. Encrypt the hash H with a private key.
6. Send the message and the encrypted hash to all communication parties.

So, the encrypted hash H is a signature of the data.

To verify the signature upon a message arrival:

1. Decrypt the hash H with a public key.

        If the decryption is successful, this proves authenticity,
        that is the message was sent by a party who holds a private key,
        however the second step is needed to fully verify the signature.

2. Compute the messages hash and compare it with the obtained hash H.

        This way, integrity is proved.

Important:
observe that a private key is used for signing in this case, unlike in the encryption scheme.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## RSA Encryption vs RSA Digital Signatures

"Practical Cryptography in Python" provides a wonderful summary:

        Encryption with the RSA public key keeps the message confidential:
        only the private key owner can read it.

        Encrypting with the RSA private key proves authenticity:
        only the owner could have authored it.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Should you first encrypt and then digitally sign or vice versa?

One should sign a plaintext document, but not a ciphertext.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## MAC vs Digital Signature

# TODO.


# TODO:
This system is great, but it has a couple of important flaws. First of all, how does the
world know that the RSA public key really belongs to the EA (and is not a fake from the
WA, for example)? This is a critically important question and we’ll get to it a bit later.
