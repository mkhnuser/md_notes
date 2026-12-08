# JavaScript Core

## Objects

Objects are compared by identity, but not by their content.
Observe: empty objects are always truthy.

## Arrays

Arrays are objects:

    > typeof []
    'object'

Therefore, notes on objects apply to them too.

https://stackoverflow.com/questions/5048371/are-javascript-arrays-primitives-strings-objects

## new keyword

`new` keyword always creates a non-primitive value.
Compare the following calls:

    > typeof Boolean("test")
    'boolean'
    > typeof new Boolean("test")
    'object'

## Named Functions

One advantage of having named functions over anonymous ones is the convenience during debugging:
a function's name is known.
