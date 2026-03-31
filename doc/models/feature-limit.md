
# Feature Limit

Represents a set of configurable limits for a specific feature, such as transaction or usage restrictions.

## Structure

`FeatureLimit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LimitType` | `string` | Optional | Gets or sets the type of limit being applied (e.g., "transaction", "usage", "daily"). |
| `Frequency` | `string` | Optional | Gets or sets the frequency at which the limit applies (e.g., "daily", "monthly", "perTransaction"). |
| `MinAmount` | `string` | Optional | Gets or sets the minimum allowed amount for the feature, represented as a string (e.g., "10.00"). |
| `MaxAmount` | `string` | Optional | Gets or sets the maximum allowed amount for the feature, represented as a string (e.g., "1000.00"). |
| `CountLimit` | `string` | Optional | Gets or sets the maximum number of times the feature can be used within the specified frequency, represented as a string. |

## Example (as JSON)

```json
{
  "limitType": "limitType2",
  "frequency": "frequency8",
  "minAmount": "minAmount6",
  "maxAmount": "maxAmount2",
  "countLimit": "countLimit2"
}
```

