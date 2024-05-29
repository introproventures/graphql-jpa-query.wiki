Using variables
In order to make a query re-usable, it can be made dynamic by using variables.

Example: Fetch an author by their authors id:

```graphql
query booksByAuthorId($authorId: Long!) {
  Books(
    where: { author: {id: {EQ: $authorId  } } }
  ) {
    select {
      id
      title
    }
  }
}
```

Variables:
```json
{
  "authorId": 1
}
```

Result:

```json
{
  "data": {
    "Books": {
      "select": [
        {
          "id": 2,
          "title": "War and Peace"
        },
        {
          "id": 3,
          "title": "Anna Karenina"
        }
      ]
    }
  }
}
```