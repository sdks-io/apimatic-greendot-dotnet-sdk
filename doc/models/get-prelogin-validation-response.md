
# Get Prelogin Validation Response

Represents the response for a pre-login validation check on a payment instrument or account.

## Structure

`GetPreloginValidationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsValid` | `bool?` | Optional | Indicates whether the pre-login validation was successful. |
| `InValidReason` | `string` | Optional | The reason for validation failure, if the validation was not successful. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the validation check. |
| `PaymentInstrumentIdentifier` | `string` | Optional | The unique identifier for the payment instrument (e.g., card) associated with the validation check. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "isValid": false,
  "inValidReason": "inValidReason2",
  "accountIdentifier": "accountIdentifier4",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier0",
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

