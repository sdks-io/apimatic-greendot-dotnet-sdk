
# Waived Fee

Represents details of a waived fee for an account or transaction.
Contains the amount waived, description, date waived, transaction type, and transaction status.
Used in fee waiver responses and related operations.

## Structure

`WaivedFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeeAmountWaived` | `double?` | Optional | The amount of the fee that was waived. |
| `Description` | `string` | Optional | The description of the waived fee. |
| `DateWaived` | `string` | Optional | The date the fee was waived, formatted as a string (e.g., "yyyy-MM-dd"). |
| `TransactionType` | `string` | Optional | The type of transaction associated with the waived fee (e.g., "ACH", "Check"). |
| `TransactionStatus` | `string` | Optional | The status of the transaction associated with the waived fee (e.g., "Completed", "Pending"). |

## Example (as JSON)

```json
{
  "feeAmountWaived": 133.96,
  "description": "description0",
  "dateWaived": "dateWaived4",
  "transactionType": "transactionType4",
  "transactionStatus": "transactionStatus8"
}
```

