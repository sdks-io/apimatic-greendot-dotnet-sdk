
# Validate Card Response Error Exception

Represents the response for a card validation operation.

*This model accepts additional fields of type object.*

## Structure

`ValidateCardResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | Unique identifier for the account associated with the card being validated. |
| `PaymentInstrumentIdentifier` | `string` | Optional | Unique identifier for the payment instrument being validated. |
| `ActivationStatus` | `string` | Optional | The activation status of the payment instrument. |
| `IdentityTypes` | [`List<IdentityTypes>`](../../doc/models/identity-types.md) | Optional | The list of identity types associated with the cardholder. |
| `IsDobMatched` | `bool?` | Optional | Indicates whether the date of birth (DOB) provided matches the record. |
| `IsDobVerified` | `bool?` | Optional | Indicates whether the date of birth (DOB) has been verified. |
| `IsProspect` | `bool?` | Optional | Indicates whether the user is considered a prospect (not yet a full customer). |
| `ProspectType` | `string` | Optional | The type of prospect, if the user is a prospect. |
| `ProspectIdentifier` | `string` | Optional | Unique identifier for the prospect, if applicable. |
| `ProspectStatus` | `int?` | Optional | The status code of the prospect, if applicable. |
| `RetailCardIdentifier` | `string` | Optional | Unique identifier for the retail card, if applicable. |
| `IsRetailCard` | `bool?` | Optional | Indicates whether the card is a retail card. |
| `RetailCardStatus` | `int?` | Optional | The status code of the retail card, if applicable. |
| `ProductCode` | `string` | Optional | The product code associated with the card. |
| `IsExpired` | `bool?` | Optional | Indicates whether the card is expired. |
| `IsInvalidCvv` | `bool?` | Optional | Indicates whether the provided CVV is invalid. |
| `IsDirectSignUp` | `bool?` | Optional | Indicates whether the cardholder is eligible for direct sign-up. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier6",
  "activationStatus": "activationStatus8",
  "identityTypes": [
    {
      "createdDateTime": "2016-03-13T12:52:32.123Z",
      "identityType": "NationalIdCard",
      "countryCode": "countryCode0"
    },
    {
      "createdDateTime": "2016-03-13T12:52:32.123Z",
      "identityType": "NationalIdCard",
      "countryCode": "countryCode0"
    },
    {
      "createdDateTime": "2016-03-13T12:52:32.123Z",
      "identityType": "NationalIdCard",
      "countryCode": "countryCode0"
    }
  ],
  "isDOBMatched": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

