
# Add Account Holder Response Error Exception

Represents the response for an account holder addition operation.

*This model accepts additional fields of type object.*

## Structure

`AddAccountHolderResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account to which the holder(s) were added. |
| `Status` | `string` | Optional | The status of the add account holder operation (e.g., "Success", "Failed"). |
| `AccountHolders` | [`List<LinkedAccountHolder>`](../../doc/models/linked-account-holder.md) | Optional | The list of linked account holders associated with the account. |
| `AccountStatusReasons` | `List<string>` | Optional | The list of reasons describing the current status of the account, if applicable. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier8",
  "status": "status2",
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
  "accountStatusReasons": [
    "accountStatusReasons4",
    "accountStatusReasons5"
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

