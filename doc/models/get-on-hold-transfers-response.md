
# Get on Hold Transfers Response

Represents the response containing a list of on-hold transfers for an account.

## Structure

`GetOnHoldTransfersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfers` | [`List<TransferDetail>`](../../doc/models/transfer-detail.md) | Optional | The list of transfers that are currently on hold. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transfers": [
    {
      "transferIdentifier": "transferIdentifier0",
      "accountIdentifier": "accountIdentifier6",
      "initiator": "initiator2",
      "transferType": "transferType8",
      "isSource": false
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

