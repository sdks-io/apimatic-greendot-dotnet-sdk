
# Fee Definition Override Gft

Represents override values for fee calculations in a Green Dot Funds Transfer (GFT) operation.
Allows custom specification of fixed, percentage, minimum, and maximum fee amounts for a transfer,
enabling dynamic adjustment of fees based on business rules or partner agreements.
Used within Gd.Bos.DataTransfer.Request.TransferRouteGFT to override default fee definitions for a specific transfer request.

## Structure

`FeeDefinitionOverrideGft`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FixedFeeAmount` | `double?` | Optional | Optional: Amount used to override the fixed fee for the transfer. |
| `PercentageFeeAmount` | `double?` | Optional | Optional. Amount used to override the percentage-based fee for the transfer. |
| `MinFeeAmount` | `double?` | Optional | Optional. Amount used to override the minimum fee during fee calculations involving percentage amounts. |
| `MaxFeeAmount` | `double?` | Optional | Optional: Amount used to override the maximum fee during fee calculations involving percentage amounts. |

## Example (as JSON)

```json
{
  "fixedFeeAmount": 133.34,
  "percentageFeeAmount": 90.72,
  "minFeeAmount": 182.4,
  "maxFeeAmount": 23.04
}
```

