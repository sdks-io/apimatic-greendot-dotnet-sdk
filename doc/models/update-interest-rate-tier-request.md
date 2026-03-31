
# Update Interest Rate Tier Request

Represents a request to update an interest rate tier for a specific account and purse.
Contains identifiers and interest rate tier details, as well as options for yield date management.

## Structure

`UpdateInterestRateTierRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTier` | `string` | Optional | Gets or sets the interest rate tier value to be applied.<br>Serialized as "interestRateTier" in the request payload. |
| `InterestYieldEndDate` | `string` | Optional | Gets or sets the end date for the interest yield, if applicable.<br>Serialized as "interestYieldEndDate" in the request payload. |
| `RemoveInterestYieldEndDate` | `bool?` | Optional | Gets or sets a value indicating whether the interest yield end date should be removed.<br>Serialized as "removeInterestYieldEndDate" in the request payload. |
| `InterestYieldStartDate` | `string` | Optional | Gets or sets the start date for the interest yield, if applicable.<br>Serialized as "interestYieldStartDate" in the request payload. |
| `AutoAlignStartDate` | `bool?` | Optional | Gets or sets a value indicating whether the start date should be automatically aligned.<br>Serialized as "autoAlignStartDate" in the request payload. |

## Example (as JSON)

```json
{
  "interestRateTier": "interestRateTier4",
  "interestYieldEndDate": "interestYieldEndDate8",
  "removeInterestYieldEndDate": false,
  "interestYieldStartDate": "interestYieldStartDate8",
  "autoAlignStartDate": false
}
```

