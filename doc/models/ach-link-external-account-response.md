
# Ach Link External Account Response

Represents the response returned after successfully linking an external bank account for ACH transfers.
Contains references to the created external account profile and the linked external bank accounts.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`AchLinkExternalAccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExternalAccountProfileReferenceId` | `string` | Optional | The unique reference identifier for the external account profile created as a result of the link operation.<br>Used to reference the external account profile in subsequent operations. |
| `ExternalBankAccountReferenceIds` | `List<string>` | Optional | A list of unique reference identifiers for the external bank accounts that were linked.<br>Each identifier corresponds to a successfully linked external bank account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "externalAccountProfileReferenceId": "externalAccountProfileReferenceId2",
  "externalBankAccountReferenceIds": [
    "externalBankAccountReferenceIds3"
  ],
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

