# JavaScript Scope

## var and scopes

`var` is function scoped.

https://master.dev/courses/getting-started-javascript-v3/scope/

## const & let and scopes

`const` & `let` are block scoped.

https://master.dev/courses/getting-started-javascript-v3/scope/

## Nested block scopes

Block scope is defined with any pair of curly braces:

    const x = 0; // Global scope.

    function fooBarBaz() {
      const x = 1; // Function scope.

      {
        const x = 2; // Block scope (might be defined with just curly braces).
        {
          const x = 42; // A nested block scope.
        }
      }

      if (true) {
        const x = 3; // Another block scope.
      }

    }

https://master.dev/courses/getting-started-javascript-v3/scope/

## Global scopes are combined

Suppose you've got the following scripts in your project, loaded in order:

      <script defer src="one.js"></script>
      <script defer src="two.js"></script>
      <script defer src="three.js"></script>

Then your application will have all the global scopes combined.
Because of the global scope combination, global variables might conflict.
Consider the usage of an ES module scope to solve this problem.

https://master.dev/courses/getting-started-javascript-v3/scope/

## ES Module scope

To avoid a global scope pollution, use an ES module scope:

      <script defer type="module" src="one.js"></script>
      <script defer type="module" src="two.js"></script>
      <script defer type="module" src="three.js"></script>

# TODO: Investigate modules in JS and TS.

https://master.dev/courses/getting-started-javascript-v3/scope/

## Lexical Scoping

Understand: the function consults the scope in which it was defined:

    let variable = 42;

    function inner() {
        return variable;
    }

    function caller() {
        let variable = 0;
        return inner();
    }

    console.log(caller()); // 42

That's especially important for closures:

    function justReturn() {
      let variable = 42;
      function inner() {
        return variable;
      }
      return inner
    }

    const returned = justReturn()
    let variable = 0;
    console.log(returned())  // 42

Python behaves the same with respect to closures.
