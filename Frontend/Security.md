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

https://www.algoexpert.io/frontend/web-dev-fundamentals/web-security
https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS

## Cross Site Request Forgery Attack

A CSRF attack often relies on cookies:
a browser has to automatically send authentication credentials during an attack.
To mitigate this attack, use anti-CSRF token and configure cookies to `SameSite`.

## Strict Transport Security

String Transport Security says to a browser to always upgrade to HTTPS.

## CSP

Content Security Policy might mitigate XSS attack.
