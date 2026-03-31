
# Create Payment Response Error Exception

Create Payment Response – Contains the result of a payment creation operation.
Used to confirm the outcome of scheduling a new bill payment, including payment status, confirmation number, and payment identifier.
Inherits standard response header and response details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`CreatePaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentStatus` | `string` | Optional | The status of the payment after creation (e.g., "scheduled", "failed"). |
| `ConfirmationNumber` | `string` | Optional | The confirmation number assigned to the payment for tracking and reference. |
| `PaymentIdentifier` | `string` | Optional | The unique identifier assigned to the newly created payment.<br>Use this identifier for future operations involving this payment. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentStatus": "paymentStatus6",
  "confirmationNumber": "confirmationNumber8",
  "paymentIdentifier": "paymentIdentifier6",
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

