
# Get Mrdc Transfer Response

Represents the response containing details of a Mobile Remote Deposit Capture (MRDC) transfer.

## Structure

`GetMrdcTransferResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`MrdcTransfer`](../../doc/models/mrdc-transfer.md) | Optional | Represents the details of a Mobile Remote Deposit Capture (MRDC) transfer.<br>Contains information about the submitted check deposit, including account and transfer identifiers,<br>transfer status, check deposit details, and the submission timestamp. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transfer": {
    "accountIdentifier": "accountIdentifier0",
    "transferIdentifier": "transferIdentifier4",
    "transferStatus": "transferStatus4",
    "checkDeposit": {
      "checkDepositStatus": "checkDepositStatus4",
      "checkDepositSubStatus": "checkDepositSubStatus8",
      "transactionAmount": 76.28,
      "checkSubmitDate": "checkSubmitDate4",
      "fundsAvailableDate": "fundsAvailableDate4"
    },
    "submissionDateTime": "submissionDateTime8"
  },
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

