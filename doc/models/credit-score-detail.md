
# Credit Score Detail

Represents detailed information about the credit score range.
Contains the minimum and maximum possible credit scores for the scoring model or reporting period.
Used to provide context for interpreting a user's credit score within the possible range.

## Structure

`CreditScoreDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MinScore` | `int?` | Optional | The minimum possible credit score in the scoring model or reporting period. |
| `MaxScore` | `int?` | Optional | The maximum possible credit score in the scoring model or reporting period. |

## Example (as JSON)

```json
{
  "minScore": 60,
  "maxScore": 88
}
```

