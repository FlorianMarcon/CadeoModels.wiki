# User requests

## Get all users
|         |              |
|---------|--------------|
| ADMIN   | Get the list of all users  |
| LAMBDA  | Not allowed  |
| SELLER  | Not allowed  |

The argument **$filter** is optional but will be usefull to don't fetch all the database at each request.

```graphql
query users($filters: UsersFilterInput) {
  users(filters: $filters) {
    _id
    lastname
    firstname
    email
  }
}
```

## Create an user
```graphql
mutation createUser($createUser: UserCreateSchema!) {
  createUser(user: $createUser) {
    _id
    firstname
    lastname
    role
    email
  }
}
```
## Authentication
```graphql
mutation login($authentication: UserLoginSchema!) {
  login(authentication: $authentication) {
    _id
    role
  }
}
```
# Get your information
```graphql
query me {
  me {
    _id
    email
    role
  }
}
```
# Update user profile
```graphql
mutation updateUser($updateUser: UserUpdateSchema!) {
  updateUser(user: $updateUser){
    _id
    role
    email
  }
}
```