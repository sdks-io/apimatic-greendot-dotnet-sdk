
# Get Account Response Error Exception

Represents the response for retrieving detailed account information.

*This model accepts additional fields of type object.*

## Structure

`GetAccountResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProspectIdentifier` | `string` | Optional | The unique identifier for the prospect, if the account is in a prospect state. |
| `Account` | [`AccountResponse`](../../doc/models/account-response.md) | Optional | sub-class of Account class, used in GetAccountResponse |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "prospectIdentifier": "04679c97-03d2-4671-9abe-87c912e7b6ec",
  "account": {
    "accountHolders": [
      {
        "user": {
          "firstName": "KxvPpGkR",
          "lastName": "wdhOmlUP",
          "dobStatus": "matched",
          "last4Identity": "9640",
          "identityType": "ssn",
          "userIdentifier": "d87885e7-641a-4fd8-bcce-ac42e90bc93f",
          "peerTransferAcceptPreference": "manual",
          "status": "active",
          "isPrimaryAccountHolder": true,
          "kycStateData": {
            "ofacStatus": "passed",
            "kycStatus": "passed",
            "kycPendingGate": "healthy"
          }
        },
        "accountHolderIdentifier": "abf4953d-723b-4702-88fe-829e4d6b24a2"
      }
    ],
    "accountIdentifier": "e1b9223a-dd1e-49a1-ad51-54bb843198ee",
    "accountReferenceNumber": "WOE4239372",
    "productCode": "50001",
    "currency": "USD",
    "status": "normal",
    "statusReasons": [
      "healthy"
    ],
    "accountStatusChangedDateTime": "2022-02-03T03:01:08.477Z",
    "directDepositInformation": {
      "accountNumber": "101014742460823",
      "routingNumber": "096017418"
    },
    "termsAcceptances": [
      {
        "termsIdentifier": "privPlcy",
        "termsAcceptanceDateTime": "2022-02-03T03:01:02.427Z",
        "termsAcceptanceFlag": false
      },
      {
        "termsIdentifier": "daa",
        "termsAcceptanceDateTime": "2022-02-03T03:01:02.427Z",
        "termsAcceptanceFlag": true
      },
      {
        "termsIdentifier": "eca",
        "termsAcceptanceDateTime": "2022-02-03T03:01:02.427Z",
        "termsAcceptanceFlag": true
      }
    ],
    "accountCycleDay": 2,
    "productTierKey": 122
  },
  "responseDetails": [
    {
      "code": 0,
      "subCode": 0,
      "description": "Success",
      "url": "http://tbd"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

