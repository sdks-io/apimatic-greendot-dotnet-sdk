
# E Gift Purchase Request

Represents a request to purchase an eGift, including details about the source account, product, recipient, and purchase options.
Inherits from Gd.Bos.DataTransfer.Request.RequestBase to include standard request metadata.

## Structure

`EGiftPurchaseRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double?` | Optional | Gets or sets the amount for the eGift purchase. |
| `ProductId` | `string` | Optional | Gets or sets the product identifier for the eGift. |
| `ContactName` | `string` | Optional | Gets or sets the contact name of the recipient for the eGift. |
| `Memo` | `string` | Optional | Gets or sets the memo or message to include with the eGift purchase. |
| `PurchaseType` | `string` | Optional | Gets or sets the type of purchase (e.g., "Self" or "Gift"). |
| `TargetEndpoint` | [`EGiftEndpoint`](../../doc/models/e-gift-endpoint.md) | Optional | Represents the endpoint information for the eGift recipient, including type and contact details. |
| `PurchaseFeature` | [`PurchaseFeature?`](../../doc/models/purchase-feature.md) | Optional | Gets or sets the purchase feature applied to the eGift (e.g., DoubleCashBack). |

## Example (as JSON)

```json
{
  "amount": 54.52,
  "productId": "productId0",
  "contactName": "contactName0",
  "memo": "memo0",
  "purchaseType": "purchaseType8"
}
```

