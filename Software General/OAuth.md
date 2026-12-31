# OAuth

## Identification, authentication, authorization

Identification is a claim of who you are,
authentication is a proof of who you are,
authorization is a knowledge of what you can do.

## OAuth

OAuth, which stands for open authorization, is an access delegation protocol.

Suppose a user has access to the functionality of some application.
With OAuth,
a user can delegate the access to some functionality of the application to a third party.
The third party will have no access to the user's credentials,
but will usually have a token which permits certain actions in the application.

See "Microservices API", 11.2.1 Understanding Open Authorization.

## OAuth Example

Suppose a user has an access to the Google calendar.
Suppose you, as an application developer, has developed a meeting application.
Suppose further you want your app to access user's calendar to schedume meetings.
Then OAuth can be used as follows:

1. A user logs in the Google calendar.
2. A user confirms that they want to grant access to the event addition to their calendar.
3. The Google calendar application grants a token to your application.
4. Your application uses the token to add events to the user's calendar.

        Note that the token will be authorized to only add events,
        and not, for example, delete them.

See "Microservices API", 11.2.1 Understanding Open Authorization,
for an additional example of OAuth access delegation.

## OAuth roles

OAuth defines the following roles:

* Resource owner.

      A user who wants to grant access to the protected resources.

* Resource server.

      A server which hosts protected resources.

* Client.

      An entity which will obtain access to the protected resources.

* Authorization Server.

      A server which grants access to the protected resources.

See "Microservices API", 11.2.1 Understanding Open Authorization.

## OAuth flows

OAuth defines four different flows for obtaining authorization to a protected resource:

1. Authorization Code Flow.
2. PKCE flow.

        Proof of key for code exchange.

3. Client Credentials Flow.
4. Refresh Token Flow.

See "Microservices API", 11.2.1 Understanding Open Authorization.
See "Microservices API", Appendix C.

## OAuth2 Password Bearer Authentication

Suppose you want to authenticate user so that it can access some protected endpoints.
Suppose you've decided to use OAuth2 for this.

Let's say you have a `/login` endpoint.
Then a user must send form-encoded `username` and `password` to `/login`.

If a user is authenticated successfully, you issue a token:

    return {access_token: <access_token>, token_type: "bearer"}

If a user is not authenticated successfully, you respond with `401 Unauthorized` HTTP response:

    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Incorrect username or password",
        headers={"WWW-Authenticate": "Bearer"},
    )

Note that you respond with a header that signifies that you expect a user to obtain a bearer token.

Then, when a user wants to access a protected endpoint,
they use `Authentication: Bearer <token>` HTTP header.

Then, you validate that a token hasn't been tempered with.
If it has, you ask a user to authenticate again by returning `401 Unauthorized` HTTP response.
If it hasn't been, you grant access to the protected endpoint.
