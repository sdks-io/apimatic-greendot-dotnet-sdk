
# Update Program Interest Rate Tier Request

Represents a request to update a program's interest rate tier, including tier details, balance thresholds, and APY.
Used to modify the configuration of interest rate tiers for a specific program.

## Structure

`UpdateProgramInterestRateTierRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestTierName` | `string` | Optional | Gets or sets the name of the interest rate tier. |
| `AccountBalanceType` | `string` | Optional | Gets or sets the type of account balance used for the tier (e.g., average, minimum, maximum). |
| `Frequency` | `string` | Optional | Gets or sets the frequency at which the interest is applied (e.g., monthly, quarterly). |
| `StartDate` | `DateTime?` | Optional | Gets or sets the start date for the interest rate tier's validity period. |
| `EndDate` | `DateTime?` | Optional | Gets or sets the end date for the interest rate tier's validity period. |
| `Apy` | `double?` | Optional | Gets or sets the annual percentage yield (APY) for the tier. |
| `MaxAccountInterestType` | `string` | Optional | Gets or sets the type of maximum account interest applicable to the tier. |
| `MinimumPurseBalance` | `double?` | Optional | Gets or sets the minimum purse balance required for the tier. |
| `MaximumPurseBalance` | `double?` | Optional | Gets or sets the maximum purse balance allowed for the tier. |
| `MaxAccountInterestBalance` | `double?` | Optional | Gets or sets the maximum account interest balance for the tier. |

## Example (as JSON)

```json
{
  "interestTierName": "interestTierName6",
  "accountBalanceType": "accountBalanceType0",
  "frequency": "frequency4",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z"
}
```

