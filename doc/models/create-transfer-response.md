
# Create Transfer Response

Create Transfer Response – Contains the result of a transfer creation operation.
Used to confirm the creation and provide details of the transfer transaction.

## Structure

`CreateTransferResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transaction` | [`TransactionOutput`](../../doc/models/transaction-output.md) | Optional | Transaction Output – Represents the details of a disbursement transaction.<br>Used to provide transaction attributes such as identifiers, status, claim code, fees, allowed amount, funds availability, and description in transfer-related responses. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transaction": {
    "transferIdentifier": "transferIdentifier4",
    "status": "status0",
    "claimCode": "claimCode4",
    "claimExpirationDate": "claimExpirationDate8",
    "fees": [
      {
        "feeAmount": 100.86,
        "feeType": "feeType4"
      },
      {
        "feeAmount": 100.86,
        "feeType": "feeType4"
      },
      {
        "feeAmount": 100.86,
        "feeType": "feeType4"
      }
    ]
  },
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

