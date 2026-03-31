
# Ach Link External Account Response Error Exception

Represents the response returned after successfully linking an external bank account for ACH transfers.
Contains references to the created external account profile and the linked external bank accounts.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`AchLinkExternalAccountResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExternalAccountProfileReferenceId` | `string` | Optional | The unique reference identifier for the external account profile created as a result of the link operation.<br>Used to reference the external account profile in subsequent operations. |
| `ExternalBankAccountReferenceIds` | `List<string>` | Optional | A list of unique reference identifiers for the external bank accounts that were linked.<br>Each identifier corresponds to a successfully linked external bank account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "externalAccountProfileReferenceId": "externalAccountProfileReferenceId8",
  "externalBankAccountReferenceIds": [
    "externalBankAccountReferenceIds3",
    "externalBankAccountReferenceIds2"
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

