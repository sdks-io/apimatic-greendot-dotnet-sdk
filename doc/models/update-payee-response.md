
# Update Payee Response

Update Payee Response – Contains the result of a payee update operation.
Used to confirm the outcome of updating an existing payee, including response metadata and any status or error details.
Inherits standard response header and response details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`UpdatePayeeResponse`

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

