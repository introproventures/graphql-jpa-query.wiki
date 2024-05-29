You can fetch multiple nodes of the same type using a simple object query.

For Example:

```graphql
query {
  Humans {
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
    "Humans": {
      "select": [
        {
          "name": "Luke Skywalker"
        },
        {
          "name": "Darth Vader"
        },
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        },
        {
          "name": "Wilhuff Tarkin"
        }
      ]
    }
  }
}
```