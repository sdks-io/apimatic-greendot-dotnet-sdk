
# Business Info Response

Represents the response returned after retrieving business information for an account.
Used to indicate the outcome of a business information retrieval operation.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`BusinessInfoResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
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

