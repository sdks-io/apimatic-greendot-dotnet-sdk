
# Transfer Fee Rates

Represents the fee rates for a specific transfer type.
Includes fixed fees, percentage rates, minimum and maximum fee limits, discounts, and tiered transaction amounts.

## Structure

`TransferFeeRates`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FixedFee` | `string` | Optional | The fixed fee amount charged per transfer. |
| `PercentageFeeRate` | `string` | Optional | The percentage fee rate charged per transfer. |
| `MinimumFeeLimit` | `string` | Optional | The minimum fee that can be charged for a transfer. |
| `MaximumFeeLimit` | `string` | Optional | The maximum fee that can be charged for a transfer. |
| `FeeDiscount` | `string` | Optional | The discount applied to the fee, if any. |
| `FeeRateDiscount` | `string` | Optional | The discount applied to the fee rate, if any. |
| `FeeTierMinTransactionAmount` | `string` | Optional | The minimum transaction amount for the fee tier. |
| `FeeTierMaxTransactionAmount` | `string` | Optional | The maximum transaction amount for the fee tier. |

## Example (as JSON)

```json
{
  "fixedFee": "fixedFee2",
  "percentageFeeRate": "percentageFeeRate0",
  "minimumFeeLimit": "minimumFeeLimit6",
  "maximumFeeLimit": "maximumFeeLimit2",
  "feeDiscount": "feeDiscount8"
}
```

