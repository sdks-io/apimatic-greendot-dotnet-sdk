
# Get Direct Deposits Response Error Exception

Represents the response for a direct deposit transactions query.

*This model accepts additional fields of type object.*

## Structure

`GetDirectDepositsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DirectDeposits` | [`List<DirectDeposit>`](../../doc/models/direct-deposit.md) | Optional | The list of direct deposit transactions returned by the query. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "directDeposits": [
    {
      "achCategory": "achCategory2",
      "achTranCode": "achTranCode4",
      "isEarlyDirectDeposit": false,
      "achBatchEntryStatus": "achBatchEntryStatus2",
      "amount": 221.48
    },
    {
      "achCategory": "achCategory2",
      "achTranCode": "achTranCode4",
      "isEarlyDirectDeposit": false,
      "achBatchEntryStatus": "achBatchEntryStatus2",
      "amount": 221.48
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

