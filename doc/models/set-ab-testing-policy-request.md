
# Set Ab Testing Policy Request

## Structure

`SetAbTestingPolicyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PolicyType` | `string` | Optional | - |
| `Expiry` | `string` | Optional | - |
| `Policy` | [`AbTestingPolicy`](../../doc/models/ab-testing-policy.md) | Optional | Represents an A/B testing policy configuration.<br>Contains switcher, program codes, percentage, amount threshold, expiration date, call mode, and adjustment types.<br>Used to control feature rollout, experiment targeting, and business logic in A/B testing scenarios. |

## Example (as JSON)

```json
{
  "policyType": "policyType2",
  "expiry": "expiry6",
  "policy": {
    "switcher": false,
    "programCodes": "programCodes6",
    "percentage": 186,
    "amountThreshold": 47.8,
    "expirationDate": "2016-03-13T12:52:32.123Z"
  }
}
```

