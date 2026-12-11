# JavaScript Core

## Objects

Objects are compared by identity, but not by their content.
Observe: empty objects are always truthy.

## Arrays

Arrays are objects:

    > typeof []
    'object'

Important: since arrays are objects, notes on objects apply to them too.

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

## Hoisting

When JavaScript runs, the hoisting process happens:
a JavaScript engine first allocates memory for objects which you've declared.
Hence, a JavaScript execution can be seen in two stages: creation and execution.
Hoisting moves object declarations to the top of their scope:

1. `var` is hoisted to the top of the function scope.

        var will be initialized to undefined.

2. `let`, `const` are hoisted to the top of the block scope.

        let and const will be initialized to uninitilized.
        let and const will appear in a temporal dead zone (TDZ).
        An attempt to access an uninitilized variable results in an error.

3. `class` behaves similarly to `let` and `const`.
4. Function declarations are hoisted completely and can be used.
5. Hoisting of function expressions depends on whether `var` or `let` and `const` were used.

## Empty let declaration

When you declare an empty `let` variable, it will be initialized to `undefined`:


    > let variable;
    undefined
    > console.log(variable)
    undefined
    > typeof variable;
    'undefined'

## Empty const declaration

Empty `const` declaration results in an error.

## Empty var declaration

See notes on empty `let` declaration.
