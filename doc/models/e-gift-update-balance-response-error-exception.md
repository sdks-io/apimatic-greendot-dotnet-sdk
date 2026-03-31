
# E Gift Update Balance Response Error Exception

Represents the response returned after updating the balance of an e-gift card.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the updated Gd.Bos.DataTransfer.GiftCard information.

*This model accepts additional fields of type object.*

## Structure

`EGiftUpdateBalanceResponseErrorException`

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
    },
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

