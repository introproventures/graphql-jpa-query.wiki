You can fetch multiple nodes of the same type using a simple object query.

For Example:

```graphql
query {
  Authors {
    select {
      name
    }
  }
}
```

Will return:

```json
{
  "data": {
    "Authors": {
      "select": [
        {
          "name": "Leo Tolstoy"
        },
        {
          "name": "Anton Chekhov"
        },
        {
          "name": "Igor Dianov"
        }
      ]
    }
  }
}
```