
# Update Interest Rate Tier Response Error Exception

Represents the response returned after updating an interest rate tier.
Contains details about the updated interest rate tier, including identifiers, dates, and APY.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`UpdateInterestRateTierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTierIdentifier` | `string` | Optional | Gets or sets the unique identifier for the interest rate tier. |
| `InterestRateTier` | `string` | Optional | Gets or sets the name or code of the interest rate tier. |
| `InterestYieldStartDate` | `string` | Optional | Gets or sets the start date for the interest yield, in ISO 8601 format (yyyy-MM-dd). |
| `InterestYieldEndDate` | `string` | Optional | Gets or sets the end date for the interest yield, in ISO 8601 format (yyyy-MM-dd). |
| `Apy` | `string` | Optional | Gets or sets the annual percentage yield (APY) for the interest rate tier. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "interestRateTierIdentifier": "interestRateTierIdentifier2",
  "interestRateTier": "interestRateTier8",
  "interestYieldStartDate": "interestYieldStartDate4",
  "interestYieldEndDate": "interestYieldEndDate0",
  "apy": "apy4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

