
# Update User Name Response

Represents the response returned after updating a user's legal name.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains response header and a list of response details describing the outcome of the name update operation, including status codes and messages.
Used to confirm the result of a legal name change request and provide any relevant status or error information.

## Structure

`UpdateUserNameResponse`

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

