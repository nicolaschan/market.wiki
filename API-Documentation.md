# GET Requests
- **GET** `/api/user` Returns information about the current user's account

Options: 

`?fields=<comma separated field names>` Get only specified fields

Returns:
```js
{
  username: String,
  bankid: String,
  balance: Number,
  tagline: String,
  taxRate: Number,
  isAdmin: Boolean,
  trusted: Boolean,
  taxExempt: Boolean
}
```
---
- **GET** `/api/buy` Returns items for sale

Options:

`?limit=<number>` Limit the number of items returned

Returns:
```js
[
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
```
---
- **GET** `/api/items` Returns your items
Options:

`?limit=<number>` Limit the number of items returned

Returns:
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
---
- **GET** `/api/users` Returns a list of users
Options:

`?limit=<number>` Limit the number of users returned

Returns:
```js
[
  {
    id: String,
    username: String,
    bankid: String,
    tagline: String,
    balance: Number,
    taxExempt: Boolean
  }
]
```
---
- **GET** `/api/transactions` Returns the current user's transactions
Options:

`?limit=<number>` Limit the number of transactions returned

Returns:
```js
{
  transactions: [
    from: {
      username: String,
      bankid: String
    },
    to: {
      username: String,
      bankid: String
    },
    amount: Number,
    memo: String,
    date: String,
    generated: Boolean
  ]
}
```
---
- **GET** `/api/receipts` Returns the current user's receipts
Options:

`?limit=<number>` Limit the number of receipts returned

Returns:
```js
{
  receipts: [
    {
      id: String,
      proof: String,
      buyer: {
        username: String,
        bankid: String
      },
      seller: {
        username: String,
        bankid: String
      },
      date: String,
      item: {
        name: String,
        quantity: Number,
        description: String,
        instructions: String
      }
    }
  ]
}
```
---
- **POST** `/api` Purchase an item from the market

Data to send:
```js
{
  page: 'buy',
  data: {
    item: {
      id: String
    },
    quantity: Number
  }
}
```
Response:
```js
{
  success: Boolean,
  message: String
}
```
---
# POST Requests
- **POST** `/api` Send money to another user

Data to send:
```js
{
  page: 'send',
  data: {
    payment: {
      amount: Number,
      to: String,
      memo: String
    }
  }
}
```
Response:
```js
{
  success: Boolean,
  message: String
}
```