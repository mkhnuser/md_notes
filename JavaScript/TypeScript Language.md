# TypeScript Language

## Overview

TypeScript is a syntactic superset of JavaScript.

## Literal Types

The following syntax allows one to create a literal type:

    let num = 42 as const; // Option one.
    let num: 42 = 42; // Option two.

The following syntax allows one to create an object with literal types:

    let exampleObj = {a: 42, b: "A", c: [1, 2, 3]} as const;
    // All types in the obj. above become readonly literate types.

https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types
https://master.dev/courses/typescript-v4/variable-declarations-inference/
