# JavaScript Hoisting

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

When you declare an empty `let` variable, it will be initialized to `undefined`.

## Empty const declaration

Empty `const` declaration results in an error.

## Empty var declaration

See notes on empty `let` declaration.
