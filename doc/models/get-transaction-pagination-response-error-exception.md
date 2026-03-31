
# Get Transaction Pagination Response Error Exception

Represents the response for a paginated transaction list request.

*This model accepts additional fields of type object.*

## Structure

`GetTransactionPaginationResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Pagination` | [`Pagination`](../../doc/models/pagination.md) | Optional | Contains pagination information for paginated API responses. |
| `Transactions` | [`List<GetTransactions>`](../../doc/models/get-transactions.md) | Optional | List of transactions returned by the query. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "pagination": {
    "offset": 240,
    "limit": 80,
    "firstPage": false,
    "lastPage": false
  },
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

