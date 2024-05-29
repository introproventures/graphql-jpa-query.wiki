If multiple queries are part of the same request, they are executed sequentially, the individual responses are collated and returned together. You can fetch objects of different unrelated types in the same query.

## Run multiple top level queries in the same request

For example, fetch a list of authors and a list of books in the same query:

```graphql
query {
  Authors(where: {name: {EQ: "Leo Tolstoy"}}) {
    select {
      id
      name
    }
  }
  Books(where: {author: {name: {EQ: "Leo Tolstoy"}}}) {
    select {
      id
      title
    }
  }
}
```

```json
{
  "data": {
    "Authors": {
      "select": [
        {
          "id": 1,
          "name": "Leo Tolstoy"
        }
      ]
    },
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