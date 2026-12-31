# FastAPI

## Sync Handlers

Sync function are run in a thread pool when a request arrives.

## Middlewares

FastAPI runs middlewares in a LIFO manner:
the last registered middleware will be executed first.

## Testing

`AsyncClient` while testing does not work as expected with FastAPI's lifespan.
