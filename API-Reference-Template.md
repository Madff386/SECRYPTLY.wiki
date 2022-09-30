## Name of api method

description of api method

### Authentication

desrcibe authentication for this endpoint

### URL

`METHOD /path/to/endpoint`

### Request Body Parameters

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| param1 | `Type` | Describe param 1 | `true` |
| param2 | `Type` | Describe param 2 | `false` |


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
`expected status code`

#### Body
| Parameter | Type | Description |
| --- | --- | --- |
| return1 | `Type` | Describe the first return parameter |
| error | `String` | The error message see below |

### *Example Response*
```json
{
  "id": "63367bbe9c151db73e3add9f",
}
```

### Errors
| Response Code | Message | Description |
| --- | --- | --- |
| `return code` | `error message goes here` | Describe what this error means (optional if error messages is descriptive enough) |