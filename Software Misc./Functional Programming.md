# Functional Programming

## Functional Programming vs Object Oriented Programming

Functional programming does not have the concept of inheritance.

## Side Effects

Side effects are any effects caused by a function
except for accepting a user input and returning an output.

The absence of side effects makes a formal verification of your program much easier.

## Pure Functions

A function is a pure function if and only if:

1. It has no side effects;
2. Its return values are identical for identical arguments.

Naturally, it's easy to read, test, and write pure functions.

## Memoization of Pure Functions

Pure functions can be safely memoized.

## Parallelization of Pure Functions

Pure functions can be easily parallelized.

## First Class and Higher Order Functions

Functions are oftentimes first-class citizens - they can be assigned to a variable.
Higher order functions are functions which accept or return other functions.

## Referential Transparency

A function invocation can be replaced with its value.
If a function is not referentially transparent, we call it referentially opaque.

https://www.baeldung.com/cs/referential-transparency#referential-transparency

## Closures

Closure refers to an ability of a function to access its enclosing scope.

## Currying

Currying is the process of transforming a function which takes multiple arguments
into a series of functions which accept only one.
