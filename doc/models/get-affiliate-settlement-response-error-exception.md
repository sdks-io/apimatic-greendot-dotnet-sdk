
# Get Affiliate Settlement Response Error Exception

Represents the response for retrieving affiliate settlement information.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the affiliate settlement data returned from the API.

*This model accepts additional fields of type object.*

## Structure

`GetAffiliateSettlementResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AffiliateSettlement` | [`AffiliateSettlement`](../../doc/models/affiliate-settlement.md) | Optional | Represents an affiliate settlement entity with status, frequency, rail, and related affiliate information.<br>Used in API responses to convey affiliate settlement details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "affiliateSettlement": {
    "affiliateSettlementIdentifier": "affiliateSettlementIdentifier4",
    "bankName": "bankName8",
    "description": "description2",
    "affiliateSettlementStatus": "Denied",
    "frequency": "Quarterly"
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

