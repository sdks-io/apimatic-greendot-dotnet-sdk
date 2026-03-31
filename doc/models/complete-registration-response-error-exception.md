
# Complete Registration Response Error Exception

Represents the response for a completed payment instrument registration.

*This model accepts additional fields of type object.*

## Structure

`CompleteRegistrationResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | Represents a payment instrument (such as a card or payment method) associated with an account holder.<br>Inherits common properties from Gd.Bos.DataTransfer.PaymentInstrumentBase and adds encrypted and plain card data, as well as a unique payment identifier.<br>Used to provide detailed information about each payment method, including sensitive card data (encrypted or plain) and its unique identifier. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentInstrument": {
    "encryptedPrivatePaymentInstrumentData": {
      "version": "version4",
      "ephemeralPublicKey": "ephemeralPublicKey4",
      "publicKeyHash": "publicKeyHash0",
      "data": "data8"
    },
    "privatePaymentInstrumentData": {
      "pan": "pan8",
      "cvv": "cvv4",
      "expiration": {
        "month": "month6",
        "year": "year8"
      }
    },
    "paymentIdentifier": "paymentIdentifier6",
    "paymentInstrumentIdentifier": "paymentInstrumentIdentifier8",
    "paymentInstrumentType": "paymentInstrumentType6"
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

