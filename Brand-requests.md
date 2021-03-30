# Brand requests

```graphql
mutation createBrand($createBrand: BrandCreateSchema!) {
  createBrand(brand: $createBrand) {
    _id
  }
}
```
```graphql
mutation updateBrand($updateBrand: BrandUpdateSchema!) {
  updateBrand(brand: $updateBrand) {
    _id
  }
}
```
```graphql
query getBrands {
  getBrands {
    _id
  }
}
```
```graphql
query getBrand($idBrand: Float!) {
  getBrand(idBrand: $idBrand) {
    _id
  }
}
```
```graphql
query getMyCurrentBrand {
  me {
    currentBrand {
      _id
    }
  }
}
```
```graphql
query getAllBrandsLinkedWithMyAccount {
  me {
    brands {
      _id
    }
  }
}
```