# JavaScript Data Model

## Data Types

There are 7 primitive data types and only one a non-primitive data type.
Everything that's not a primitive is the non-primitive type:
objects, arrays, functions, dates, sets, maps.

## Variables are references

When a variable is created, you create a reference to its value.

## Primitive Data Types

* String.
* Number.
* BigInt.
* Boolean.
* Undefined.
* Null.
* Symbol.

Primitive data types are always passed by value: an actual copy is made.

## The non-primitive Data Type

* Object.

When the non-primitive data type is passed to a function, you pass a copy of a reference to it.

## Data Types Quirks

An old bug: `null` will have the non-primitive type.

    > typeof null
    'object'

Function are objects, though they are disguised:

    > function foobarbaz() {}
    undefined
    > typeof foobarbaz
    'function'

Arrays are objects:

    > typeof []
    'object'

## Objects

Objects are always compared by identity, and not by their inner content.
Observe: empty objects are always truthy.

## Arrays

Since arrays are non-primitive types, they are objects, and so notes on objects apply to them too:
`[1] === [1]` evaluates to false, since the identity is compared, and not content.

https://stackoverflow.com/questions/5048371/are-javascript-arrays-primitives-strings-objects

## Copies

There are two types of copies:

1. Shallow copies: just copies references to the non-primitive type.

        [...arr], {...obj}, etc.
        Object.assign({}, obj)

`Object.assign` is useful when you want to move properties to an already existing object:

        Object.assign(existingObj, obj)

2. Deep copies: recursively copies the non-primitive types.

        const objCopy = structuredClone(obj)
        const objCopy = JSON.parse(JSON.stringify(obj))
        const objCopy = _.cloneDeep(value) // from a lodash lib.

Ensure you handle a possible error:
circular references, non-primitive data types, etc. might prevent a successful copy.
