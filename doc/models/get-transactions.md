
# Get Transactions

Represents a single transaction record with standard transaction details.

## Structure

`GetTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Optional | Unique identifier for the user associated with the transaction. |
| `PaymentIdentifier` | `string` | Optional | Unique identifier for the payment associated with the transaction. |
| `TransactionIdentifier` | `string` | Optional | Unique identifier for the transaction. |
| `ParentTransactionIdentifier` | `string` | Optional | Identifier of the parent transaction. |
| `TransactionType` | `string` | Optional | The type of transaction. |
| `TransactionTypeDescription` | `string` | Optional | Human-readable description of the transaction type. |
| `TransactionStatus` | `string` | Optional | The status of the transaction. |
| `AccountIdentifier` | `string` | Optional | Unique identifier for the account associated with the transaction. |
| `PurseIdentifier` | `string` | Optional | Unique identifier for the purse associated with the transaction. |
| `Bin` | `string` | Optional | Bank Identification Number (BIN) associated with the card used in the transaction. |
| `Last4Pan` | `string` | Optional | Last four digits of the Primary Account Number (PAN) used in the transaction. |
| `Currency` | `string` | Optional | Represents the currency code for the transaction. |
| `PostedDateTime` | `string` | Optional | Date and time when the transaction was posted. |
| `TransactionAmount` | `double?` | Optional | The amount of the transaction. |
| `Fee` | [`Fee`](../../doc/models/fee.md) | Optional | Represents a fee applied to a transaction or account operation.<br>Contains details such as the fee identifier, type, description, amount, currency, frequency, and localized display name.<br>Used to provide transparency about costs associated with transfers, account actions, or other financial operations. |
| `IsCredit` | `bool?` | Optional | Indicates whether the transaction is a credit (true) or other type of transaction (false). |
| `NetworkTransactionData` | [`NetworkTransactionData`](../../doc/models/network-transaction-data.md) | Optional | Represents network-specific transaction data, such as merchant, authorization, and card network details. |
| `PostedInternalTransactionData` | [`PostedInternalTransactionData`](../../doc/models/posted-internal-transaction-data.md) | Optional | Represents internal transaction data for posted transactions. |
| `RetrievalReferenceNumber` | `string` | Optional | Retrieval reference number for the transaction. |

## Example (as JSON)

```json
{
  "userIdentifier": "userIdentifier0",
  "paymentIdentifier": "paymentIdentifier2",
  "transactionIdentifier": "transactionIdentifier8",
  "parentTransactionIdentifier": "parentTransactionIdentifier6",
  "transactionType": "transactionType8"
}
```

