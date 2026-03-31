
# Transaction

Represents a financial transaction, including details such as identifiers, type, status, account, amounts, fees, and related network or internal data.

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIdentifier` | `Guid?` | Optional | The unique identifier for the transaction. |
| `TransactionType` | `string` | Optional | The type of transaction (e.g., "credit", "debit", "transfer"). |
| `TransactionStatus` | `string` | Optional | The current status of the transaction (e.g., "pending", "posted", "failed"). |
| `AccountIdentifier` | `Guid?` | Optional | The unique identifier for the account associated with the transaction. |
| `Bin` | `string` | Optional | The Bank Identification Number (BIN) associated with the card used in the transaction. |
| `Last4Pan` | `string` | Optional | The last four digits of the Primary Account Number (PAN) for the card used. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the transaction (e.g., "USD"). |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | The purses (sub-accounts or balance containers) involved in the transaction. |
| `PostedDateTime` | `string` | Optional | The date and time when the transaction was posted, in ISO 8601 format. |
| `TransactionAmount` | `double?` | Optional | The total amount of the transaction. |
| `TotalFeesAmount` | `double?` | Optional | The total amount of fees applied to the transaction, if any. |
| `Fees` | [`List<Fee>`](../../doc/models/fee.md) | Optional | The list of individual fees applied to the transaction. |
| `IsCredit` | `bool?` | Optional | Indicates whether the transaction is a credit (true) or debit (false). |
| `NetworkTransactionData` | [`NetworkTransactionData`](../../doc/models/network-transaction-data.md) | Optional | Represents network-specific transaction data, such as merchant, authorization, and card network details. |
| `PostedInternalTransactionData` | [`PostedInternalTransactionData`](../../doc/models/posted-internal-transaction-data.md) | Optional | Represents internal transaction data for posted transactions. |

## Example (as JSON)

```json
{
  "transactionIdentifier": "00000fb4-0000-0000-0000-000000000000",
  "transactionType": "transactionType0",
  "transactionStatus": "transactionStatus2",
  "accountIdentifier": "0000093e-0000-0000-0000-000000000000",
  "bin": "bin4"
}
```

