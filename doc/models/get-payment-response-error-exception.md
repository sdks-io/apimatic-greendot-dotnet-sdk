
# Get Payment Response Error Exception

Get Payment Response – Contains the details of a specific scheduled bill payment.
Used to provide payment information such as payee, status, amount, schedule, delivery, memo, and confirmation details for a given payment identifier.

*This model accepts additional fields of type object.*

## Structure

`GetPaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Payment` | [`PaymentDetail`](../../doc/models/payment-detail.md) | Optional | Payment Detail – Represents detailed information about a specific bill payment.<br>Used to provide payment attributes such as payee, status, amount, schedule, delivery, memo, note, confirmation, and frequency in payment detail responses. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payment": {
    "payeeIdentifier": "payeeIdentifier8",
    "payeeName": "payeeName2",
    "paymentStatus": "paymentStatus2",
    "amount": 255.38,
    "paymentDate": "paymentDate8"
  },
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

