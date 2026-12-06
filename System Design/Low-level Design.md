# API Design

## HTTP REST API

### Overview

One of the biggest advantages of having API is loose coupling:
you don' need to know the internal implementation of a service you are communicating with.

### Asynchronous Responses

Sometimes a client requests some long-running operation.
In this case, you might return a response which contains a URI to the status endpoint:
`/api/v1/order/<id>/status`.

### Partial Responses

Partial Responses may be used to stream large files.
https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design

### HATEOAS

HATEOAS stands for hypermedia as the engine of the application state.
The idea of HATEOAS is to serve an entity with a set of links to other related entities.
See "Microservices API", 4.3 Hypermedia as the engine of application state,
for serious disadvantages of HATEOAS.

### PATCH requests

There is a specification on how to create a JSON PATCH request:
https://www.rfc-editor.org/info/rfc6902/

See "Microservices API", 4.5 Structured resource URLs with HTTP methods.

## Specifications

Spec-driven development is useful for:

* AI agents.
* Mock (fake) servers.

        Mock servers allow you to serve fake data.
        Clients can starts consume your API while you are developing the backend.

https://github.com/APIs-guru/graphql-faker
See "Microservices API", 9.1 Running a GraphQL mock server.

## OpenAPI specification

OpenAPI uses JSON schema to describe API entities.
See "Microservices API", chapter Documenting REST APIs with OpenAPI.

## Schema extra fields

One might want to ensure that extra fields are prohibited in validation models.
If they are, JSON schema also has to be updated to reflect these changes to the API consumers.

## Hexagonal Architecture

Hexagonal Architecture is also known as the architecture of ports and adapters.
The premise is this: there is a core business logic to which you connects adapters,
which help you to communicate with external components.

Adapters are connected to the business logic through ports, which are interfaces.

There is nothing specific about a hexagon:
the idea is that core business logic lies at the center, and you connect adapters to it.
In this sense, it could have been named pentagonal, octagonal, etc.

See "Microservices API", 7.1 Hexagonal architectures for microservices.
https://alistair.cockburn.us/hexagonal-architecture

## The Repository Pattern

A repository separates a business logic from a specific data source.
That is, repository provides a list interface: get, add, delete, and no commit is present.
The repository pattern maintains an important constraint: a repository never commits data itself.

A repository returns data in business logic models, and not in ORM models.
So, if an ORM or a data source is changed, no business logic has to be changed,
since the same business logic models will be used.

See "Microservices API", 7.4.2 Implementing the repository pattern.

## The Unit of Work Pattern

The Unit of Work pattern resembles a database transaction,
and is a piece of logic which is responsible for committing changes within a database session.

See "Microservices API", 7.6 Implementing the unit of work pattern.

## One-to-one Correspondences

In your application, you want to decouple database model from business layer model.
Suppose a database model has been updated with some new information.
How do you reflect these changes in a business layer model?

One solution is to use a database model encapsulation into a business layer model.

See "Microservices API", 7.7 Integrating the API layer and the service layer.

## An example of a hexagonal approach

See "Microservices API", 7.7 Integrating the API layer and the service layer.
See "Microservices API"'s GitHub repo for a concrete implementation.

    @app.post("/orders/{order_id}/pay", response_model=GetOrderSchema)
    def pay_order(order_id: UUID):
        try:
            with UnitOfWork() as unit_of_work:
                repo = OrdersRepository(unit_of_work.session)
                orders_service = OrdersService(repo)
                order = orders_service.pay_order(order_id=order_id)
                unit_of_work.commit()
            return order.dict()
        except OrderNotFoundError:
            raise HTTPException(
                status_code=404, detail=f"Order with ID {order_id} not found"
            )

Note that in the listing above, `order` variable is not an ORM model,
but a business model which has a one-to-one correspondence with an ORM model.

## SOAP

All information is passed in an XML document.

## RPC

Some application-level procedures access external resources over HTTP (usually).

## Under and Over Data Fetching

Make sure not to send more data than necessary.
That where GraphQL or pagination might come into play.

See "Microservices API", 4.7.2 HTTP payload design patterns, for an example of under fetching.

## GraphQL

### Overview

A server creates a data schema using Schema Definition Language (SDL).
A client postulates what subset of data it needs in a GraphQL query.
A GraphQL server is responsible for a GraphQL query handling.
Usually, GraphQL calls happen through HTTP protocol.

### GraphQL resolvers

In GraphQL, resolvers are entities which are invoked by a GraphQL server to handle queries.
Resolvers produce actual values for types or attributes.

See "Microservices API", 10.3 Introducing Ariadne.

### GraphQL Scalar Types

* String.
* Int.
* Float.
* Boolean.
* ID.

      ID is technically a string, but GraphQL ensures its uniquness across objects.

All scalars are nullable by default, unless `!` is used.

See "Microservices API", 8.3.1 Creating property definitions with scalars.

### GraphQL Object Types

Object types allow you to represent your API entities.
See "Microservices API", 8.3.2 Modeling resources with object types.

### Custom Scalars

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

## Polling

Every `n` seconds a client sends a request to a server to see if data is available.

## Webhook

A client sends a request which contains a callback URL to which data should be sent.

## API Performance

* You can compress data you send over a network.
* Cache data client-side.
