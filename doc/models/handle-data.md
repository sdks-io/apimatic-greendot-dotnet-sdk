
# Handle Data

Represents user handle and display information for identity, lookup, or display purposes.
Contains the user's unique handle, first name, last name, and username.
Used to transfer or present user identity data in data transfer operations, APIs, or UI contexts.

## Structure

`HandleData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Handle` | `string` | Optional | The unique user handle, used for identification or lookup. |
| `FirstName` | `string` | Optional | The user's first name. |
| `LastName` | `string` | Optional | The user's last name. |
| `UserName` | `string` | Optional | The user's username, which may be used for login or display purposes. |

## Example (as JSON)

```json
{
  "handle": "handle4",
  "firstName": "firstName6",
  "lastName": "lastName2",
  "userName": "userName0"
}
```

