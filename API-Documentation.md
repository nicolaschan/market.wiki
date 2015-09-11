- **GET** `/api?page=navbar` Returns information about your account
```js
{
  username: String,
  balance: Number,
  taxRate: Number,
  isAdmin: Boolean
}
```
---
- **GET** `/api?page=buy` Returns items for sale
```js
{
  items: [
    {
      id: String,
      owner: String,
      name: String,
      description: String,
      price: Number,
      quantity: Number,
      image: String,
      forSale: Boolean,
      quicklink: String
    }
  ]
}
```
---
- **GET** `/api?page=sell` Returns your items
```js
[
  {
    id: String,
    owner: String,
    name: String,
    description: String,
    price: Number,
    quantity: Number,
    instructions: String,
    image: String,
    forSale: Boolean,
    quicklink: String
  }
]
```