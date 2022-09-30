
# Authentication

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
| id | String | The unique user id of the created user |
| error | String | The error message see below |
| field | String | The field the error is linked to, can be `password`, `email` or `username`|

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
| `400` | `need password, username, email to create user` | N/A |
| `400` | `Username must use alphanumeric characters` | `username` |
| `400` | `Username max 25 characters` | `username` |
| `400` | `Invalid email address` | `email` |
| `400` | `Invalid public key` | N/A | Public key is not a valid length |
| `400` | `Invalid phone number` | N/A | Phone number isn't a valid mobile, local or international number |
| `400` | `Password must contain at least one lowercase letter` | `password` |
| `400` | `Password must contain at least one uppercase letter` | `password` |
| `400` | `Password must contain at least one number` | `password` |
| `400` | `Password must contain at least one special character` | `password` |
| `400` | `Password must be at least 12 characters` | `password` |
| `400` | `Password too long` | `password` | Password is longer than 200 characters |

