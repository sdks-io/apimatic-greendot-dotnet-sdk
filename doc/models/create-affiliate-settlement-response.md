
# Create Affiliate Settlement Response

Represents the response for creating an affiliate settlement.
Contains the unique identifier for the created affiliate settlement.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`CreateAffiliateSettlementResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateSettlementIdentifier` | `string` | Optional | Gets or sets the unique identifier for the created affiliate settlement. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "affiliateSettlementIdentifier": "affiliateSettlementIdentifier4",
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

