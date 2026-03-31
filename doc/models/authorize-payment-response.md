
# Authorize Payment Response

Represents the response returned after authorizing a payment transaction.
Contains transaction identifiers, amounts, approval codes, and related metadata.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`AuthorizePaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageType` | `string` | Optional | The type of message returned for the payment authorization (e.g., "Authorization", "Advice"). |
| `PaymentInstrumentIdentifier` | `string` | Optional | The identifier of the payment instrument used for the transaction (e.g., card or account number). |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the payment transaction. |
| `SystemTraceNumber` | `string` | Optional | The system trace number for the transaction, used for tracking and reconciliation. |
| `RetrievalReferenceNumber` | `string` | Optional | The retrieval reference number for the transaction, used for audit and dispute purposes. |
| `TransactionAmount` | `double?` | Optional | The authorized transaction amount. |
| `TransactionCurrency` | `string` | Optional | The currency code for the transaction (e.g., "USD", "EUR"). |
| `ApprovalCode` | `string` | Optional | The approval code returned by the payment network or processor. |
| `ActionCode` | `string` | Optional | The action code indicating the result of the authorization (e.g., "00" for approved, "05" for declined). |
| `AdditionalAmount` | `double?` | Optional | Any additional amount authorized or related to the transaction (e.g., cashback). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "messageType": "messageType0",
  "paymentInstrumentIdentifier": "paymentInstrumentIdentifier8",
  "transactionIdentifier": "transactionIdentifier4",
  "systemTraceNumber": "systemTraceNumber6",
  "retrievalReferenceNumber": "retrievalReferenceNumber0"
}
```

