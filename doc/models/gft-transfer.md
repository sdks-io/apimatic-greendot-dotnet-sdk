
# Gft Transfer

Represents the details of a Green Dot Funds Transfer (GFT) operation.
Contains comprehensive information about the transfer, including identifiers, status, transaction and fee amounts, processor and network details, and a breakdown of applied fees.
Used in transfer-related responses to provide a complete view of the transfer's outcome, financials, and processing context.

## Structure

`GftTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferId` | `string` | Optional | The unique identifier for the transfer. |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "pending", "completed", "failed"). |
| `TransferStatusReason` | `string` | Optional | The reason for the current transfer status, if applicable. |
| `ExternalReferenceId` | `string` | Optional | The external reference identifier for the transfer, if provided by an external system.<br>This property is not serialized in the response payload. |
| `TransactionDate` | `DateTime?` | Optional | The date and time when the transaction was processed. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the transfer (e.g., "USD"). |
| `TransactionAmount` | `double?` | Optional | The amount involved in the transfer. |
| `TotalFeeAmount` | `double?` | Optional | The total amount of fees applied to the transfer. |
| `TotalTransactionAmount` | `double?` | Optional | The total transaction amount, including fees. |
| `FeeDetails` | [`List<FeeDetailModel>`](../../doc/models/fee-detail-model.md) | Optional | A collection of fee details applied to the transfer, including type and amount for each fee. |
| `TotalTransactionNetAmount` | `double?` | Optional | The net amount of the transaction after deducting fees. |
| `Processor` | `string` | Optional | The name or code of the payment processor that handled the transfer. |
| `Network` | `string` | Optional | The name or code of the payment network used for the transfer. |

## Example (as JSON)

```json
{
  "transferId": "transferId0",
  "transferStatus": "transferStatus0",
  "transferStatusReason": "transferStatusReason2",
  "externalReferenceId": "externalReferenceId0",
  "transactionDate": "2016-03-13T12:52:32.123Z"
}
```

