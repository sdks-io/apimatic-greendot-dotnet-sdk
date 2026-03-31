
# Get Fees and Limits Response

## Structure

`GetFeesAndLimitsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeesAndLimits` | [`List<FeesAndLimitsResponse>`](../../doc/models/fees-and-limits-response.md) | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "feesAndLimits": [
    {
      "transferType": "transferType8",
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
    },
    {
      "transferType": "transferType8",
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
    },
    {
      "transferType": "transferType8",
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
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

