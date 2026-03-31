
# E Gift Wallet Response Error Exception

Represents the response containing a collection of eGift wallet gift cards.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata and details.
Used to return a list of eGift cards associated with a user's wallet.

*This model accepts additional fields of type object.*

## Structure

`EGiftWalletResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EGifts` | [`List<WalletGiftCard>`](../../doc/models/wallet-gift-card.md) | Optional | Gets or sets the collection of eGift wallet gift cards.<br>Each Gd.Bos.DataTransfer.WalletGiftCard contains details about an individual eGift card in the user's wallet. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "eGifts": [
    {
      "eGiftId": "eGiftId6",
      "accountNumber": "accountNumber4",
      "pin": "pin4",
      "barcode3rdLineData": "barcode3rdLineData0",
      "barcodeType": "barcodeType0"
    }
  ],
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

