
# Create Dispute Token Response

Represents the response returned after creating a dispute token.
Contains access token details, token type, expiration, and scope information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`CreateDisputeTokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Optional | The access token generated for the dispute operation. |
| `TokenType` | `string` | Optional | The type of token issued. |
| `ExpiresIn` | `int?` | Optional | The number of seconds until the access token expires. |
| `Scope` | `string` | Optional | The scope of access granted by the token. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accessToken": "accessToken4",
  "tokenType": "tokenType2",
  "expiresIn": 38,
  "scope": "scope6",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

