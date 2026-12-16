# JavaScript Functions and Classes

## Default return value

If no explicit return is present in a function, `undefined` is returned.

## Named Functions

One advantage of having named functions over anonymous ones is the introspection:
a function's name is known.

## new keyword

`new` keyword always creates a non-primitive value.
Compare the following calls:

    > typeof Boolean("test")
    'boolean'
    > typeof new Boolean("test")
    'object'
