
# Delete Payment Response Error Exception

Delete Payment Response – Contains the result of a payment deletion operation.
Used to confirm the outcome of deleting a scheduled bill payment, including the resulting payment status.
Inherits standard response header and response details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`DeletePaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentStatus` | `string` | Optional | The status of the payment after deletion.<br>Typical values are "canceled" or "deleted" to indicate the payment is no longer scheduled or available for processing. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentStatus": "paymentStatus6",
  "responseDetails": [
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

