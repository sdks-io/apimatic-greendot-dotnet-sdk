
# Get Ab Testing Policy Response Error Exception

Represents the response returned after retrieving an A/B testing policy.
Contains the policy type and detailed policy configuration.

*This model accepts additional fields of type object.*

## Structure

`GetAbTestingPolicyResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PolicyType` | `string` | Optional | The type or name of the A/B testing policy (e.g., "PercentageBased", "AmountThreshold"). |
| `Policy` | [`AbTestingPolicy`](../../doc/models/ab-testing-policy.md) | Optional | Represents an A/B testing policy configuration.<br>Contains switcher, program codes, percentage, amount threshold, expiration date, call mode, and adjustment types.<br>Used to control feature rollout, experiment targeting, and business logic in A/B testing scenarios. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "policyType": "policyType2",
  "policy": {
    "switcher": false,
    "programCodes": "programCodes6",
    "percentage": 186,
    "amountThreshold": 47.8,
    "expirationDate": "2016-03-13T12:52:32.123Z"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

