
# Add Interest Rate Tier Request

Represents a request to add a new interest rate tier to an account or purse.
Contains details about the interest rate tier, associated account and purse identifiers,
and options for interest yield start date and auto-alignment.

## Structure

`AddInterestRateTierRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestRateTier` | `string` | Required | Gets or sets the interest rate tier to be added.<br>This value is required. |
| `InterestYieldStartDate` | `string` | Optional | Gets or sets the start date for interest yield calculation, in ISO 8601 format (yyyy-MM-dd).<br>Optional. If not provided, the system may determine the start date automatically. |
| `AutoAlignStartDate` | `bool?` | Optional | Gets or sets a value indicating whether the interest yield start date should be auto-aligned.<br>Optional. If true, the system will automatically align the start date. |

## Example (as JSON)

```json
{
  "interestRateTier": "interestRateTier6",
  "interestYieldStartDate": "interestYieldStartDate2",
  "autoAlignStartDate": false
}
```

