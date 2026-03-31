
# Ab Testing Policy

Represents an A/B testing policy configuration.
Contains switcher, program codes, percentage, amount threshold, expiration date, call mode, and adjustment types.
Used to control feature rollout, experiment targeting, and business logic in A/B testing scenarios.

## Structure

`AbTestingPolicy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Switcher` | `bool?` | Optional | Indicates whether the A/B testing policy is enabled (true) or disabled (false). |
| `ProgramCodes` | `string` | Optional | The program codes to which the policy applies, typically as a comma-separated string. |
| `Percentage` | `int?` | Optional | The percentage of users or transactions affected by the policy (e.g., 50 for 50%). |
| `AmountThreshold` | `double?` | Optional | The monetary threshold amount for the policy, used to target specific transaction values. |
| `ExpirationDate` | `DateTime?` | Optional | The expiration date and time for the policy, after which it is no longer active. |
| `CallMode` | `string` | Optional | The call mode or method associated with the policy (e.g., "Online", "Batch", "Manual"). |
| `AdjustmentTypes` | `string` | Optional | The adjustment types affected by the policy, typically as a comma-separated string. |

## Example (as JSON)

```json
{
  "switcher": false,
  "programCodes": "programCodes2",
  "percentage": 96,
  "amountThreshold": 113.46,
  "expirationDate": "2016-03-13T12:52:32.123Z"
}
```

