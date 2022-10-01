
# Authentication

## Authenticate

Authenticate with server using user credentials to get json web token

### Authentication

See request body

### URL

`POST /api/v1/auth`

### Request Body Parameters

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| email | `String` | User's email | `true` |
| password | `String` | User's password | `true` |


### *Example Request*
```javascript
await axios.post(
  serverAddress + '/auth',
  {
    email: "example@test.com",
    password: "abcdABCD123!",
  }
)
```

### Response

#### Status
`201`

#### Body
| Parameter | Type | Description |
| --- | --- | --- |
| accessToken | `String` | Json web token used to authenticate with other endpoints, access token is invalid after 1 hour so you need to use refresh token to get a new access token every hour |
| refreshToken | `String` | Token used to get new access token without supplying credentials again, invalid after 1 hour so you need to use to to get a new access token and refresh token every hour using `/auth/refresh` endpoint |
| error | `String` | The error message see below |

### *Example Response*
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR3cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2MzM2N2JiZTljMTUxZGI3M2UzYWRkOWYiLCJlbWFpbCI6ImV4YW1wbGVAdGVzdC5jb20iLCJwcm92aWRlciI6ImVtYWlsIiwibmFtZSI6InVuZGVmaW5lhdgsbmRlZmluZWQiLCJyZWZyZXNoS2V5IjoiUWp0cEFMVTJPUjJkNlZYR0xDNEFEUT09IiwiaWF0IjoxNjY0NTIwHga4LCJleHAiOjE2NjQ1NTY4MDh9.k5iOEqXO5PJUbI8-FwL-vUYDcDo8Wm-t5pPafO3szPg",
    "refreshToken": "MVFyMlpYOHlxUXpaZE1GQ21NRTE2NG5iUnRUMHBhYy8zTegMdmphUER1bFYybnVYcU5EaVRCV3drOTgwdUpTMzQwSTNiSWJLQ3MvaGtRWU9CMGZNWHa9PQ==",
}

```

### Errors
| Response Code | Message | Description |
| --- | --- | --- |
| `400` | `Missing email field` |
| `400` | `Missing password field` |
| `400` | `Missing email and password fields` |
| `400` | `Invalid password` | Password is not correct |
| `404` | null | No user exists with that email |

## Refresh Authentication

Get new json web token using refresh token with the need to use user credentials

### Authentication

`Authorization` header must be set to `Bearer ${accessToken}`


### URL

`POST /api/v1/auth/refresh`

### Request Body Parameters

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| refresh_token | `String` | Refresh token from `/auth` endpoint that is still valid | `true` |

### *Example Request*
```javascript
await axios.post(
  serverAddress + '/auth/refresh',
  {
    refresh_token: "MVFyMlpYOHlxUXpaZE1GQ21NRTE2NG5iUnRUMHBhYy8zTegMdmphUER1bFYybnVYcU5EaVRCV3drOTgwdUpTMzQwSTNiSWJLQ3MvaGtRWU9CMGZNWHa9PQ==",
  },
  {
    headers: {
      Authorization: "Bearer eyJhbGciOiJIUzI1NiIsInR3cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2MzM2N2JiZTljMTUxZGI3M2UzYWRkOWYiLCJlbWFpbCI6ImV4YW1wbGVAdGVzdC5jb20iLCJwcm92aWRlciI6ImVtYWlsIiwibmFtZSI6InVuZGVmaW5lhdgsbmRlZmluZWQiLCJyZWZyZXNoS2V5IjoiUWp0cEFMVTJPUjJkNlZYR0xDNEFEUT09IiwiaWF0IjoxNjY0NTIwHga4LCJleHAiOjE2NjQ1NTY4MDh9.k5iOEqXO5PJUbI8-FwL-vUYDcDo8Wm-t5pPafO3szPg",
    }
  }
)
```

### Response

#### Status
`201`

#### Body
| Parameter | Type | Description |
| --- | --- | --- |
| accessToken | `String` | Json web token used to authenticate with other endpoints, access token is invalid after 1 hour so you need to use refresh token to get a new access token every hour |
| refreshToken | `String` | Token used to get new access token without supplying credentials again |
| error | `String` | The error message see below |

### *Example Response*
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR3cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2MzM2N2JiZTljMTUxZGI3M2UzYWRkOWYiLCJlbWFpbCI6ImV4YW1wbGVAdGVzdC5jb20iLCJwcm92aWRlciI6ImVtYWlsIiwibmFtZSI6InVuZGVmaW5lhdgsbmRlZmluZWQiLCJyZWZyZXNoS2V5IjoiUWp0cEFMVTJPUjJkNlZYR0xDNEFEUT09IiwiaWF0IjoxNjY0NTIwHga4LCJleHAiOjE2NjQ1NTY4MDh9.k5iOEqXO5PJUbI8-FwL-vUYDcDo8Wm-t5pPafO3szPg",
    "refreshToken": "MVFyMlpYOHlxUXpaZE1GQ21NRTE2NG5iUnRUMHBhYy8zTegMdmphUER1bFYybnVYcU5EaVRCV3drOTgwdUpTMzQwSTNiSWJLQ3MvaGtRWU9CMGZNWHa9PQ==",
}

```

### Errors
| Response Code | Message | Description |
| --- | --- | --- |
| `401` | null | No Authorazation: Bearer field |
| `403` | null | Access token invalid |
| `400` | `need to pass refresh_token field` | Refresh token field doesn't exist is request body |
| `400` | `Invalid refresh token` |


# Messages

# Resources 

# Users

## Create User

Creates a user given user data

### Authentication

None

### URL

`POST /api/v1/users`

### Request Body Parameters

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| email | `String` | The email of the new user | `true` |
| password | `String` | The password of the new user | `true` |
| username | `String` | The username of the new user | `true` |
| firstName | `String` | The first name of the new user | `false` |
| lastName | `String` | The last name of the new user | `false` |
| phone | `String` | The phone number of the new user | `false` |
| pubkey | `String` | The new user's public key for other users to send them messages | `false` |


### *Example Request*
```javascript
await axios.post(
  serverAddress + '/api/v1/users',
  {
    email: "example@test.com",
    username: "example",
    password: "abcdABCD123!",
  }
)
```

### Response

#### Status
`201`

#### Body
| Parameter | Type | Description |
| --- | --- | --- |
| id | `String` | The unique user id of the created user |
| error | `String` | The error message see below |
| field | `String` | The field the error is linked to, can be `password`, `email` or `username`|

### *Example Response*
```json
{
  "id": "63367bbe9c151db73e3add9f",
}
```

### Errors
| Response Code | Message | Field | Description |
| --- | --- | --- | --- |
| `400` | `Email already in use` | `email` |
| `400` | `That username is already taken` | `username` |
| `400` | `need password, username, email to create user` | null |
| `400` | `Username must use alphanumeric characters` | `username` |
| `400` | `Username max 25 characters` | `username` |
| `400` | `Invalid email address` | `email` |
| `400` | `Invalid public key` | null | Public key is not a valid length |
| `400` | `Invalid phone number` | null | Phone number isn't a valid mobile, local or international number |
| `400` | `Password must contain at least one lowercase letter` | `password` |
| `400` | `Password must contain at least one uppercase letter` | `password` |
| `400` | `Password must contain at least one number` | `password` |
| `400` | `Password must contain at least one special character` | `password` |
| `400` | `Password must be at least 12 characters` | `password` |
| `400` | `Password too long` | `password` | Password is longer than 200 characters |