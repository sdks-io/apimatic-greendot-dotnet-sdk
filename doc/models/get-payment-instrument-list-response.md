
# Get Payment Instrument List Response

Represents the response containing a list of payment instruments for a specific account.

## Structure

`GetPaymentInstrumentListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstruments` | [`List<PaymentInstrumentLight>`](../../doc/models/payment-instrument-light.md) | Optional | The list of payment instruments associated with the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "paymentInstruments": [
    {
      "userIdentifier": "userIdentifier8",
      "paymentIdentifier": "paymentIdentifier4",
      "paymentInstrumentIdentifier": "paymentInstrumentIdentifier6",
      "paymentInstrumentType": "paymentInstrumentType6",
      "status": "status0"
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

