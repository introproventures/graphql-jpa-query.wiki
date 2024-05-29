You can fetch aggregations on entity fields/relationship groups using an aggregation query.

The name of the aggregate field is of the form `aggregate` as part of the select queryr

The currently supported aggregation functions are count. Aggregation support for other functions sum, avg, max, min, etc. will be added soon.

## Fetch aggregated data of an object

```graphql
{
  Books {
    aggregate {
      count
    }
  }
}
```

```json
{
  "data": {
    "Books": {
      "aggregate": {
        "count": 5
      }
    }
  }
}
```

