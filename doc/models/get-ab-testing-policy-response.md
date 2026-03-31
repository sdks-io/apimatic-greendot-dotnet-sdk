
# Get Ab Testing Policy Response

Represents the response returned after retrieving an A/B testing policy.
Contains the policy type and detailed policy configuration.

## Structure

`GetAbTestingPolicyResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PolicyType` | `string` | Optional | The type or name of the A/B testing policy (e.g., "PercentageBased", "AmountThreshold"). |
| `Policy` | [`AbTestingPolicy`](../../doc/models/ab-testing-policy.md) | Optional | Represents an A/B testing policy configuration.<br>Contains switcher, program codes, percentage, amount threshold, expiration date, call mode, and adjustment types.<br>Used to control feature rollout, experiment targeting, and business logic in A/B testing scenarios. |

## Example (as JSON)

```json
{
  "policyType": "policyType4",
  "policy": {
    "switcher": false,
    "programCodes": "programCodes6",
    "percentage": 186,
    "amountThreshold": 47.8,
    "expirationDate": "2016-03-13T12:52:32.123Z"
  }
}
```

