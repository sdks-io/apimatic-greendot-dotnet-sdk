
# Create Token Identifier Response Error Exception

Represents the response returned after creating a token identifier.
Contains resource identifiers and detailed token/user information.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`CreateTokenIdentifierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Resourceid` | `string` | Optional | The unique resource identifier associated with the created token. |
| `Externalresource` | `string` | Optional | An external resource identifier or context related to the token. |
| `Identifier` | [`IdentifierData`](../../doc/models/identifier-data.md) | Optional | Represents token and user identification details for a response.<br>Contains token name, user names, contact info, account and payment instrument identifiers, and additional metadata.<br>Used in token-related responses to provide comprehensive identification and context. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "resourceid": "resourceid8",
  "externalresource": "externalresource0",
  "identifier": {
    "tokenname": "tokenname2",
    "firstname": "firstname0",
    "lastname": "lastname6",
    "phone": "phone2",
    "email": "email4"
  },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

