This is the API that enables the product auction.

* Given a region (in this case the product catalog owner postal code needs to be in a range of values)
* Given a product category (can only be queried by _id so far)
* Given an offer price (in this case lower than 10€)

find all catalog items (a catalog item is the way for a shop to define I'm selling this product) **availabilities** (inventory items) and **offers**


The graphQL query

```graphql
{
  catalogItems(query: {AND: [
    {product: {
      categories: {
        _id_in: ["624b077fa2bd8032f38d82a2"],
      }
    }},
    {offers: {
      price: {
        value_lte: 10,
        currency: {
          code: "EUR"
        }
      }
    }},
    {
      catalog: {
        owner: {
          workspace: {
            place: {
              address: {
                postalCode_in: ["6850"]
              }
            }
          }
        }
      }
    }
  ]}) {
    catalog {
      owner {
        workspace {
          name
        }
      }
    }
    product {
      name
    }
    offers {
      price {
        value
        currency {
          code
        }
      }
    }
    inventoryItems {
      quantity {
        value
        unit {
          code
        }
      }
    }
  }
}
```

response

```json
{
  "data": {
    "catalogItems": [
      {
        "catalog": {
          "owner": {
            "workspace": {
              "name": "Entreprise démo"
            }
          }
        },
        "inventoryItems": [
          {
            "quantity": {
              "unit": {
                "code": "KGM"
              },
              "value": 10
            }
          }
        ],
        "offers": [
          {
            "price": {
              "currency": {
                "code": "EUR"
              },
              "value": 3.4
            }
          }
        ],
        "product": {
          "name": "Baby carrots"
        }
      }
    ]
  }
}
```