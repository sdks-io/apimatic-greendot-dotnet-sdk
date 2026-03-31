
# Get Ach Transfers Response

Represents the response containing a list of ACH (Automated Clearing House) transfers for an account.

## Structure

`GetAchTransfersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalRecordCount` | `int?` | Optional | The total number of ACH transfer records matching the request criteria. |
| `Transfers` | [`List<Transfer>`](../../doc/models/transfer.md) | Optional | The list of ACH or account transfers for the account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "totalRecordCount": 110,
  "transfers": [
    {
      "achTransferType": "achTransferType4",
      "transferIdentifier": "transferIdentifier0",
      "accountIdentifier": "accountIdentifier6",
      "submissionDateTime": "2016-03-13T12:52:32.123Z",
      "transactionAmount": 216.72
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

