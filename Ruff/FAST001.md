Pattern: FastAPI route with redundant `response_model` argument

Issue: -

## Description

Checks for FastAPI routes that use the optional `response_model` parameter
with the same type as the return type.

FastAPI routes automatically infer the response model type from the return
type, so specifying it explicitly is redundant.

The `response_model` parameter is used to override the default response
model type. For example, `response_model` can be used to specify that
a non-serializable response type should instead be serialized via an
alternative type.

For more information, see the [FastAPI documentation](https://fastapi.tiangolo.com/tutorial/response-model/).

## Examples

Example of **incorrect** code:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str


@app.post("/items/", response_model=Item)
async def create_item(item: Item) -> Item:
    return item
```

Example of **correct** code:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str


@app.post("/items/")
async def create_item(item: Item) -> Item:
    return item
```

## Further Reading

* [Ruff - fast-api-redundant-response-model (FAST001)](https://docs.astral.sh/ruff/rules/fast-api-redundant-response-model/)
