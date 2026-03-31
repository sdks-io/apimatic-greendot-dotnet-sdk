
# Barcode Characteristics

Represents the characteristics of a barcode, including its identifier, format, type, and subtype.

## Structure

`BarcodeCharacteristics`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Gets or sets the unique identifier for the barcode characteristics. |
| `BarCodeFormat` | `string` | Optional | Gets or sets the format of the barcode (e.g., QR, Code128). |
| `BarcodeType` | `string` | Optional | Gets or sets the type of the barcode (e.g., 1D, 2D). |
| `BarcodeSubtype` | `string` | Optional | Gets or sets the subtype of the barcode, providing additional classification. |

## Example (as JSON)

```json
{
  "id": "id8",
  "barCodeFormat": "barCodeFormat8",
  "barcodeType": "barcodeType2",
  "barcodeSubtype": "barcodeSubtype6"
}
```

