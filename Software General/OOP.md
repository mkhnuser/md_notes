# OOP

## OOP and Functional Programming

Functional programming creates a stream of data.
OOP relies on an object state, which is complex to track, test, and comprehend.

## Encapsulation

Encapsulation can refer to two concepts:

* Bundling of data and methods.
* Restriction of direct access to some of object's attributes.

      The above concept also known as information hiding.
      This allows one to preserve state invariance:
      an object won't end up in an inconsistent state.

## Concrete Inheritance

Deep concrete inheritance trees are error-prone:
a change in the parent class creates an avalanche of changes for child classes.

## Concrete Inheritance and Interfaces

Since concrete inheritance has an avalanche property, interfaces should be preferred.

## Polymorphism = Many Forms

Suppose a function signature is given.
A polymorphic function will be able to operate on different types of objects.
To achieve polymorphism, a function uses different internal implementations for each type.

## Abstraction

Abstraction exposes a simple interface to the complex internal state of an object.
