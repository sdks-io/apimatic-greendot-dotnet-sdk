
# Delete Payment Response

Delete Payment Response – Contains the result of a payment deletion operation.
Used to confirm the outcome of deleting a scheduled bill payment, including the resulting payment status.
Inherits standard response header and response details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`DeletePaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentStatus` | `string` | Optional | The status of the payment after deletion.<br>Typical values are "canceled" or "deleted" to indicate the payment is no longer scheduled or available for processing. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "paymentStatus": "paymentStatus4",
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

