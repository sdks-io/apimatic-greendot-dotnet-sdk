
# Get Payment Instrument Token List Response Error Exception

Represents the response containing a list of payment instrument tokens.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetPaymentInstrumentTokenListResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tokens` | [`List<PaymentInstrumentToken>`](../../doc/models/payment-instrument-token.md) | Optional | Gets or sets the array of payment instrument tokens associated with the response. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tokens": [
    {
      "paymentIdentifier": "paymentIdentifier4",
      "deviceId": "deviceId8",
      "last4Pan": "last4Pan2",
      "DPANID": "DPANID4",
      "FPANID": "FPANID6"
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

