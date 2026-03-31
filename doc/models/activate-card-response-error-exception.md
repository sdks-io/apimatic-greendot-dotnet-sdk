
# Activate Card Response Error Exception

Represents the response for a card activation operation.

*This model accepts additional fields of type object.*

## Structure

`ActivateCardResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInstrumentIdentifier` | `string` | Optional | The unique identifier of the payment instrument (e.g., card) that was activated. |
| `ActivationStatus` | `string` | Optional | The activation status of the payment instrument. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier0",
  "activationStatus": "activationStatus2",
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

