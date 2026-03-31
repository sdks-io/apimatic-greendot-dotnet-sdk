
# Get Overdraft Transactions Response

Represents the response for an overdraft transactions query.

## Structure

`GetOverdraftTransactionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | Unique identifier for the account whose overdraft transactions are being retrieved. |
| `OverdraftTransactions` | [`List<OverdraftTransaction>`](../../doc/models/overdraft-transaction.md) | Optional | The list of overdraft transactions returned by the query. |
| `TotalAllowedTransactions` | `string` | Optional | The total number of allowed overdraft transactions for the account. |
| `LastTransactionDate` | `DateTime?` | Optional | The date and time of the last overdraft transaction in the result set. |
| `AccountSubscriptionReinstatementReasonKey` | `string` | Optional | The reinstatement reason key for the account subscription. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "overdraftTransactions": [
    {
      "establishmentCategory": "establishmentCategory4",
      "establishmentName": "establishmentName2",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "transactionAmount": 13.92,
      "overdraftFee": 39.0
    }
  ],
  "totalAllowedTransactions": "totalAllowedTransactions8",
  "lastTransactionDate": "2016-03-13T12:52:32.123Z",
  "accountSubscriptionReinstatementReasonKey": "accountSubscriptionReinstatementReasonKey0"
}
```

