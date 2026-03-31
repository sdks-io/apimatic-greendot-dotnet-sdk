
# Linked Account Response

Represents the response returned after retrieving linked account information.
Contains the account identifier, status, and a list of linked account holders with KYC state data.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`LinkedAccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) for the linked account. |
| `Status` | `string` | Optional | The current status of the linked account (e.g., "Active", "Pending", "Closed"). |
| `AccountHolders` | [`List<LinkedAccountHolder>`](../../doc/models/linked-account-holder.md) | Optional | The list of linked account holders, including personal identifiers and KYC state data. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "status": "status0",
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
    },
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
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

