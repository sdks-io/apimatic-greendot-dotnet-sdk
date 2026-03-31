
# Barcode Details

Barcode Details – Represents extended information about a barcode generated for eCash transactions.
Used to provide additional context for a barcode, including partner, program, product, recipient, transaction type, and memo details in barcode-related responses.
Inherits core barcode properties from Gd.Bos.DataTransfer.Barcode.

## Structure

`BarcodeDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PartnerId` | `string` | Optional | The unique identifier of the eCash partner (retailer) associated with the barcode. |
| `PartnerName` | `string` | Optional | The display name of the eCash partner (retailer). |
| `ProgramCode` | `string` | Optional | The program code associated with the barcode and transaction. |
| `ProductCode` | `string` | Optional | The product code associated with the barcode and transaction. |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the barcode. |
| `Amount` | `double?` | Optional | The transaction amount associated with the barcode, if applicable. Overrides the base Gd.Bos.DataTransfer.Barcode.Amount. |
| `Recipient` | [`Recipient`](../../doc/models/recipient.md) | Optional | Recipient – Represents the recipient of an eCash transaction.<br>Used to provide recipient details such as phone number, first name, and last name for barcode generation and eCash operations. |
| `Memo` | `string` | Optional | An optional memo or note associated with the barcode transaction. |
| `TransactionType` | [`TransactionType?`](../../doc/models/transaction-type.md) | Optional | The type of eCash transaction (e.g., "send", "load"). |
| `ZipCode` | `string` | Optional | The ZIP code relevant to the transaction or location. |
| `BarcodeStatus` | [`BarcodeStatus?`](../../doc/models/barcode-status.md) | Optional | The current status of the barcode (e.g., New, Pending, Consumed, Voided, Expired, Cancelled, Declined).<br>See Gd.Bos.DataTransfer.Barcode.BarcodeStatus. |
| `BarcodeNumber` | `string` | Optional | The encoded barcode number, typically used for scanning at a retailer. |
| `BarcodeHumanReadable` | `string` | Optional | The human-readable representation of the barcode, suitable for display or manual entry. |
| `BarcodeExpirationDateTime` | `DateTime?` | Optional | The expiration date and time of the barcode (UTC).<br>After this date, the barcode is no longer valid for transactions. |
| `FaceFee` | `double?` | Optional | The face fee (in USD) associated with using this barcode, if applicable. |

## Example (as JSON)

```json
{
  "partnerId": "partnerId0",
  "partnerName": "partnerName4",
  "programCode": "programCode2",
  "productCode": "productCode4",
  "accountIdentifier": "accountIdentifier4"
}
```

