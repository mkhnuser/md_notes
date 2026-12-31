# Functional Programming

## Functional Programming and Object Oriented Programming

Functional programming does not have the concept of inheritance.

## Side Effects

Side effects are any effects caused by a function
except for accepting a user input and returning an output.

The absence of side effects makes a formal verification of your program much easier.

## Pure Functions

A function is a pure function if and only if:

1. It has no side effects.
2. Its return values are identical for identical arguments.

## Advantages of pure functions

* Pure functions are easy to read.
* Pure functions are easy to test.
* Pure functions can be safely memoized.
* Pure functions can be easily parallelized.

## First Class Citizens

Function often are first class citizens: they can be passed as arguments and returned as values.

## Higher Order Functions

Higher order functions are functions which accept or return other functions.

## Referential Transparency

A function is referentialy transparent if one can substitute its return value for its invocation.

https://www.baeldung.com/cs/referential-transparency#referential-transparency

## Closures

Closure refers to an ability of a function to access its enclosing scope.

## Currying

Currying is the process of transforming a function which takes multiple arguments
into a series of functions which accept only one.
