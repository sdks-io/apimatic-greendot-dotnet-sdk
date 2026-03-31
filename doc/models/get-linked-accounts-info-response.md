
# Get Linked Accounts Info Response

Represents the response containing information about linked accounts.

## Structure

`GetLinkedAccountsInfoResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountInfos` | [`List<AccountInfo>`](../../doc/models/account-info.md) | Optional | The list of linked account information objects. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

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
    }
  ]
}
```

