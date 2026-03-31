
# Create Dispute Token Response Error Exception

Represents the response returned after creating a dispute token.
Contains access token details, token type, expiration, and scope information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`CreateDisputeTokenResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Optional | The access token generated for the dispute operation. |
| `TokenType` | `string` | Optional | The type of token issued. |
| `ExpiresIn` | `int?` | Optional | The number of seconds until the access token expires. |
| `Scope` | `string` | Optional | The scope of access granted by the token. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accessToken": "accessToken0",
  "tokenType": "tokenType2",
  "expiresIn": 30,
  "scope": "scope0",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

