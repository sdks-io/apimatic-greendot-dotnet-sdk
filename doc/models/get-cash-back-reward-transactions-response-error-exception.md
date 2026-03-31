
# Get Cash Back Reward Transactions Response Error Exception

*This model accepts additional fields of type object.*

## Structure

`GetCashBackRewardTransactionsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalCashBackRewardRecordCount` | `int?` | Optional | - |
| `Transactions` | [`List<GetCashBackRewardTransactions>`](../../doc/models/get-cash-back-reward-transactions.md) | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "totalCashBackRewardRecordCount": 76,
  "transactions": [
    {
      "userIdentifier": "userIdentifier8",
      "paymentIdentifier": "paymentIdentifier4",
      "transactionIdentifier": "transactionIdentifier6",
      "transactionType": "transactionType4",
      "transactionTypeDescription": "transactionTypeDescription8"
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

