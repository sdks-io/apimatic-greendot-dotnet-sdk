
# Get All Dd Switch Attempts Response Error Exception

Represents the response returned after retrieving all direct deposit switch attempts for an account.
Contains account data and a list of all switch attempts.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetAllDdSwitchAttemptsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountData` | [`AccountData`](../../doc/models/account-data.md) | Optional | Represents account-level data for direct deposit switch attempts, including identifiers, client info, and latest switch details. |
| `SwitchAttempts` | [`List<SwitchAttempt>`](../../doc/models/switch-attempt.md) | Optional | The list of all direct deposit switch attempts for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountData": {
    "id": "id8",
    "referenceNumber": "referenceNumber2",
    "client": "client6",
    "latestSwitch": {
      "referenceNumber": "referenceNumber6",
      "id": "id2",
      "vendor": "vendor8",
      "vendorReference": "vendorReference0",
      "amount": "amount4"
    },
    "switchIds": [
      "switchIds0",
      "switchIds1"
    ]
  },
  "switchAttempts": [
    {
      "referenceNumber": "referenceNumber8",
      "id": "id4",
      "vendor": "vendor0",
      "vendorReference": "vendorReference2",
      "amount": "amount6"
    },
    {
      "referenceNumber": "referenceNumber8",
      "id": "id4",
      "vendor": "vendor0",
      "vendorReference": "vendorReference2",
      "amount": "amount6"
    },
    {
      "referenceNumber": "referenceNumber8",
      "id": "id4",
      "vendor": "vendor0",
      "vendorReference": "vendorReference2",
      "amount": "amount6"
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

