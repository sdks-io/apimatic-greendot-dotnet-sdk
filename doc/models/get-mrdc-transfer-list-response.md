
# Get Mrdc Transfer List Response

Represents the response containing a list of Mobile Remote Deposit Capture (MRDC) transfers.

## Structure

`GetMrdcTransferListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalRecordCount` | `int?` | Optional | The total number of MRDC transfer records matching the request criteria. |
| `Transfers` | [`List<MrdcTransfer>`](../../doc/models/mrdc-transfer.md) | Optional | The list of MRDC transfers for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "totalRecordCount": 228,
  "transfers": [
    {
      "accountIdentifier": "accountIdentifier6",
      "transferIdentifier": "transferIdentifier0",
      "transferStatus": "transferStatus8",
      "checkDeposit": {
        "checkDepositStatus": "checkDepositStatus4",
        "checkDepositSubStatus": "checkDepositSubStatus8",
        "transactionAmount": 76.28,
        "checkSubmitDate": "checkSubmitDate4",
        "fundsAvailableDate": "fundsAvailableDate4"
      },
      "submissionDateTime": "submissionDateTime4"
    },
    {
      "accountIdentifier": "accountIdentifier6",
      "transferIdentifier": "transferIdentifier0",
      "transferStatus": "transferStatus8",
      "checkDeposit": {
        "checkDepositStatus": "checkDepositStatus4",
        "checkDepositSubStatus": "checkDepositSubStatus8",
        "transactionAmount": 76.28,
        "checkSubmitDate": "checkSubmitDate4",
        "fundsAvailableDate": "fundsAvailableDate4"
      },
      "submissionDateTime": "submissionDateTime4"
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
  ]
}
```

