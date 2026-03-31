
# Generate Barcode Response

Generate Barcode Response – Contains the details of the generated barcode.

## Structure

`GenerateBarcodeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ECash` | [`Barcode`](../../doc/models/barcode.md) | Optional | Barcode – Represents a barcode generated for eCash transactions.<br>Used to provide details about the barcode status, value, expiration, and associated transaction amounts in barcode-related responses. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "eCash": {
    "barcodeStatus": "None",
    "barcodeNumber": "barcodeNumber6",
    "barcodeHumanReadable": "barcodeHumanReadable4",
    "barcodeExpirationDateTime": "2016-03-13T12:52:32.123Z",
    "faceFee": 240.48
  },
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

