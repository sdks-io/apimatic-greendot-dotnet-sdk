
# Product Interest Tier Rate Apy

Represents the interest rate and APY information for a product's tiered rate structure.

## Structure

`ProductInterestTierRateApy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductCode` | `string` | Optional | Gets or sets the product code associated with the interest rate tier. |
| `PurseType` | `string` | Optional | Gets or sets the purse type for the product. |
| `InterestRateTier` | `string` | Optional | Gets or sets the interest rate tier identifier. |
| `StartDate` | `DateTime?` | Optional | Gets or sets the start date for the interest rate tier. |
| `EndDate` | `DateTime?` | Optional | Gets or sets the end date for the interest rate tier, if applicable. |
| `Apy` | `double?` | Optional | Gets or sets the annual percentage yield (APY) for the tier. |
| `InterestRate` | `double?` | Optional | Gets or sets the interest rate for the tier, if applicable. |
| `MinimumPurseBalance` | `double?` | Optional | Gets or sets the minimum purse balance required for this tier, if applicable. |
| `MaximumPurseBalance` | `double?` | Optional | Gets or sets the maximum purse balance allowed for this tier, if applicable. |
| `MaxAccountInterestBalance` | `double?` | Optional | Gets or sets the maximum account interest balance for this tier, if applicable. |
| `Frequency` | `string` | Optional | Gets or sets the frequency at which interest is applied. |
| `AccountBalanceType` | `string` | Optional | Gets or sets the type of account balance used for interest calculation. |
| `MaxAccountInterestType` | `string` | Optional | Gets or sets the type of maximum account interest. |

## Example (as JSON)

```json
{
  "productCode": "productCode6",
  "purseType": "purseType0",
  "interestRateTier": "interestRateTier8",
  "startDate": "2016-03-13T12:52:32.123Z",
  "endDate": "2016-03-13T12:52:32.123Z"
}
```

