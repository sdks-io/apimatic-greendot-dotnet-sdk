
# Get Product Interest Rate Tier Response Error Exception

Represents the response containing a collection of product interest rate tiers.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to return interest rate tier information for a specific product.

*This model accepts additional fields of type object.*

## Structure

`GetProductInterestRateTierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductInterestRateTiers` | [`List<ProductInterestRateTier>`](../../doc/models/product-interest-rate-tier.md) | Optional | Gets or sets the array of product interest rate tiers associated with the product.<br>Each item contains details about a specific interest rate tier, including rates, dates, and balance thresholds. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "productInterestRateTiers": [
    {
      "purseType": "purseType4",
      "interestRateTier": "interestRateTier8",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "APY": 167.94
    },
    {
      "purseType": "purseType4",
      "interestRateTier": "interestRateTier8",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "APY": 167.94
    },
    {
      "purseType": "purseType4",
      "interestRateTier": "interestRateTier8",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "APY": 167.94
    }
  ],
  "responseDetails": [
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

