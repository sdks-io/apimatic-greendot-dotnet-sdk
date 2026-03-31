
# Overdraft Feature Configuration

Represents the configuration details for a specific overdraft feature.

## Structure

`OverdraftFeatureConfiguration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Feature` | [`Feature?`](../../doc/models/feature.md) | Optional | The type of overdraft feature (e.g., Od1, Od2, Od3). |
| `OverdraftCondition` | [`OverdraftCondition`](../../doc/models/overdraft-condition.md) | Optional | Represents the eligibility conditions required for an overdraft feature. |
| `OverdraftFee` | [`OverdraftFee`](../../doc/models/overdraft-fee.md) | Optional | Represents details about an overdraft fee. |
| `CushionLimit` | `double?` | Optional | The cushion limit amount for overdraft protection, typically expressed in the account's currency. |

## Example (as JSON)

```json
{
  "feature": "Od1",
  "overdraftCondition": {
    "periodDays": 8,
    "ddCount": 88,
    "totalDDAmount": 184.38
  },
  "overdraftFee": {
    "feeamount": 208.58,
    "graceperiodinhour": 216
  },
  "cushionLimit": 190.06
}
```

