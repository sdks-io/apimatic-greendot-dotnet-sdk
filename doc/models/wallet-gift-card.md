
# Wallet Gift Card

Represents a wallet gift card, including its identification, balance, barcode details, and purchase information.

## Structure

`WalletGiftCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EGiftId` | `string` | Optional | Gets or sets the unique identifier for the e-gift card. |
| `AccountNumber` | `string` | Optional | Gets or sets the account number associated with the gift card. |
| `Pin` | `string` | Optional | Gets or sets the PIN code for the gift card. |
| `Barcode3RdLineData` | `string` | Optional | Gets or sets the third line data for the barcode, if applicable. |
| `BarcodeType` | `string` | Optional | Gets or sets the type of barcode used for the gift card. |
| `BarcodeCharacteristics` | [`List<BarcodeCharacteristics>`](../../doc/models/barcode-characteristics.md) | Optional | Gets or sets the set of barcode characteristics associated with the gift card.<br><br>**Constraints**: *Unique Items Required* |
| `Balance` | `double?` | Optional | Gets or sets the current balance of the gift card. |
| `BalanceAsOfDate` | `DateTime?` | Optional | Gets or sets the date and time when the balance was last checked. |
| `NumberOfTimesBalanceChecked` | `int?` | Optional | Gets or sets the number of times the balance has been checked. |
| `CardImage` | `string` | Optional | Gets or sets the image associated with the card. |
| `BrandName` | `string` | Optional | Gets or sets the brand name of the gift card. |
| `ProductName` | `string` | Optional | Gets or sets the product name of the gift card. |
| `MaxBalanceCheckAllowed` | `int?` | Optional | Gets or sets the maximum number of times the balance can be checked. |
| `PurchaseDate` | `DateTime?` | Optional | Gets or sets the date when the gift card was purchased. |
| `PurchaseAmount` | `double?` | Optional | Gets or sets the amount for which the gift card was purchased. |
| `Status` | `bool?` | Optional | Gets or sets a value indicating whether the gift card is active. |
| `ProductType` | [`ProductType?`](../../doc/models/product-type.md) | Optional | Gets or sets the type of product associated with the gift card. |

## Example (as JSON)

```json
{
  "eGiftId": "eGiftId6",
  "accountNumber": "accountNumber4",
  "pin": "pin4",
  "barcode3rdLineData": "barcode3rdLineData0",
  "barcodeType": "barcodeType0"
}
```

