
# Fee Value

Represents a fee value, including the amount and the date range for which the fee applies.

## Structure

`FeeValue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double?` | Optional | The amount of the fee for the specified period. |
| `StartDate` | `string` | Optional | The start date of the period for which the fee applies, typically formatted as an ISO 8601 string. |
| `EndDate` | `string` | Optional | The end date of the period for which the fee applies, typically formatted as an ISO 8601 string. |

## Example (as JSON)

```json
{
  "amount": 96.14,
  "startDate": "startDate8",
  "endDate": "endDate4"
}
```

