
# Fee Definition Override

## Structure

`FeeDefinitionOverride`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FixedFeeAmount` | `double?` | Optional | Optional: Amount used to override the fixed fee. |
| `PercentageFeeAmount` | `double?` | Optional | Optional: Amount used to override the percentage amount. |
| `MinFeeAmount` | `double?` | Optional | Optional: Amount used to override the minimum fee during fee calculations involving percentage amounts. |
| `MaxFeeAmount` | `double?` | Optional | Optional: Amount used to override the maximum fee during fee calculations involving percentage amounts. |

## Example (as JSON)

```json
{
  "fixedFeeAmount": 239.16,
  "percentageFeeAmount": 196.54,
  "minFeeAmount": 76.58,
  "maxFeeAmount": 173.22
}
```

