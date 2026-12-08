# GraphQL

## Overview

A server creates a data schema using Schema Definition Language (SDL).
A client postulates what subset of data it needs in a GraphQL query.
A GraphQL server is responsible for a GraphQL query handling.
Usually, GraphQL calls happen through HTTP protocol.

## GraphQL resolvers

In GraphQL, resolvers are entities which are invoked by a GraphQL server to handle queries.
Resolvers produce actual values for types or attributes.

See "Microservices API", 10.3 Introducing Ariadne.

## GraphQL Scalar Types

* String.
* Int.
* Float.
* Boolean.
* ID.

      ID is technically a string, but GraphQL ensures its uniquness across objects.

All scalars are nullable by default, unless `!` is used.

See "Microservices API", 8.3.1 Creating property definitions with scalars.

## GraphQL Object Types

Object types allow you to represent your API entities.
See "Microservices API", 8.3.2 Modeling resources with object types.

## Custom Scalars

One defines a custom scalar with a `scalar` keyword.

      scalar Datetime

      type Cake {
        id: ID!
        name: String!
        price: Float
        available: Boolean!
        hasFilling: Boolean!
        hasNutsToppingOption: Boolean!
        lastUpdated: Datetime!
      }

Then a custom scalar will be validated on a GraphQL server.

See "Microservcies API", 8.3.3 Creating custom scalars.
