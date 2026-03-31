
# Get All P2 P Transfer Response Error Exception

Represents the response containing a list of all peer-to-peer (P2P) transfers.

*This model accepts additional fields of type object.*

## Structure

`GetAllP2PTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`List<P2PTransfer>`](../../doc/models/p2-p-transfer.md) | Optional | The list of P2P transfers matching the request criteria. |
| `TotalRecordCount` | `int?` | Optional | The total number of P2P transfer records matching the request criteria. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": [
    {
      "transferIdentifier": "transferIdentifier4",
      "date": "date4",
      "isSource": false,
      "transferType": "transferType6",
      "transferStatus": "transferStatus4"
    },
    {
      "transferIdentifier": "transferIdentifier4",
      "date": "date4",
      "isSource": false,
      "transferType": "transferType6",
      "transferStatus": "transferStatus4"
    }
  ],
  "totalRecordCount": 102,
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

