
# Get Transfer Limits and Fee Rates Response Error Exception

Represents the response returned after retrieving transfer limits and fee rates for global fund transfer operations.
Contains lists of transfer fee rates and transfer limits applicable to the requested program and transfer type.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetTransferLimitsAndFeeRatesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferFeeRates` | [`List<TransferFeeRates>`](../../doc/models/transfer-fee-rates.md) | Optional | List of transfer fee rates, including fixed and percentage-based fees, limits, and discounts. |
| `TransferLimits` | [`List<TransferLimits>`](../../doc/models/transfer-limits.md) | Optional | List of transfer limits, including per-transfer, daily, 7-day, and 30-day limits. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transferFeeRates": [
    {
      "fixedFee": "fixedFee8",
      "percentageFeeRate": "percentageFeeRate0",
      "minimumFeeLimit": "minimumFeeLimit6",
      "maximumFeeLimit": "maximumFeeLimit2",
      "feeDiscount": "feeDiscount8"
    },
    {
      "fixedFee": "fixedFee8",
      "percentageFeeRate": "percentageFeeRate0",
      "minimumFeeLimit": "minimumFeeLimit6",
      "maximumFeeLimit": "maximumFeeLimit2",
      "feeDiscount": "feeDiscount8"
    },
    {
      "fixedFee": "fixedFee8",
      "percentageFeeRate": "percentageFeeRate0",
      "minimumFeeLimit": "minimumFeeLimit6",
      "maximumFeeLimit": "maximumFeeLimit2",
      "feeDiscount": "feeDiscount8"
    }
  ],
  "transferLimits": [
    {
      "perTransferLimit": "perTransferLimit4",
      "dailyTransferLimit": "dailyTransferLimit6",
      "7dayTransferLimit": "7dayTransferLimit4",
      "30dayTransferLimit": "30dayTransferLimit8"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

