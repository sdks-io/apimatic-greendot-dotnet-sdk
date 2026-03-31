
# P2 P Transfer

Represents a peer-to-peer (P2P) transfer, including identifiers, participants, amounts, status, and related metadata.

## Structure

`P2PTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the P2P transfer. |
| `Date` | `string` | Optional | The transaction date, typically formatted as an ISO 8601 string. |
| `IsSource` | `bool?` | Optional | Indicates whether the current account is the source of the transfer (true) or the destination (false). |
| `TransferType` | `string` | Optional | The type of transfer (e.g., "P2P", "eGift", "ACH"). |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "pending", "completed", "failed"). |
| `TransferStatusReason` | `string` | Optional | The reason for the current transfer status, if applicable. |
| `Initiator` | `string` | Optional | The initiator of the transfer (e.g., "user", "system", "partner"). |
| `TransactionAmount` | `double?` | Optional | The amount of the transfer. |
| `Memo` | `string` | Optional | An optional memo or note associated with the transfer. |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the transaction, if different from the transfer identifier. |
| `PaymentSource` | `string` | Optional | The payment source for the transfer (e.g., "bank", "card", "wallet"). |
| `Description` | `string` | Optional | A description of the transaction. |
| `SourceInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |
| `TargetInformation` | [`Consumer`](../../doc/models/consumer.md) | Optional | Represents consumer information used as the source or target in a transfer operation.<br>Contains account, purse, and personal details, as well as merchant and funding source information.<br>Used to provide context about the sender or recipient in transfer-related APIs, including display and reporting. |
| `TransDetails` | [`List<EGiftDetail>`](../../doc/models/e-gift-detail.md) | Optional | The list of eGift transaction details associated with this transfer, if applicable. |
| `ExpectedFundingDate` | `DateTime?` | Optional | The expected funding date for the transfer, if available. |
| `BankAccountType` | `string` | Optional | The type of bank account used for the transfer (e.g., "Checking", "Savings"). |
| `BankName` | `string` | Optional | The name of the bank associated with the transfer. |
| `Last4BankAccountNumber` | `string` | Optional | The last four digits of the bank account number used in the transfer. |
| `AchTransferStatus` | `string` | Optional | The status of the associated ACH transfer, if applicable. |
| `OriginalTransactionAmount` | `double?` | Optional | The original transaction amount that triggered the creation of this transfer (e.g., for savings vault operations). |
| `TransactionClassKey` | `string` | Optional | The transaction class key for the transaction. |
| `TransactionClassDescription` | `string` | Optional | The transaction class friendly description if available, otherwise the transaction class description. |
| `LedgerBalance` | `double?` | Optional | The ledger balance at the time of the transfer, if available. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier0",
  "date": "date0",
  "isSource": false,
  "transferType": "transferType8",
  "transferStatus": "transferStatus8"
}
```

