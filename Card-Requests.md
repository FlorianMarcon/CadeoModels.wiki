# Card Requests
|         |              |
|---------|--------------|
| ADMIN   | Not allowed  |
| LAMBDA  | Not allowed  |
| SELLER  | Not allowed  |
## Get cards
|         |      |
|---------|---|
| ADMIN   |  Fetch all cards |
| LAMBDA  |  Fetch his cards |
| SELLER  |  Fetch cards spendable in his brands |

```graphql
query cards {
  getCards {
    _id
    creationDate
    amount
    amountRemainding
  }
}
```

## Get one card
|         |      |
|---------|---|
| ADMIN   |  Fetch one card |
| LAMBDA  |  Fetch his card |
| SELLER  |  Fetch card spendable in his brands |

```graphql
query card($idCard: Float!) {
  getCard(idCard: $idCard) {
    _id
    creationDate
    amount
    amountRemainding
  }
}
```

## Create a card

|         |              |
|---------|--------------|
| ADMIN   |  Not allowed |
| LAMBDA  |  Create a new card |
| SELLER  |  Not allowed|

```graphql
mutation createCard($paymentMethod: String!, $amount: Float!, $idBrand: Float!) {
  createCard(paymentMethod: $paymentMethod, amount: $amount, idBrand: $idBrand) {
    _id
    amount
    amountRemainding
  }
}

```
## Provide a card

|         |      |
|---------|---|
| ADMIN   |  Not allowed |
| LAMBDA  |  Provide money for a card already existing |
| SELLER  |  Not allowed |

```graphql
mutation buyForCard($idCard: Float!, $paymentMethod: String!, $amount: Float!) {
  buyForCard(idCard: $idCard, paymentMethod: $paymentMethod, amount: $amount) {
    _id
    amount
    amountRemainding
  }
}
```

## Create a purchase

|         |              |
|---------|--------------|
| ADMIN   |  Not allowed |
| LAMBDA  |  Start the process to use card |
| SELLER  |  Not allowed |
```graphql
mutation createCardPurchase($purchase: CardPurchaseCreateSchema!){
  createCardPurchase(purchase: $purchase) {
    _id
    creationDate
    expirationDate
    status
    store {
      _id
    }
    brand {
      _id
    }
  }
}
```

## Accept a card purchase

|         |              |
|---------|--------------|
| ADMIN   |  Not allowed |
| LAMBDA  |  Not allowed |
| SELLER  |  Accept the purchase |

```graphql
mutation acceptCardPurchase($idCardPurchase: Float!) {
  acceptCardPurchase(idCardPurchase: $idCardPurchase) {
    _id
    status
    expirationDate
    creationDate
  }
}
```

## Refuse a card purchase

|         |              |
|---------|--------------|
| ADMIN   |  Not allowed |
| LAMBDA  |  Not allowed |
| SELLER  |  Refuse the purchase |
```graphql
mutation refuseCardPurchase($idCardPurchase: Float!) {
  refuseCardPurchase(idCardPurchase: $idCardPurchase) {
    _id
    status
    expirationDate
    creationDate
  }
}
```

## Cancel a card purchase

|         |              |
|---------|--------------|
| ADMIN   |  Not allowed |
| LAMBDA  |  Cancel the purchase |
| SELLER  |  Not allowed |
```graphql
mutation cancelCardPurchase($idCardPurchase: Float!) {
  cancelCardPurchase(idCardPurchase: $idCardPurchase) {
    _id
    status
    expirationDate
    creationDate
  }
}
```