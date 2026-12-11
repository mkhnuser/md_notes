# Closures

## nonlocal and global

Understand: you can always mutate mutable data types: `list`, `dict`, etc.
You only need `nonlocal` or `global` only to reassign values to variables.

## nonlocal and global caveats

```
def new_collection(initial_docs: list[str]) -> Callable:
    docs_copy = initial_docs.copy()
    def add_doc(doc: str) -> list[str]:
        docs_copy.append(doc)
        return docs_copy
    return add_doc
```

Note that in the example above,
you don't need the `nonlocal` and `global` keywords since simply mutate mutable types.
