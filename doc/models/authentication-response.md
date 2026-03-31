
# Authentication Response

Represents the response returned after a successful authentication.
Contains access token, token type, expiration, and scope.

## Structure

`AuthenticationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Optional | The access token issued to the client. |
| `TokenType` | `string` | Optional | The type of token issued (e.g., "Bearer"). |
| `ExpiresIn` | `int?` | Optional | The lifetime in seconds of the access token. |
| `Scope` | `string` | Optional | The scope of the access token. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "access_token": "access_token2",
  "token_type": "token_type2",
  "expires_in": 26,
  "scope": "scope2",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

