
# Add Program Interest Rate Tier Request

Represents a request to add a new interest rate tier to a program.
Contains details about the interest tier, balance types, frequency, applicable dates, and balance thresholds.

## Structure

`AddProgramInterestRateTierRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestTierName` | `string` | Optional | The name of the interest rate tier. |
| `AccountBalanceType` | `string` | Optional | The type of account balance to which the interest tier applies. |
| `Frequency` | `string` | Optional | The frequency at which the interest is applied (e.g., monthly, quarterly). |
| `StartDate` | `DateTime?` | Optional | The start date from which the interest tier is effective. |
| `EndDate` | `DateTime?` | Optional | The end date until which the interest tier is effective. |
| `Apy` | `double?` | Optional | The annual percentage yield (APY) for the interest tier. |
| `MaxAccountInterestType` | `string` | Optional | The type of maximum account interest applicable to this tier. |
| `MinimumPurseBalance` | `double?` | Optional | The minimum purse balance required for this interest tier. |
| `MaximumPurseBalance` | `double?` | Optional | The maximum purse balance allowed for this interest tier. |
| `MaxAccountInterestBalance` | `double?` | Optional | The maximum account interest balance for this tier. |

## Example (as JSON)

```json
{
  "interestTierName": "interestTierName0",
  "accountBalanceType": "accountBalanceType4",
  "frequency": "frequency8",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z"
}
```

