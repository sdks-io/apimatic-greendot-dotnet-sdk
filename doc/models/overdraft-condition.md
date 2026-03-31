
# Overdraft Condition

Represents the eligibility conditions required for an overdraft feature.

## Structure

`OverdraftCondition`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PeriodDays` | `int?` | Optional | The number of days in the evaluation period for eligibility (e.g., 30 days). |
| `DdCount` | `int?` | Optional | The required number of direct deposits within the evaluation period. |
| `TotalDdAmount` | `double?` | Optional | The total direct deposit amount required within the evaluation period. |

## Example (as JSON)

```json
{
  "periodDays": 252,
  "ddCount": 100,
  "totalDDAmount": 220.34
}
```

