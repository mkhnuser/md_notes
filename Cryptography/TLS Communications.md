# TLS Communications

## Public Key Certificate

Public key certificate is also known as a digital certificate or an identity certificate.

The primary purpose of a digital certificate is:
tie a subject identity with its primary key under the issuer's signature.

Therefore, certificate fields which point to:
a subject identity, a subject primary key, an issuer signature are the most important.

An issuer digitally signs a certificate with its private key.
Anyone who possesses the issuer's public key can verify the issuer's signature.
There are many formats of digital certificates, and the most common one is X.509.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.
See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## TLS Public Key Infrastructure

Observe that with digital certificates, you have two pairs of public / private keys:

1. CA's private key.

        The key which is used to digitally sign a certificate.

2. CA's public key.

        The key which is used to verify the CA's digital signature.
        The key which is distributed to the end devices which will verify the CA's signature.

3. Subject's private key.

        The key which will be used to sign a CSR.
        The key which will be used for a TLS traffic decryption.
        The key which will be used to satisfy a challenge-response protocol.

4. Subject's public key.

        The key which is embedded into the digital certificate which is signed by CA.

## Public Key Certificate Format

The most popular format for a certificate is the X.509 format, which is used in TLS.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.
See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## X.509 v3 extension options

X.509 version 3 format defines extension options which restrict certificates.

For example, CA might specify an option on a certificate
which prevents this certificate from signing other certificates.
That's expecially important when a chain of certificates is used:
you don't want to grant leaf certificates authority to sign other certificates.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## Certificate Signing Request

To create a digital certificate, a CSR has to be created and submitted to the CA.
Then, CA issues a certificate signed with its private key, if the id process was successful.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## Certificate Creation Flow

1. A subject generates a public / private key pair.
2. The subject creates a CSR which contains the subject's public key.

        That's the step where you fill in common X.509 fields.
        The most important X.509 field is the Common Name (CN),
        which will usually contain a domain name.

        Furthermore, the CSR will be signed by the subject's private key,
        which is the proof of the private key possession.
        Otherwise, anyone could have created a CSR with a public key of interest.

3. A CA signs the CSR with its private key, or the subject self-signs the CSR with the private key.

        Furthermore, when a leaf certificate is created,
        a reference to a certificate up the chain is created.

        Additionaly, X.509 v3 extension options are added.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

In particular,
see "Practical Cryptography in Python", Chapter 8, TLS Communications,
for a hands-on certificate creation & HTTP server + certificate chain test.

## Chain of Certificates

A server usually presents a chain of certificates which contains:

1. A leaf server certificate.
2. All intermediate certificates which link to the leaf certificate.

Therefore, a client usually validates the whole chain.

Each certificate is signed with a private key of a next node up the chain.
Each certificate is verified with a public key of a next certificate up the chain.
A client successively verifies the chain until a self-signed root certificate is encountered.

The root certificate is self-signed by its private key:
the certificates subject's field equals the issuer's field,
and therefore a public key of the root certificate can be used for its verification,
and therefore the certificate chain terminates.

Root certificates are located on your operating system or in a browser,
and many browsers consult operating system level certificates during a certificate validation.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.
See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## Challenge-Response Protocols

Suppose a TLS handshake happens.
Suppose a server's certificate chain has been verified by a client.
But how do you ensure that the server is indeed the subject of the certificate?

A challenge-response protocol can be used:

1. Generate random bytes on a client and send them to the server.
2. Let the server compute a digital signature over the bytes with its private key.
3. On the client, verify the signature with the public key which is embedded in the certificate.

Thus, we've showed that a server is indeed the owner of the certificate,
since only a server is in possession of a private key which matches a public key.

See "Practical Cryptography in Python", Chapter 5, Message Integrity, Signatures, and Certificates.

## Certificate Revocation

A digital certificate can be revoked by a CA using the certificate's serial number field.
Therefore, CA mustn't reuse serial numbers and must keep a list of serial numbers in use.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## Certificate use cases

* TLS server certificate.
* TLS client certificate.

        Just as a TLS server certificate, but for a client.
        # TODO: Investigate how it's used in VPNs.

* Code-signing certificate.

        A company digitally signs a code update to its system.
        The end devices verify the signature with the company's public key.

## PGP

PGP is an alternative to a Certificate Authority which introduces a web of trust.

https://en.wikipedia.org/wiki/Key_signing_party
https://en.wikipedia.org/wiki/Web_of_trust
