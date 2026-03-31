
# Get Linked Account Response

Represents the response containing a list of linked account relationships for an account.

## Structure

`GetLinkedAccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountLinks` | [`List<AccountLink>`](../../doc/models/account-link.md) | Optional | The list of account links associated with the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountLinks": [
    {
      "primaryAccountIdentifier": "primaryAccountIdentifier0",
      "linkAccountIdentifier": "linkAccountIdentifier4",
      "accountLinkType": "Custodian",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z"
    },
    {
      "primaryAccountIdentifier": "primaryAccountIdentifier0",
      "linkAccountIdentifier": "linkAccountIdentifier4",
      "accountLinkType": "Custodian",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z"
    },
    {
      "primaryAccountIdentifier": "primaryAccountIdentifier0",
      "linkAccountIdentifier": "linkAccountIdentifier4",
      "accountLinkType": "Custodian",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z"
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

