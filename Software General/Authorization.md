# Authorization

## Identification, authentication, authorization

Identification is a claim of who you are,
authentication is a proof of who you are,
authorization is a knowledge of what you can do.

## Authorization flag

Use an environment variable which controls whether authorization is enabled or not.

See "Microservices API", 11.4.2 Creating an authorization middleware.

## Preflight requests (CORS requests)

HTTP OPTIONS request mustn't be authenticated or authorized.
Ensure that you handle HTTP OPTIONS correctly in your middleware.

See "Microservices API", 11.4.2 Creating an authorization middleware.

## CORS configuration

Ensure that your CORS configuration allows credentials to be passed.

See "Microservices API", 11.4.3 Adding CORS middleware.

## User to resource association

To understand how to associate a user with the resources they own:
see "Microservices API", 11.5.1 Updating the database to link users and orders,
see "Microservices API", 11.5.2 Restricting user access to their own resources.
