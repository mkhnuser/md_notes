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

        Additionally, X.509 v3 extension options are added.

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

## How does a client validate a chain of certificates?

Suppose a server presents a client a chain of certificates.
Then a client ensures that:

1. The host name matches the subject's common name or alternate name.
2. No certificate is expired.
3. No certificate is revoked.
4. The issuer of the certificate is the subject of the next certificate up the chain.

        Except for the root certificate which is self-signed.

5. Certificate limitations are cheched.

        For example, a leaf certificate can't usually be used to sign other certificates.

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

Historically, there were two ways to see if a certificate has been revoked:

1. CRL.

        If a certificate is to be revoked, the CA updates certificate revocation list, CRL.
        Then, a TLS implementation validates a certificate against an obtained CRL.

        Understand: CRL is a large file and consumes a lot of bandwidth to download.

2. OCSP.

        Online Certificate Status Protocol is an online server usually managed by CA.
        When OCSP is used, the revocation status is checked online.

        Understand: it introduces latency. Additionally,
        some browsers assume that the certificate is valid if an OCSP server doesn't respond.

However, in practice, those methods are rarely used.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

In particular,
see "Practical Cryptography in Python", Chapter 8, TLS Communications,
on DigiNotar hack.

## Certificate use cases

* TLS server certificate.
* TLS client certificate.

        Just as a TLS server certificate, but for a client.
        # TODO: Investigate how it's used in VPNs.
        # TODO: Investigate mutual TLS (mTLS).

* Code-signing certificate.

        A company digitally signs a code update to its system.
        The end devices verify the signature with the company's public key.

## PGP

PGP is an alternative to a Certificate Authority which introduces a web of trust.

https://en.wikipedia.org/wiki/Key_signing_party
https://en.wikipedia.org/wiki/Web_of_trust

## The reason for a TLS protocol

TCP/IP protocol suite doesn't sutisfy any of the main three cryptographical properties.
There is no confidentiality, authenticity, and integrity.

## TLS protocol versions

Be careful to differentiate between version 1.2 and 1.3 of TLS.

## TLS considerations

1. TLS distinguishes between DH and DHE.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## TLS 1.2 handshake

Understand: TLS 1.2 handshake and TLS 1.3 handshake differ.

1. A client sends an introductory client hello to a server.

        A hello includes client's TLS configuration and nonce.
        A list of cryptographical protocols for a server to choose is also included.

        Here is an example of what a server may choose:
        TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384, where:

        TLS is a protocol name.
        ECDHE is a protocol for a symmetric key generation.
        ECDSA is a protocol for authenticating key derivation process.
        AES256 in CBC mode is a symmetric encryption algorithm.
        SHA384 will be used in multiple places:

        1. SHA384 will be used for with a KDF during a session key agreement.
        2. SHA384 will be used for HMAC-SHA384 for messages encrypted with AES.

2. If the server supports some client's protocol suite, its response will include:

        1. Server hello which includes the server's nonce.
        2. The certificate chain or the server's certificate.

        3. The server decides:

        If DH or DHE key exchange is used,
        the server sends its portion of the DH exchange.
        If RSA is used, the server does nothing in this regard.

        4. A finished message: an end-of-message marker.

3. A potential client certificate authentication happens.
4. A PMS is derived.
5. The client sends `ChangeCipherSpec`: all communication from the client is encrypted now.
6. The server sends `ChangeCipherSpec`: all communication from the server is encrypted now.
7. A master secret is derived.
8. A symmetric session key is derived from the master secret.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## TLS Client Authentication

In most common TLS configurations,
only a server's authentication is done by verifying its certificate,
and a client will not send its certificate unless a server explicitly requests one.

Usually, a client authenticates itself with a (username, password) pair,
and so no certificate is needed.

Mutual TLS (mTLS) can be used for a client authentication.
mTLS is a part of a more general concept called mutual authentication.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

## TLS 1.2 Session Key Derivation

A premaster secret (PMS) has to be shared between a client and a server.
The PMS and other non-secret data are used to generate a master secret,
which will be used to generate all necessary symmetric session keys.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

In particular,
see "Practical Cryptography in Python", Chapter 8, TLS Communications,
on discussion of the superiority of DHE over RSA.

## TLS 1.3

TLS 1.3 only allows you to use only five AEAD ciphers.
TLS 1.3 doesn't allow RSA for a key transport.
TLS 1.3 requires only one network round-trip,
which is a great performance win for HTTP.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.

See https://docs.python.org/3/library/ssl.html#tls-1-3,
which contains link to useful TLS learning resources.

## TLS 1.3 handshake

Understand: TLS 1.2 handshake and TLS 1.3 handshake differ.

See "Practical Cryptography in Python", Chapter 8, TLS Communications.
