
# Get Transactions Response Error Exception

Represents the response for a transaction list request.

*This model accepts additional fields of type object.*

## Structure

`GetTransactionsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalRecordCount` | `int?` | Optional | The total number of transaction records matching the query. |
| `Transactions` | [`List<GetTransactions>`](../../doc/models/get-transactions.md) | Optional | The list of transactions returned by the query. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "totalRecordCount": 94,
  "transactions": [
    {
      "userIdentifier": "userIdentifier8",
      "paymentIdentifier": "paymentIdentifier4",
      "transactionIdentifier": "transactionIdentifier6",
      "parentTransactionIdentifier": "parentTransactionIdentifier8",
      "transactionType": "transactionType4"
    },
    {
      "userIdentifier": "userIdentifier8",
      "paymentIdentifier": "paymentIdentifier4",
      "transactionIdentifier": "transactionIdentifier6",
      "parentTransactionIdentifier": "parentTransactionIdentifier8",
      "transactionType": "transactionType4"
    },
    {
      "userIdentifier": "userIdentifier8",
      "paymentIdentifier": "paymentIdentifier4",
      "transactionIdentifier": "transactionIdentifier6",
      "parentTransactionIdentifier": "parentTransactionIdentifier8",
      "transactionType": "transactionType4"
    }
  ],
  "responseDetails": [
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

