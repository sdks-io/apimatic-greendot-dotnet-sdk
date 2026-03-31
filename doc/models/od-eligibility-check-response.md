
# Od Eligibility Check Response

Represents the response for an overdraft eligibility check operation.

## Structure

`OdEligibilityCheckResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `QualifiedTier` | `int?` | Optional | The qualified overdraft tier for the account or user. |
| `OverdraftCushionLimit` | `string` | Optional | The overdraft cushion limit as a string (typically a currency value). |
| `CurrentTier` | `int?` | Optional | The current overdraft tier, if available. |
| `IsSuspend` | `bool?` | Optional | Indicates whether the overdraft feature is currently suspended. |
| `OverdraftFeatureConditions` | [`List<OverdraftFeatureConfiguration>`](../../doc/models/overdraft-feature-configuration.md) | Optional | The list of overdraft feature conditions and configurations. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "qualifiedTier": 76,
  "overdraftCushionLimit": "overdraftCushionLimit4",
  "currentTier": 132,
  "isSuspend": false,
  "overdraftFeatureConditions": [
    {
      "feature": "Od3",
      "overdraftCondition": {
        "periodDays": 8,
        "ddCount": 88,
        "totalDDAmount": 184.38
      },
      "overdraftFee": {
        "feeamount": 208.58,
        "graceperiodinhour": 216
      },
      "cushionLimit": 102.86
    },
    {
      "feature": "Od3",
      "overdraftCondition": {
        "periodDays": 8,
        "ddCount": 88,
        "totalDDAmount": 184.38
      },
      "overdraftFee": {
        "feeamount": 208.58,
        "graceperiodinhour": 216
      },
      "cushionLimit": 102.86
    },
    {
      "feature": "Od3",
      "overdraftCondition": {
        "periodDays": 8,
        "ddCount": 88,
        "totalDDAmount": 184.38
      },
      "overdraftFee": {
        "feeamount": 208.58,
        "graceperiodinhour": 216
      },
      "cushionLimit": 102.86
    }
  ]
}
```

