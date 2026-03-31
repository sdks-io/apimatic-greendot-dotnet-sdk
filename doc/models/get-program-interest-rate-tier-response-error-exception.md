
# Get Program Interest Rate Tier Response Error Exception

Represents the response containing the interest rate and APY tiers for a program's products.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetProgramInterestRateTierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductInterestTierRateApys` | [`List<ProductInterestTierRateApy>`](../../doc/models/product-interest-tier-rate-apy.md) | Optional | Gets or sets the array of product interest tier rate and APY information.<br>Each entry represents the interest rate and APY details for a specific product tier. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "productInterestTierRateApys": [
    {
      "productCode": "productCode4",
      "purseType": "purseType8",
      "interestRateTier": "interestRateTier6",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z"
    },
    {
      "productCode": "productCode4",
      "purseType": "purseType8",
      "interestRateTier": "interestRateTier6",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z"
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

