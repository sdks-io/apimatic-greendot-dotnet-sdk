
# Get Cash Back Reward Transactions

## Structure

`GetCashBackRewardTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Optional | - |
| `PaymentIdentifier` | `string` | Optional | - |
| `TransactionIdentifier` | `string` | Optional | - |
| `TransactionType` | `string` | Optional | - |
| `TransactionTypeDescription` | `string` | Optional | - |
| `TransactionStatus` | `string` | Optional | - |
| `AccountIdentifier` | `string` | Optional | - |
| `PurseIdentifier` | `string` | Optional | - |
| `Bin` | `string` | Optional | - |
| `Last4Pan` | `string` | Optional | - |
| `Currency` | `string` | Optional | - |
| `PostedDateTime` | `string` | Optional | - |
| `TransactionAmount` | `double?` | Optional | - |
| `Fee` | [`Fee`](../../doc/models/fee.md) | Optional | Represents a fee applied to a transaction or account operation.<br>Contains details such as the fee identifier, type, description, amount, currency, frequency, and localized display name.<br>Used to provide transparency about costs associated with transfers, account actions, or other financial operations. |
| `IsCredit` | `bool?` | Optional | - |
| `NetworkTransactionData` | [`NetworkTransactionData`](../../doc/models/network-transaction-data.md) | Optional | Represents network-specific transaction data, such as merchant, authorization, and card network details. |
| `PostedInternalTransactionData` | [`PostedInternalTransactionData`](../../doc/models/posted-internal-transaction-data.md) | Optional | Represents internal transaction data for posted transactions. |
| `RelatedTransactionIdentifier` | `string` | Optional | - |
| `CategoryCode` | `string` | Optional | - |
| `Feature` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "userIdentifier": "userIdentifier2",
  "paymentIdentifier": "paymentIdentifier0",
  "transactionIdentifier": "transactionIdentifier0",
  "transactionType": "transactionType0",
  "transactionTypeDescription": "transactionTypeDescription4"
}
```

