
# Product Interest Rate Tier

Represents a tier of interest rates for a product, including APY, interest rate, and applicable date range.

## Structure

`ProductInterestRateTier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurseType` | `string` | Optional | Gets or sets the type of purse associated with this interest rate tier. |
| `InterestRateTier` | `string` | Optional | Gets or sets the name or identifier of the interest rate tier. |
| `StartDate` | `DateTime?` | Optional | Gets or sets the start date from which this interest rate tier is effective. |
| `EndDate` | `DateTime?` | Optional | Gets or sets the end date until which this interest rate tier is effective. Null if open-ended. |
| `Apy` | `double?` | Optional | Gets or sets the annual percentage yield (APY) for this tier. |
| `InterestRate` | `double?` | Optional | Gets or sets the interest rate for this tier, if applicable. |

## Example (as JSON)

```json
{
  "purseType": "purseType6",
  "interestRateTier": "interestRateTier6",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z",
  "APY": 53.92
}
```

