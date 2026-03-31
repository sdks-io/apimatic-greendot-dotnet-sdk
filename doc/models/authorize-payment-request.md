
# Authorize Payment Request

Represents a request to authorize a payment transaction.
Contains transaction, card, merchant, and terminal details for payment authorization.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`AuthorizePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageType` | `string` | Optional | The type of message for the payment authorization (e.g., "Authorization", "Advice"). |
| `PaymentInstrumentIdentifier` | `string` | Optional | The identifier of the payment instrument used for the transaction (e.g., card or account number). |
| `EncryptedCardData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the payment transaction. |
| `SystemTraceNumber` | `string` | Optional | The system trace number for the transaction, used for tracking and reconciliation. |
| `TransactionCode` | `string` | Optional | The transaction code indicating the type of transaction (e.g., purchase, refund). |
| `AccountType` | `string` | Optional | The type of account involved in the transaction (e.g., "Checking", "Savings", "Credit"). |
| `PosEntryMode` | [`PosEntryMode`](../../doc/models/pos-entry-mode.md) | Optional | Represents the point-of-sale entry mode details for a payment transaction.<br>Contains card input, authentication, and terminal capability information. |
| `TransactionAmount` | `double?` | Optional | The authorized transaction amount. |
| `TransactionCurrency` | `string` | Optional | The currency code for the transaction (e.g., "USD", "EUR"). |
| `TransactionFeeAmount` | `double?` | Optional | The transaction fee amount, if applicable. |
| `TransmissionDateTime` | `string` | Optional | The transmission date and time of the transaction, formatted as a string. |
| `LocalDateTime` | `string` | Optional | The local date and time of the transaction, formatted as a string. |
| `SettlementDateTime` | `string` | Optional | The settlement date and time for the transaction, formatted as a string. |
| `AcquiringCountryCode` | `string` | Optional | The acquiring country code for the transaction. |
| `CardSequenceNumber` | `string` | Optional | The card sequence number, used for multi-card accounts. |
| `FunctionCode` | `string` | Optional | The function code for the transaction, indicating specific processing logic. |
| `MessageReasonCode` | `int?` | Optional | The message reason code, used for specific transaction scenarios. |
| `Merchant` | [`Merchant`](../../doc/models/merchant.md) | Optional | Represents merchant details for a payment transaction.<br>Contains merchant identification, industry, and address information. |
| `OriginalAmount` | `double?` | Optional | The original transaction amount, used for reversals or adjustments. |
| `AcquirerId` | `string` | Optional | The acquirer identifier for the transaction. |
| `RetrievalReferenceNumber` | `string` | Optional | The retrieval reference number for the transaction, used for audit and dispute purposes. |
| `TerminalIdentifier` | `string` | Optional | The terminal identifier where the transaction was processed. |
| `OriginalTransactionForReversal` | [`OriginalTransactionForReversal`](../../doc/models/original-transaction-for-reversal.md) | Optional | Represents the original transaction details for a reversal operation.<br>Contains identifiers and timestamps for the original transaction. |
| `ECommerceIndicator` | `string` | Optional | The e-commerce indicator for the transaction, specifying online or card-not-present status. |

## Example (as JSON)

```json
{
  "messageType": "messageType4",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier2",
  "encryptedCardData": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash4",
    "data": "data2"
  },
  "transactionIdentifier": "transactionIdentifier0",
  "systemTraceNumber": "systemTraceNumber0"
}
```

