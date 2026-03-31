
# Get External Card Profile Response Error Exception

Represents the response returned after retrieving external card profile information for a customer.
Contains a list of card profile details for all linked external cards.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetExternalCardProfileResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardProfileInformation` | [`List<CardProfileInformation>`](../../doc/models/card-profile-information.md) | Optional | The list of external card profile information associated with the customer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "cardProfileInformation": [
    {
      "customerToken": "customerToken8",
      "linkId": "linkId6",
      "expirationYear": "expirationYear4",
      "expirationMonth": "expirationMonth0",
      "last4Digits": "last4Digits6"
    },
    {
      "customerToken": "customerToken8",
      "linkId": "linkId6",
      "expirationYear": "expirationYear4",
      "expirationMonth": "expirationMonth0",
      "last4Digits": "last4Digits6"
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

