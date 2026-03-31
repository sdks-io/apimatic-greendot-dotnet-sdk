
# Generate Token Name Response

Represents the response returned after generating token name suggestions.
Contains a list of suggested token names for use in account or payment operations.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GenerateTokenNameResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Suggestedtokenlist` | `List<string>` | Optional | The list of suggested token names generated for the operation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "suggestedtokenlist": [
    "suggestedtokenlist4"
  ],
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

