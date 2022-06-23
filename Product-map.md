This the graphQL API request to get all product of the province of Luxembourg

```graphql
{
  products(query: {
    owner: {
      place: {
        withinAreas_in: {code: "BE-WLX"}
      }
    }
  }) {
    name
    owner {
      place {
        withinAreas {
          types
          code
          name
        }
      }
    }
  }
}
```