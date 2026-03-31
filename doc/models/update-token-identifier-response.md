
# Update Token Identifier Response

Represents the response returned after updating a token identifier.
Contains the updated token name and the status of the update operation.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`UpdateTokenIdentifierResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TokenName` | `string` | Optional | The updated token name after the operation. |
| `Status` | `string` | Optional | The status of the update operation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "tokenName": "tokenName6",
  "status": "status4",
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

