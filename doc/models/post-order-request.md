
# Post Order Request

Represents a request to post a new order, including client reference, order lines, delivery details, and contact information.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`PostOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceNumber` | `string` | Required | Required. The unique client reference number for the order.<br>Used for tracking and correlation of the order in client systems. |
| `Lines` | [`List<Line>`](../../doc/models/line.md) | Required | Required. The list of order lines, each representing a product or item in the order. |
| `DeliveryAddress` | [`DeliveryAddress`](../../doc/models/delivery-address.md) | Required | Represents a delivery address including contact information and location details. |
| `DeliveryType` | `string` | Required | Required. The type of delivery requested (e.g., standard, express). |
| `Phone` | `string` | Required | Required. The contact phone number for the order. |
| `Company` | `string` | Required | Required. The name of the company placing the order. |
| `CompanyId` | `string` | Required | Required. The unique identifier for the company placing the order. |
| `Email` | `string` | Required | Required. The contact email address for the order. |

## Example (as JSON)

```json
{
  "clientReferenceNumber": "clientReferenceNumber6",
  "lines": [
    {
      "lineType": "lineType2",
      "productCode": "productCode8",
      "inventoryCode": "inventoryCode4",
      "quantity": 116
    }
  ],
  "deliveryAddress": {
    "contactName": "contactName0",
    "addressLine1": "addressLine12",
    "addressLine2": "addressLine24",
    "city": "city4",
    "state": "state8",
    "postalCode": "postalCode2",
    "country": "country0",
    "residential": "residential6"
  },
  "deliveryType": "deliveryType2",
  "phone": "phone2",
  "company": "company2",
  "companyId": "companyId2",
  "email": "email4"
}
```

