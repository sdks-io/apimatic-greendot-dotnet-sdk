
# Get on Hold Transfers Response Error Exception

Represents the response containing a list of on-hold transfers for an account.

*This model accepts additional fields of type object.*

## Structure

`GetOnHoldTransfersResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfers` | [`List<TransferDetail>`](../../doc/models/transfer-detail.md) | Optional | The list of transfers that are currently on hold. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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
    },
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

