
# Update Purse Request

Represents a request to update an existing purse.
Used to modify purse details such as description, goal, icon, and round-up settings.

## Structure

`UpdatePurseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsHidden` | `bool?` | Optional | Indicates whether the purse is hidden. |
| `Description` | `string` | Optional | The description of the purse. |
| `IconName` | `string` | Optional | The icon name for the purse. |
| `GoalAmount` | `string` | Optional | The goal amount for the purse. |
| `GoalDate` | `string` | Optional | The goal date for the purse (YYYY-MM-DD). |
| `PurseSubType` | `string` | Optional | The sub-type of the purse. |
| `IsRoundUp` | `bool?` | Optional | Indicates whether round-up is enabled for the purse. |

## Example (as JSON)

```json
{
  "isHidden": false,
  "description": "description2",
  "iconName": "iconName0",
  "goalAmount": "goalAmount2",
  "goalDate": "goalDate8"
}
```

