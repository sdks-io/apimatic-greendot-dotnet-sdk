
# Get Related Transactions Response

Represents the response for a related transactions query.

## Structure

`GetRelatedTransactionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RelatedTransactions` | [`List<GetTransactions>`](../../doc/models/get-transactions.md) | Optional | The list of transactions related to the specified transaction identifier. |
| `Transaction` | [`GetTransactions`](../../doc/models/get-transactions.md) | Optional | Represents a single transaction record with standard transaction details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "relatedTransactions": [
    {
      "userIdentifier": "userIdentifier0",
      "paymentIdentifier": "paymentIdentifier2",
      "transactionIdentifier": "transactionIdentifier8",
      "parentTransactionIdentifier": "parentTransactionIdentifier6",
      "transactionType": "transactionType8"
    }
  ],
  "transaction": {
    "userIdentifier": "userIdentifier8",
    "paymentIdentifier": "paymentIdentifier4",
    "transactionIdentifier": "transactionIdentifier6",
    "parentTransactionIdentifier": "parentTransactionIdentifier8",
    "transactionType": "transactionType6"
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

