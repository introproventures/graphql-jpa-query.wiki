You can fetch a single node using a simple object query.

For Example:

```graphql
query {
  Human(id: "1000") { name }
}
```

Will return:

```json
{
  "data": {
    "Human": {
      "name": "Luke Skywalker"
    }
  }
}
```