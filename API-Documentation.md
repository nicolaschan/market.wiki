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
  taxExempt: Boolean,
  isMoneySource: Boolean,
  isMoneyVoid: Boolean
}
```
---
- **GET** `/api/buy` Returns items for sale

Options:

`?limit=<number>` Limit the number of items returned

`?skip=<number>` Number of items to skip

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

`?skip=<number>` Number of items to skip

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

`?skip=<number>` Number of users to skip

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

`?skip=<number>` Number of transactions to skip

Returns:
```js
[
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
```
---
- **GET** `/api/receipts` Returns the current user's receipts

Options:

`?limit=<number>` Limit the number of receipts returned

`?skip=<number>` Number of receipts to skip

Returns:
```js
[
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
```
---
# POST Requests
All post requests (except signin) receive a response in the format of
```js
{
  success: Boolean,
  message: String // Message is not always provided
}
```
---
- **POST** `/api/signin` Sign in to an account

Data to send:
```js
{
  username: String, // Username or #BankID (Bank ID is specified by beginning with a #)
  password: String
}
```
---
- **POST** `/api/send` Send money to another user

Data to send:
```js
{
  amount: Number,
  to: String, // Username or #BankID (Bank ID is specified by beginning with a #)
  memo: String
}
```