
# Get Purse Interest Rate Tiers Response Error Exception

Represents the response containing a list of purse interest rate tiers.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata and details.

*This model accepts additional fields of type object.*

## Structure

`GetPurseInterestRateTiersResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurseInterestRateTiers` | [`List<PurseInterestRateTier>`](../../doc/models/purse-interest-rate-tier.md) | Optional | Gets or sets the array of purse interest rate tiers associated with the response.<br>Each item contains details about a specific purse's interest rate tier. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "purseInterestRateTiers": [
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "Primary",
      "interestRateTierIdentifier": "interestRateTierIdentifier6",
      "interestRateTier": "interestRateTier2",
      "interestYieldStartDate": "interestYieldStartDate8"
    }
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

