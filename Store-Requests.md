# Store Requests

```graphql
mutation createStore($createStore: StoreCreateSchema!) {
  createStore(store: $createStore) {
    _id
  }
}
```
```graphql
mutation updateStore($updateStore: StoreUpdateSchema!) {
  updateStore(store: $updateStore) {
    _id
  }
}
```
```graphql
query getStores {
  getStores {
    _id
  }
}
```
```graphql
query getStore($idStore: Float!) {
  getStore(idStore: $idStore) {
    _id
  }
}
```
```graphql
query getStoresOfMyCurrentBrand {
  me {
    currentBrand {
      stores {
        _id
      }
    }
  }
}
```
```graphql
query getBrandOfStore($idStore: Float!) {
  getStore(idStore: $idStore) {
    _id
    brand {
      _id
    }
  }
}
```