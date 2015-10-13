# GET Requests
- **GET** `/api/config` Returns information about the market's configuration

Options:

`?fields=<comma separated field names>` Get only specified fields

Returns:
```js
{
  title: String,
  footer: String,
  captcha_site_key: String
}
```
---
- **GET** `/api/user` Returns information about the current user's account

Options: 

`?fields=<comma separated field names>` Get only specified fields

Returns:
```js
{
  id: String,
  username: String,
  bankid: String,
  balance: Number,
  tagline: String,
  taxRate: Number,
  isAdmin: Boolean,
  trusted: Boolean,
  taxExempt: Boolean,
  isMoneyFactory: Boolean
}
```
---
- **GET** `/api/math/calculate-tax` Calculates the tax on a given amount

Options:

`?amount=Number` Amount to calculate tax for

Returns:
```js
Number
```
---
- **GET** `/api/buy` Returns a list of available items to buy

Options:

`?limit=Number` Get only certain number of fields
`?skip=Number` Skip a number of elements

Returns:
```js
[
  {
    _id: String,
    owner: String,
    name: String,
    price: Number,
    quantity: Number,
    image: String,
    forSale: Boolean,
    quicklink: String
  }
]
```
---
- **GET** `/api/items` Returns a list of the current user's items

Options:

`?limit=Number` Get only certain number of fields
`?skip=Number` Skip a number of elements

Returns:
```js
[
  {
    _id: String,
    owner: String,
    name: String,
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
- **GET** `/api/users` Returns a list of the registered users

Options:

`?limit=Number` Get only certain number of fields
`?skip=Number` Skip a number of elements

Returns:
```js
[
  {
    _id: String,
    username: String,
    bankid: String,
    balance: Number,
    tagline: String,
    taxExempt: Boolean
  }
]
```
---
- **GET** `/api/receipts` Returns a list of the current user's receipts

Options:

`?limit=Number` Get only certain number of fields
`?skip=Number` Skip a number of elements

Returns:
```js
[
  {
    _id: String,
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
- **GET** `/api/transactions` Returns a list of the current user's transactions

Options:

`?limit=Number` Get only certain number of fields
`?skip=Number` Skip a number of elements

Returns:
```js
[
  {
    _id: String,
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
  }
]
```
---
- **GET** `/api/quicklink` Returns a quicklink result

Options:

`?link=String` Quicklink ID

Returns:
```js
{
  item: {
    _id: String,
    owner: String,
    name: String,
    quantity: Number,
    instructions: String,
    image: String,
    forSale: Boolean,
    quicklink: String
  }
}
```