
# Get Enrollment Response Error Exception

Represents the response returned after a successful enrollment retrieval operation.
Contains the full account details, including identifiers, product information, status, holders, purses, eligibility, and related metadata.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetEnrollmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Represents a Green Dot account, including identifiers, product and status information, account holders, purses, eligibility, and related metadata.<br>This class is used to provide a comprehensive view of an account's state, configuration, and associated entities for account management, transfer, and reporting operations. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "accountIdentifier": "d83854b4-4954-4e59-a608-397e8582ed22",
    "accountReferenceNumber": "BUZ1858668",
    "productCode": "50001",
    "currency": "USD",
    "status": "normal",
    "statusReasons": [
      "healthy"
    ],
    "accountStatusChangedDateTime": "2022-02-02T23:25:53.827Z",
    "directDepositInformation": {
      "accountNumber": "101011149772758",
      "routingNumber": "096017418"
    },
    "purses": [
      {
        "purseIdentifier": "0a2210e8-8daf-4dea-bc03-bbf0ea48f3af",
        "purseType": "primary",
        "availableBalance": 0,
        "ledgerBalance": 0,
        "availableBalanceAsOfDateTime": "2022-02-02T21:25:51Z",
        "ledgerBalanceAsOfDateTime": "2022-02-02T21:25:51Z",
        "isHidden": false,
        "status": "active"
      }
    ],
    "accountHolders": [
      {
        "paymentInstruments": [
          {
            "paymentIdentifier": "8eb3d742-2ced-45fd-8bf7-510f140feb8e",
            "paymentInstrumentIdentifier": "dfb9582f-ab16-4ed1-9e09-6c8014e04eec",
            "paymentInstrumentType": "virtual",
            "status": "activated",
            "isPinSet": true,
            "last4Pan": "5645",
            "activatedDateTime": "2022-02-02T23:25:51Z",
            "issuedDateTime": "2022-02-02T23:25:51Z",
            "isPrivateDataViewable": true
          },
          {
            "paymentIdentifier": "8eb3d742-2ced-45fd-8bf7-510f140feb8e",
            "paymentInstrumentIdentifier": "dad27830-7918-4718-a87c-5eb3d1a910b4",
            "paymentInstrumentType": "contactlessEmv",
            "status": "notActivated",
            "isPinSet": true,
            "last4Pan": "5645",
            "issuedDateTime": "2022-02-02T23:25:52Z",
            "isPrivateDataViewable": false
          }
        ],
        "user": {
          "firstName": "BbSqbeCl",
          "lastName": "axuUMkEH",
          "dobStatus": "matched",
          "last4Identity": "9444",
          "identityType": "ssn",
          "userIdentifier": "17cb5e9d-7752-4c76-b553-aab9c5763738",
          "peerTransferAcceptPreference": "manual",
          "status": "active",
          "isPrimaryAccountHolder": true,
          "kycStateData": {
            "ofacStatus": "passed",
            "kycStatus": "passed",
            "kycPendingGate": "healthy"
          }
        },
        "accountHolderIdentifier": "9d4c9d5e-bfe4-41ea-9252-94ab00907036"
      }
    ],
    "termsAcceptances": [
      {
        "termsIdentifier": "privPlcy",
        "termsAcceptanceDateTime": "2022-02-02T15:25:48.443Z",
        "termsAcceptanceFlag": false
      },
      {
        "termsIdentifier": "daa",
        "termsAcceptanceDateTime": "2022-02-02T15:25:48.443Z",
        "termsAcceptanceFlag": true
      },
      {
        "termsIdentifier": "eca",
        "termsAcceptanceDateTime": "2022-02-02T15:25:48.443Z",
        "termsAcceptanceFlag": true
      }
    ],
    "accountCycleDay": 2,
    "productTierKey": 122,
    "cipLevel": "cipLevel8"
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

