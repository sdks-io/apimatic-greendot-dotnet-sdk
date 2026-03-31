
# Search Transfer

Search Transfer – Contains detailed information about a single transfer, including status, amounts, card/bank details, and fee breakdown.

## Structure

`SearchTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferId` | `string` | Optional | Unique identifier for the transfer. |
| `CustomerToken` | `string` | Optional | Unique customer token associated with the transfer. |
| `TransferStatus` | `string` | Optional | Status of the transfer (e.g., Pending, Completed, Failed). |
| `TransferStatusReason` | `string` | Optional | Reason for the transfer status, if applicable. |
| `TransactionDate` | `DateTime?` | Optional | Date and time of the transaction. |
| `TransactionDescription` | `string` | Optional | Description of the transaction. |
| `TransferType` | `string` | Optional | Type of transfer (e.g., ACH, Card, Wire). |
| `AuthorizationAmount` | `double?` | Optional | The authorized amount for the transfer. |
| `TotalFeeAmount` | `double?` | Optional | The total fee amount charged for the transfer. |
| `ActualLoadAmount` | `double?` | Optional | The actual amount loaded or transferred after fees. |
| `ProgramCode` | `string` | Optional | Program code associated with the transfer. |
| `BankName` | `string` | Optional | Name of the bank involved in the transfer. |
| `NickName` | `string` | Optional | Nickname for the card or bank account involved in the transfer. |
| `CardType` | `string` | Optional | Type of card used in the transfer (e.g., Debit, Credit). |
| `Bin` | `string` | Optional | Bank Identification Number (BIN) of the card. |
| `Last4Digits` | `string` | Optional | Last four digits of the card or account number. |
| `Processor` | `string` | Optional | Name of the processor handling the transfer. |
| `FeeDetails` | [`List<FeeDetailModel>`](../../doc/models/fee-detail-model.md) | Optional | List of fee details applied to the transfer.<br>Each Gd.Bos.DataTransfer.Response.FeeDetailModel contains the type and amount of a fee. |

## Example (as JSON)

```json
{
  "transferId": "transferId2",
  "customerToken": "customerToken2",
  "transferStatus": "transferStatus8",
  "transferStatusReason": "transferStatusReason4",
  "transactionDate": "2016-03-13T12:52:32.123Z"
}
```

