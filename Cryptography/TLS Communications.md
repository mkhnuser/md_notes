# TLS Communications

## Certificate Revocation

A digital certificate can be revoked using its serial number field.

## TLS/SSL Server Certificate

Suppose that a public key certificate has been issued to a web server by an issuer.

When a client connects to a web server,
it checks the issued certificate so that to verify that a server is indeed who it claims to be,
which is important since a DNS record might had been hijacked.

## TLS/SSL Client Certificate

A client may use a client certificate to authenticate themself: a common scheme in VPNs.

## Code-signing Certificate

Code-signing certificates may be used to verify that the application binary is legit.
