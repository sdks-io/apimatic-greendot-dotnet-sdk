
# Linked Account Response Error Exception

Represents the response returned after retrieving linked account information.
Contains the account identifier, status, and a list of linked account holders with KYC state data.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`LinkedAccountResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the linked account. |
| `Status` | `string` | Optional | The current status of the linked account (e.g., "Active", "Pending", "Closed"). |
| `AccountHolders` | [`List<LinkedAccountHolder>`](../../doc/models/linked-account-holder.md) | Optional | The list of linked account holders, including personal identifiers and KYC state data. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "status": "status8",
  "accountHolders": [
    {
      "firstName": "firstName2",
      "lastName": "lastName6",
      "userIdentifier": "userIdentifier4",
      "kycStateData": {
        "ofacStatus": "ofacStatus6",
        "kycStatus": "kycStatus2",
        "kycPendingGate": "kycPendingGate0"
      }
    }
  ],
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

