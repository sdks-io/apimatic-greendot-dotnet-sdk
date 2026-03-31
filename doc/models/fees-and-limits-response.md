
# Fees and Limits Response

## Structure

`FeesAndLimitsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferType` | `string` | Optional | - |
| `Fees` | [`List<TransferFeeRates>`](../../doc/models/transfer-fee-rates.md) | Optional | - |
| `Limits` | [`List<TransferLimits>`](../../doc/models/transfer-limits.md) | Optional | - |

## Example (as JSON)

```json
{
  "transferType": "transferType4",
  "fees": [
    {
      "fixedFee": "fixedFee6",
      "percentageFeeRate": "percentageFeeRate6",
      "minimumFeeLimit": "minimumFeeLimit2",
      "maximumFeeLimit": "maximumFeeLimit8",
      "feeDiscount": "feeDiscount2"
    },
    {
      "fixedFee": "fixedFee6",
      "percentageFeeRate": "percentageFeeRate6",
      "minimumFeeLimit": "minimumFeeLimit2",
      "maximumFeeLimit": "maximumFeeLimit8",
      "feeDiscount": "feeDiscount2"
    }
  ],
  "limits": [
    {
      "perTransferLimit": "perTransferLimit6",
      "dailyTransferLimit": "dailyTransferLimit6",
      "7dayTransferLimit": "7dayTransferLimit4",
      "30dayTransferLimit": "30dayTransferLimit8"
    }
  ]
}
```

