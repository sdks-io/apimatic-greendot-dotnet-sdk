
# E Gift Purchase Response Error Exception

Represents the response returned after a successful e-gift card purchase operation.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata and details.
Contains the purchased e-gift card information.

*This model accepts additional fields of type object.*

## Structure

`EGiftPurchaseResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EGift` | [`GiftCard`](../../doc/models/gift-card.md) | Optional | Represents a gift card with associated account, balance, barcode, and product information. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "eGift": {
    "eGiftId": "eGiftId0",
    "accountNumber": "accountNumber2",
    "pin": "pin8",
    "barcode3rdLineData": "barcode3rdLineData4",
    "barcodeType": "barcodeType4"
  },
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

