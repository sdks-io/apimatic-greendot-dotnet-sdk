
# Delete Interest Rate Tier Response Error Exception

Represents the response returned after deleting an interest rate tier.
Contains details about the deleted interest rate tier, including identifiers, dates, APY, and status.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`DeleteInterestRateTierResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTierIdentifier` | `string` | Optional | Gets or sets the unique identifier for the interest rate tier that was deleted. |
| `InterestRateTier` | `string` | Optional | Gets or sets the name or code of the interest rate tier that was deleted. |
| `InterestYieldStartDate` | `string` | Optional | Gets or sets the start date for the interest yield period of the deleted tier, in ISO 8601 format (yyyy-MM-dd). |
| `InterestYieldEndDate` | `string` | Optional | Gets or sets the end date for the interest yield period of the deleted tier, in ISO 8601 format (yyyy-MM-dd). |
| `Apy` | `string` | Optional | Gets or sets the annual percentage yield (APY) associated with the deleted interest rate tier. |
| `IsActive` | `bool?` | Optional | Gets or sets a value indicating whether the interest rate tier was active at the time of deletion. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "interestRateTierIdentifier": "interestRateTierIdentifier0",
  "interestRateTier": "interestRateTier6",
  "interestYieldStartDate": "interestYieldStartDate8",
  "interestYieldEndDate": "interestYieldEndDate8",
  "apy": "apy6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

