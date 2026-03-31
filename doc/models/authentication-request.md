
# Authentication Request

Represents a request to authenticate a user.
Contains grant type, scope, and authorization header for authentication.

## Structure

`AuthenticationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GrantType` | `string` | Optional | The OAuth grant type (e.g., "password", "client_credentials"). |
| `Scope` | `string` | Optional | The requested scope for the authentication (e.g., "openid profile"). |

## Example (as JSON)

```json
{
  "grant_type": "grant_type6",
  "scope": "scope8"
}
```

