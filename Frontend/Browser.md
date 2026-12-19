# Browser

## Origin

An origin = a protocol scheme + a host name + a port.

## Sandboxing

A browser runs a JavaScript code in a sandbox environment:
permissions have to be explicitly granted to access a user's operating system.

## Same Origin Policy

Local storage, session storage, and IndexedDB are per origin.
No origin can access another origin's data.
Understand: cookies have a different notion of origin.

## Cookies

Cookies introduce the concept of a state to the HTTP protocol.
Cookies can be set both on a frontend and on a backend.
Use two-factor authentication to protect your app from session hijacking.

## Strict Transport Security

String Transport Security says to a browser to always upgrade to HTTPS.

## CSP

Content Security Policy might mitigate XSS attack.

## CSRF attack

A CSRF attack often relies on cookies:
a browser has to automatically send authentication credentials during an attack.
To mitigate this attack, use anti-CSRF token and configure cookies to `SameSite`.
