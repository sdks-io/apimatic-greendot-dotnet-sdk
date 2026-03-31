
# Get Fee Waivers Response Error Exception

Represents the response returned after retrieving fee waivers for an account or transaction.
Contains an array of waived fee details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetFeeWaiversResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WaivedFees` | [`List<WaivedFee>`](../../doc/models/waived-fee.md) | Optional | The array of waived fee details.<br>Each Gd.Bos.DataTransfer.Response.ResponseObjects.WaivedFee includes the amount waived, description, date waived, transaction type, and transaction status. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "waivedFees": [
    {
      "feeAmountWaived": 33.7,
      "description": "description6",
      "dateWaived": "dateWaived8",
      "transactionType": "transactionType0",
      "transactionStatus": "transactionStatus2"
    },
    {
      "feeAmountWaived": 33.7,
      "description": "description6",
      "dateWaived": "dateWaived8",
      "transactionType": "transactionType0",
      "transactionStatus": "transactionStatus2"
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

