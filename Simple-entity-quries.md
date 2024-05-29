You can fetch a single node or multiple nodes of the same type using a simple object query.

For Example:

```graphql
query {
  Human(id: 1) { name }
}
```

Will return:

```
Human: {
  name: "Luke Skywalker"
}
```