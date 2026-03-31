
# Purse Interest Rate Tier

Represents a tier of interest rates applicable to a specific purse, including details about the rate, tier, and applicable dates.

## Structure

`PurseInterestRateTier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurseIdentifier` | `string` | Optional | Gets or sets the unique identifier for the purse. |
| `PurseType` | [`PurseType?`](../../doc/models/purse-type.md) | Optional | Gets or sets the type of the purse. |
| `InterestRateTierIdentifier` | `string` | Optional | Gets or sets the identifier for the interest rate tier associated with the account balance. |
| `InterestRateTier` | `string` | Optional | Gets or sets the name or code of the interest rate tier. |
| `InterestYieldStartDate` | `string` | Optional | Gets or sets the start date (ISO 8601 format) for when the interest yield begins. |
| `InterestYieldEndDate` | `string` | Optional | Gets or sets the end date (ISO 8601 format) for when the interest yield ends. |
| `Apy` | `double?` | Optional | Gets or sets the annual percentage yield (APY) for the interest rate tier. |
| `InterestRate` | `double?` | Optional | Gets or sets the interest rate for the tier. |

## Example (as JSON)

```json
{
  "purseIdentifier": "purseIdentifier2",
  "purseType": "Primary",
  "interestRateTierIdentifier": "interestRateTierIdentifier6",
  "interestRateTier": "interestRateTier2",
  "interestYieldStartDate": "interestYieldStartDate8"
}
```

