
# Barcode

Barcode – Represents a barcode generated for eCash transactions.
Used to provide details about the barcode status, value, expiration, and associated transaction amounts in barcode-related responses.

## Structure

`Barcode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BarcodeStatus` | [`BarcodeStatus?`](../../doc/models/barcode-status.md) | Optional | The current status of the barcode (e.g., New, Pending, Consumed, Voided, Expired, Cancelled, Declined).<br>See Gd.Bos.DataTransfer.Barcode.BarcodeStatus. |
| `BarcodeNumber` | `string` | Optional | The encoded barcode number, typically used for scanning at a retailer. |
| `BarcodeHumanReadable` | `string` | Optional | The human-readable representation of the barcode, suitable for display or manual entry. |
| `BarcodeExpirationDateTime` | `DateTime?` | Optional | The expiration date and time of the barcode (UTC).<br>After this date, the barcode is no longer valid for transactions. |
| `FaceFee` | `double?` | Optional | The face fee (in USD) associated with using this barcode, if applicable. |
| `Amount` | `double?` | Optional | The transaction amount associated with the barcode, if applicable. |

## Example (as JSON)

```json
{
  "barcodeStatus": "Cancelled",
  "barcodeNumber": "barcodeNumber4",
  "barcodeHumanReadable": "barcodeHumanReadable2",
  "barcodeExpirationDateTime": "2016-03-13T12:52:32.123Z",
  "faceFee": 99.26
}
```

