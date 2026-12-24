## Origin

An origin = a protocol scheme + a host name + a port.
In particular, a change in the domain name results in a different origin.

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security

## Sandboxing

A browser runs a JavaScript code in a sandbox environment:
permissions have to be explicitly granted to access a user's operating system.

## Cookies

Cookies introduce the concept of a state to the HTTP protocol.
A server can request a browser to set a cookies with `Set-Cookie`.
A client sends a cookies with a `Cookie` header.

Use two-factor authentication to protect your app from session hijacking.

## Same Origin Policy

Local storage, session storage, and IndexedDB are per origin.
No origin can access another origin's data.
Understand: cookies have a different notion of origin.

## Same Origin Policy and Network Requests

Understand: a browser always sends a cross origin network request.
However, a server must implement a cross origin resource sharing (CORS).
If no CORS is allowed, the browser raises a CORS error and a client has no access to the response.

A server must implement a CORS with `Access-Control-Allow-Origin` header.
In public APIs, you will set `Access-Control-Allow-Origin: *`.

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security
https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS

## Cross Site Request Forgery Attack

Suppose you've developed a banking application.
Suppose a user accesses a malicious web site.
Suppose further that the malicious web site:

1. Sends a payment POST HTTP request to your backend.
2. The browser includes all the cookies from your banking application in the request.

Then a CSRF attack is possible since a browser doesn't prevent cross-origin POST HTTP requests.

Observe: a CSRF attack often relies on cookies,
since a browser has to automatically send authentication credentials.

To mitigate a CSRF attack:

1. Use anti-CSRF token.
2. Configure cookies to `SameSite=Strict` or `SameSite=Lax`.

        Strict option never sends cookies cross-origin.
        Lax option sends cookies cross-origin only when you navigate to a site.

Modern browsers have `SameSite=Lax` by default, and so a CSRF attack is handled automatically.

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security

## Anti-CSRF token

Once a user is logged in,
you generate a cryptographically random token which is associated with the user session,
and store it on a backend: memory, Redis, or a relational database.

When an HTTP POST, PUT, etc. request is made,
verify a submitted token against the token on your backend.

## Cross site scripting attack

Here are types of XSS attacks:

* Persistent.

      You server returns an HTML page which contains `<script>doBadStuff()</script>`.
      The malicious JavaScript code has likely been submitted by a malicious actor.

* Non-persistent.

      As an example,
      a user navigates to a link `example.com?q=<script>doBadStuff()</script>`,
      and then `example.com` displays the query parameter on their page without sanitization,
      and so malicious JavaScript gets executed on behalf of the user.

* DOM-based.

      An attack doesn't interact with the backend and happens entirely on the frontend.

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security

## CSP

Content Security Policy might mitigate an XSS attack.

## window.opener

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security

## Strict Transport Security

String Transport Security says to a browser to always upgrade to HTTPS.
