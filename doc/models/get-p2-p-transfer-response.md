
# Get P2 P Transfer Response

Represents the response containing details of a peer-to-peer (P2P) transfer.

## Structure

`GetP2PTransferResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`P2PTransfer`](../../doc/models/p2-p-transfer.md) | Optional | Represents a peer-to-peer (P2P) transfer, including identifiers, participants, amounts, status, and related metadata. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transfer": {
    "transferIdentifier": "transferIdentifier4",
    "date": "date4",
    "isSource": false,
    "transferType": "transferType6",
    "transferStatus": "transferStatus4"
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

