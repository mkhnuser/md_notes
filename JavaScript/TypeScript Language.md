# TypeScript Language

## Overview

TypeScript is a syntactic superset of JavaScript.

https://www.typescriptlang.org/docs/handbook/intro.html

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

## Type Narrowing

An object may be of multiple possible types.
You will want to narrow its type: that's what we call a type narrowing.

## Type Guards

Type guards is a mechanism of achieving type narrowing in TypeScript.

## in Operator Type Narrowing

Given an object, one can check a key in this object to narrow its type.

https://www.udemy.com/course/learn-typescript/learn/lecture/32687128#overview

## Type Predicates Type Narrowing

Type predicates are a wonderful way to ensure that an object is of a specific type.
Type predicates are an example of a type narrowing.

https://www.udemy.com/course/learn-typescript/learn/lecture/32687134#overview
https://master.dev/courses/typescript-v4/type-guards/
