You can fetch a single node using a simple object query.

For Example:

```graphql
query {
  Author(id: 1) {
    name
  }
}
```

Will return:

```json
{
  "data": {
    "Author": {
      "name": "Leo Tolstoy"
    }
  }
}
```