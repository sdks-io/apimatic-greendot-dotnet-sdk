
# Get Order Response Error Exception

Represents the response returned after requesting order details in the order management API.
Contains customer, company, delivery, and order information, as well as tracking and response details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetOrderResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceNumber` | `string` | Optional | Gets or sets the client reference number associated with the order. |
| `Email` | `string` | Optional | Gets or sets the email address of the customer who placed the order. |
| `Phone` | `string` | Optional | Gets or sets the phone number of the customer who placed the order. |
| `Company` | `string` | Optional | Gets or sets the name of the company associated with the order. |
| `CompanyId` | `string` | Optional | Gets or sets the unique identifier of the company associated with the order. |
| `Lines` | [`List<Line>`](../../doc/models/line.md) | Optional | Gets or sets the list of line items included in the order. |
| `DeliveryAddress` | [`DeliveryAddress`](../../doc/models/delivery-address.md) | Optional | Represents a delivery address including contact information and location details. |
| `DeliveryType` | `string` | Optional | Gets or sets the type of delivery for the order (e.g., standard, express). |
| `OrderIdentifier` | `string` | Optional | Gets or sets the unique identifier for the order. |
| `Status` | `string` | Optional | Gets or sets the status of the order (e.g., pending, shipped, delivered). |
| `OrderCreated` | `DateTime?` | Optional | Gets or sets the date and time when the order was created. |
| `LastChange` | `DateTime?` | Optional | Gets or sets the date and time when the order was last changed. |
| `Tracking` | [`Tracking`](../../doc/models/tracking.md) | Optional | Represents tracking information for an order, including the provider and tracking number. |
| `ResponseDetails` | [`ResponseDetails`](../../doc/models/response-details.md) | Optional | Represents the details of a response in the order management system. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "clientReferenceNumber": "clientReferenceNumber8",
  "email": "email2",
  "phone": "phone4",
  "company": "company4",
  "companyId": "companyId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

