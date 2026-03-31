
# Cash Back Reward Category

Represents a cashback reward category, including the reward amount, category name, type, and code.
Used to summarize cashback rewards earned in specific transaction categories.

## Structure

`CashBackRewardCategory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RewardAmount` | `double?` | Optional | The cashback reward amount earned for this category. |
| `CategoryName` | `string` | Optional | The name of the cashback reward category (e.g., "Gas", "Groceries"). |
| `CategoryType` | `int?` | Optional | The type of the category, typically represented as an integer code. |
| `CategoryCode` | `string` | Optional | The code identifying the cashback reward category. |

## Example (as JSON)

```json
{
  "categoryName": "Gas",
  "categoryType": 1,
  "categoryCode": "Gas",
  "rewardAmount": 39.36
}
```

