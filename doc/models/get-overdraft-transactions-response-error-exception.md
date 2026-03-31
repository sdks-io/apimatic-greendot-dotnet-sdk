
# Get Overdraft Transactions Response Error Exception

Represents the response for an overdraft transactions query.

*This model accepts additional fields of type object.*

## Structure

`GetOverdraftTransactionsResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | Unique identifier for the account whose overdraft transactions are being retrieved. |
| `OverdraftTransactions` | [`List<OverdraftTransaction>`](../../doc/models/overdraft-transaction.md) | Optional | The list of overdraft transactions returned by the query. |
| `TotalAllowedTransactions` | `string` | Optional | The total number of allowed overdraft transactions for the account. |
| `LastTransactionDate` | `DateTime?` | Optional | The date and time of the last overdraft transaction in the result set. |
| `AccountSubscriptionReinstatementReasonKey` | `string` | Optional | The reinstatement reason key for the account subscription. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier2",
  "overdraftTransactions": [
    {
      "establishmentCategory": "establishmentCategory4",
      "establishmentName": "establishmentName2",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "transactionAmount": 13.92,
      "overdraftFee": 39.0
    },
    {
      "establishmentCategory": "establishmentCategory4",
      "establishmentName": "establishmentName2",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "transactionAmount": 13.92,
      "overdraftFee": 39.0
    },
    {
      "establishmentCategory": "establishmentCategory4",
      "establishmentName": "establishmentName2",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "transactionAmount": 13.92,
      "overdraftFee": 39.0
    }
  ],
  "totalAllowedTransactions": "totalAllowedTransactions6",
  "lastTransactionDate": "2016-03-13T12:52:32.123Z",
  "accountSubscriptionReinstatementReasonKey": "accountSubscriptionReinstatementReasonKey8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

