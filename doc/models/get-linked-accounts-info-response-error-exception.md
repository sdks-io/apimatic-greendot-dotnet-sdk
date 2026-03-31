
# Get Linked Accounts Info Response Error Exception

Represents the response containing information about linked accounts.

*This model accepts additional fields of type object.*

## Structure

`GetLinkedAccountsInfoResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountInfos` | [`List<AccountInfo>`](../../doc/models/account-info.md) | Optional | The list of linked account information objects. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountInfos": [
    {
      "prospectIdentifier": "prospectIdentifier0",
      "account": {
        "accountIdentifier": "accountIdentifier2",
        "accountReferenceNumber": "accountReferenceNumber2",
        "productCode": "productCode2",
        "productTierKey": 122,
        "cipLevel": "cipLevel8"
      },
      "accountLinkType": "Custodian"
    },
    {
      "prospectIdentifier": "prospectIdentifier0",
      "account": {
        "accountIdentifier": "accountIdentifier2",
        "accountReferenceNumber": "accountReferenceNumber2",
        "productCode": "productCode2",
        "productTierKey": 122,
        "cipLevel": "cipLevel8"
      },
      "accountLinkType": "Custodian"
    },
    {
      "prospectIdentifier": "prospectIdentifier0",
      "account": {
        "accountIdentifier": "accountIdentifier2",
        "accountReferenceNumber": "accountReferenceNumber2",
        "productCode": "productCode2",
        "productTierKey": 122,
        "cipLevel": "cipLevel8"
      },
      "accountLinkType": "Custodian"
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

