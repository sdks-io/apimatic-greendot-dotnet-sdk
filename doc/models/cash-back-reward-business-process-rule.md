
# Cash Back Reward Business Process Rule

Represents a business process rule for cashback rewards, including category, feature, reward percentage, and optional limits.
Used to define cashback reward logic for specific transaction categories and features.

## Structure

`CashBackRewardBusinessProcessRule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryName` | `string` | Optional | The name of the cashback reward category (e.g., "Groceries", "Gas"). |
| `CategoryType` | `int?` | Optional | The type of the category, typically represented as an integer code. |
| `CategoryCode` | `string` | Optional | The code identifying the cashback reward category. |
| `Feature` | `string` | Optional | The feature associated with the cashback rule. |
| `Percentage` | `double?` | Optional | The cashback reward percentage for this category and feature. |
| `YearlyCapableAmount` | `double?` | Optional | The maximum amount eligible for cashback rewards per year, if applicable. |
| `PeriodInMonths` | `int?` | Optional | The period, in months, for which the cashback rule is applicable, if specified. |

## Example (as JSON)

```json
{
  "categoryName": "categoryName6",
  "categoryType": 60,
  "categoryCode": "categoryCode8",
  "feature": "feature6",
  "percentage": 120.96
}
```

