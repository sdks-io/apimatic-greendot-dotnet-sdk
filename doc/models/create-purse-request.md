
# Create Purse Request

Represents a request to create a new purse for an account.
Used to specify purse type, description, goal, interest rate, and sub-type.

## Structure

`CreatePurseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurseType` | `string` | Optional | The type of purse to create (e.g., "Savings", "General"). |
| `PurseDescription` | `string` | Optional | The description of the purse. |
| `GoalAmount` | `double?` | Optional | The goal amount for the purse, if applicable. |
| `GoalDate` | `string` | Optional | The goal date for the purse, if applicable (YYYY-MM-DD). |
| `IconName` | `string` | Optional | The icon name for the purse. |
| `InterestRateTier` | `string` | Optional | The interest rate tier for the purse, if applicable. |
| `InterestYieldStartDate` | `string` | Optional | The start date for interest yield (YYYY-MM-DD). |
| `AutoAlignStartDate` | `bool?` | Optional | Indicates whether to auto-align the start date for interest calculation. |
| `PurseSubType` | `string` | Optional | The sub-type of the purse (e.g., "General", "Taxes", "Goal"). |

## Example (as JSON)

```json
{
  "purseType": "purseType4",
  "purseDescription": "purseDescription8",
  "goalAmount": 171.68,
  "goalDate": "goalDate4",
  "iconName": "iconName6"
}
```

