
# Update Affiliate Settlement Response

Represents the response for updating an affiliate settlement.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to convey the outcome of an affiliate settlement update operation, including status codes and error details.

## Structure

`UpdateAffiliateSettlementResponse`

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
    }
  ]
}
```

