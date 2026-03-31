
# Get Prelogin Validation Response Error Exception

Represents the response for a pre-login validation check on a payment instrument or account.

*This model accepts additional fields of type object.*

## Structure

`GetPreloginValidationResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsValid` | `bool?` | Optional | Indicates whether the pre-login validation was successful. |
| `InValidReason` | `string` | Optional | The reason for validation failure, if the validation was not successful. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the validation check. |
| `PaymentInstrumentIdentifier` | `string` | Optional | The unique identifier for the payment instrument (e.g., card) associated with the validation check. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "isValid": false,
  "inValidReason": "inValidReason4",
  "accountIdentifier": "accountIdentifier0",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier6",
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

