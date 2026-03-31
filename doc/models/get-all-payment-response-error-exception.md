
# Get All Payment Response Error Exception

Get All Payment Response – Contains a list of payments for the specified account.
Used to provide detailed information about each payment, including payee, amount, status, schedule, and confirmation details.

*This model accepts additional fields of type object.*

## Structure

`GetAllPaymentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Payments` | [`List<Payment>`](../../doc/models/payment.md) | Optional | The list of payments for the account.<br>Each item contains payment details such as payee identifier, payee name, payment identifier, status, amount, payment date, confirmation number, schedule, and frequency. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payments": [
    {
      "payeeIdentifier": "payeeIdentifier2",
      "payeeName": "payeeName6",
      "paymentIdentifier": "paymentIdentifier8",
      "paymentStatus": "processed",
      "amount": 160.74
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

