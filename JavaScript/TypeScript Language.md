# TypeScript Language

## Overview

TypeScript is a syntactic superset of JavaScript.

https://www.typescriptlang.org/docs/handbook/intro.html

## Type Declarations

TypeScript `*.d.ts` files contain only type declarations,
they are not converted to JavaScript and can be installed separately:

    npm i lodash
    npm i @types/lodash

## Definitely Typed Project

Definitely Typed Project contains types for plain untyped JavaScript libraries.

https://github.com/definitelytyped/definitelytyped

## TypeScript and Modules

Just as the JavaScript specification for a module,
TypeScript expects `import`, `export`, or a top-level `await`.
If none of these keywords are present, the file is a script, and not a module.

Recall: the content of multiple `<script>` tags share a global namespace,
if no `type="module"` attribute is present.

Once you've used modules in TypeScript, ensure that `<script>` contains `type="module"` attribute.

https://www.typescriptlang.org/docs/handbook/2/modules.html#non-modules
https://www.udemy.com/course/learn-typescript/learn/lecture/32765512#overview

## Literal Types

The following syntax allows one to create a literal type:

    let num = 42 as const; // Option one.
    let num: 42 = 42; // Option two.
    const num = 42; // Option three: the nature of const.

The following syntax allows one to create an object with literal types:

    let exampleObj = {a: 42, b: "A", c: [1, 2, 3]} as const;
    // All props in the obj. above become readonly literate types.

The following syntax allows one to create a tuple with literal types:

    let exampleTuple = ["success", { name: "Vlad", surname: "Mikheenko" }] as const
    // All elements in the array above become readonly literate types.

https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types
https://master.dev/courses/typescript-v4/variable-declarations-inference/
https://master.dev/courses/typescript-v4/union-type-control-flow/

## Type Aliases

An advantage to type aliases is that they can be exported and imported.

https://master.dev/courses/typescript-v4/type-alias/

## Intersection Types

Here is an example of a type alias extension:

    type specialDate = Date & {getDescription(): string}

https://master.dev/courses/typescript-v4/type-alias/
https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types

## Type Interfaces

An advantage to type interfaces is that they can be exported and imported.
One might want to use interfaces so that:

1. Interface inheritance (extension) is possible.
2. A class can be assigned to implement one or many interfaces.

        An example of a contract enforcement between an interface and a concrete class.

https://master.dev/courses/typescript-v4/type-alias/

Interestingly enough, a class may implement another class:
https://master.dev/courses/typescript-v4/interface-extends-implements/

Interestingly enough, a class may implement a type alias:
https://master.dev/courses/typescript-v4/interface-extends-implements/

## Open Type Interfaces

Multiple declarations of the same interface merge into one final declaration:
yet another way to extend an interface.
JavaScript libraries often use interfaces over types so that interfaces can be extended.

Multiple declaration of type aliases are not allowed.

https://master.dev/courses/typescript-v4/open-interfaces/

## void type

`void` tells TypeScript to ignore whatever a function returns.
TypeScript infers `void` as a return type for functions which have empty `return;` or no `return`.

https://master.dev/courses/typescript-v4/void-type/

## Constructables and Function Overloads

# TODO: Investigate function overloads further.

https://master.dev/courses/typescript-v4/constructables-function-overloads/

## this types

# TODO: Investigate further.

https://master.dev/courses/typescript-v4/this-types/

## Type Predicates Type Narrowing

Type predicates are a wonderful way to ensure that an object is of a specific type.
Type predicates are an example of a type narrowing.

https://www.udemy.com/course/learn-typescript/learn/lecture/32687134#overview
https://master.dev/courses/typescript-v4/type-guards/

## Utility Types

# TODO: Examine it further.

Utility types are predefined generics which allow you to eliminate code duplication.

https://www.youtube.com/watch?v=K01hLNDdqg4
https://www.typescriptlang.org/docs/handbook/utility-types.html
