# Testing

## How do you test with a database?

One can use an in-memory sqlite database for tests.
One can use a database container for tests.

## Hypothesized testing (a property-based testing)

Given a function, you might want to generate all meaningful inputs to the function.
As a result of the hypothesized testing, a minimum counterexample can be found.
As an example, consider Python's `hypothesis` package.

See "Microservices API", 12.3 Introduction to property-based testing.
See "Microservices API", 12.4 Testing REST APIs with Schemathesis.
https://www.youtube.com/watch?v=y78VXTI8PRQ&list=PLlb7e2G7aSpTTNp7HBYzCBByaE1h54ruW&index=11

# TODO: Play with this concept in one of your pet projects.

## How do you test an external API?

There are several strategies to test an external API:

* Run tests against an actual API.

      Perhaps a bad strategy :)

* Create mock objects.
* Record and replay the API interaction: see `pytest-vcr` in Python, for an example.

## Fuzzy Testing

Fuzzy testing sends unexpected inputs which can lead to unexpected consequences.
