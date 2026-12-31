# JWT

## Overview

A JWT is typically a base64-encoded JSON document.

## JWT token creation

The signature is computed as follows:

    encodedHeader    = base64url(headerJson)
    encodedPayload   = base64url(payloadJson)
    signature        = sign(encodedHeader + "." + encodedPayload)
    encodedSignature = base64url(signature)

The final JWT token:

    encodedHeader + "." + encodedPayload + "." + encodedSignature

## Signing keys

To compute a signature, you can use:

* A symmetric key.

      Specify alg: HS256 in the header.
      A symmetric key should be kept private.

* A private key.

      Specify alg: RS256 or alg: ES256 in the header.
      A public key can be disseminated to all the interested veryfication parties.

Understand: a JWT token is signed and encoded, but not encrypted,
and so anyone has access to its content.

## JWT token payload

A JWT token payload contains two types of claims:

1. Reserved claims.

        https://www.iana.org/assignments/jwt

2. Custom claims.

See "Microservices API", 11.3.2 Understanding JWT claims.

## JWT token payload sub reserved claim

`sub` reserved claim identifies a subject which possesses a JWT token.
Ideally, `sub` doesn't disclose any sensitive user information such as email.

`sub` can be used to link resources to a user who owns them when you implement authorization.

See "Microservices API", 11.5.1 Updating the database to link users and orders.
See "Microservices API", 11.5.2 Restricting user access to their own resources.

## How do you validate a JWT token properly?

1. Validate a token on each request.
2. Ensure the token signature is valid.
3. Examine the token's payload to ensure the token is not expired.

See "Microservices API", 11.3.5 Validating JWTs.

## Cookie-based sessions

A flow for a cookie-based authentication:

1. A user logs in successfully.
2. You create a unique session id which you are associating with a user.

       You store user-related data in a database against the session id.

3. You store the session id in a cookie.
4. When the cookie expires, request a user to log in again.

## JWT vs Cookie-based sessions

1. JWT allow a server to be stateless: no need to store session IDs serverside.
2. Cookies are a browser-specific mechanism.

        JWTs are more versatile and can be used in all applications.
