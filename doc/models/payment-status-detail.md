
# Payment Status Detail

Represents the status details of a single purchase transaction.
Contains transaction identifiers, amounts, approval codes, action codes, and additional metadata.

## Structure

`PaymentStatusDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageType` | `string` | Optional | The type of message returned for the payment status (e.g., "Authorization", "Advice"). |
| `PaymentInstrumentIdentifier` | `string` | Optional | The identifier of the payment instrument used for the transaction (e.g., card or account number). |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the payment transaction. |
| `SystemTraceNumber` | `string` | Optional | The system trace number for the transaction, used for tracking and reconciliation. |
| `RetrievalReferenceNumber` | `string` | Optional | The retrieval reference number for the transaction, used for audit and dispute purposes. |
| `TransactionAmount` | `double?` | Optional | The authorized transaction amount. |
| `TransactionCurrency` | `string` | Optional | The currency code for the transaction (e.g., "USD", "EUR"). |
| `ApprovalCode` | `string` | Optional | The approval code returned by the payment network or processor. |
| `ActionCode` | `string` | Optional | The action code indicating the result of the transaction (e.g., "00" for approved, "05" for declined). |
| `ActionReason` | `string` | Optional | The reason for the action code, providing additional context for the transaction result. |
| `AdditionalAmount` | `double?` | Optional | Any additional amount authorized or related to the transaction (e.g., cashback). |

## Example (as JSON)

```json
{
  "messageType": "messageType4",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier2",
  "transactionIdentifier": "transactionIdentifier0",
  "systemTraceNumber": "systemTraceNumber0",
  "retrievalReferenceNumber": "retrievalReferenceNumber4"
}
```

