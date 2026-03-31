
# Generate Barcode Request

Generate Barcode Request – Represents the data required to generate a new barcode for an eCash partner (retailer).
Used to initiate the creation of a barcode for cash transactions, specifying account, partner, amount, location, and recipient details.

## Structure

`GenerateBarcodeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PartnerId` | `string` | Optional | The unique identifier of the eCash partner (retailer) for which the barcode is generated. |
| `Amount` | `double?` | Optional | The transaction amount to be associated with the barcode, if applicable. |
| `ZipCode` | `string` | Optional | The ZIP code relevant to the transaction or location. |
| `TransactionType` | [`TransactionType?`](../../doc/models/transaction-type.md) | Optional | The type of eCash transaction (e.g., "send", "load"). |
| `Recipient` | [`Recipient`](../../doc/models/recipient.md) | Optional | Recipient – Represents the recipient of an eCash transaction.<br>Used to provide recipient details such as phone number, first name, and last name for barcode generation and eCash operations. |
| `Memo` | `string` | Optional | An optional memo or note to include with the barcode transaction. |
| `GeoLocation` | [`GeoLocation`](../../doc/models/geo-location.md) | Optional | GeoLocation – Represents a geographic location using latitude and longitude coordinates.<br>Used to specify the physical location for eCash partner searches, barcode generation, and other location-based operations. |

## Example (as JSON)

```json
{
  "partnerId": "partnerId4",
  "amount": 60.58,
  "zipCode": "zipCode8",
  "transactionType": "None",
  "recipient": {
    "phonenumber": "phonenumber6",
    "firstname": "firstname6",
    "lastname": "lastname8"
  }
}
```

