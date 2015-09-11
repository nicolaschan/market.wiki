- **GET** `/api?page=navbar` Returns information about the current user's account (used in the navbar)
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
---
- **GET** `/api?page=profile` Returns information about the user's account (used in the profile page)
```js
{
  username: String,
  bankid: String,
  tagline: String
}
```
---
- **GET** `/api?page=find` Returns a list of users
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
- **GET** `/api?page=transactions` Returns the current user's transactions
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
- **GET** `/api?page=receipts` Returns the current user's receipts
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