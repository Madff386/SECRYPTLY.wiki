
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
| firstName | `String` | The first name of the new user | `false` |
| lastName | `String` | The last name of the new user | `false` |
| password | `String` | The password of the new user | `true` |
| phone | `String` | The phone number of the new user | `false` |
| pubkey | `String` | The new user's public key for other users to send them messages | `false` |
| username | `String` | The username of the new user | `true` |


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

### Response Body Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| id | String | The unique user id of the created user |

### *Example Response*
```json
{
  "id": "63367bbe9c151db73e3add9f"
}
```

