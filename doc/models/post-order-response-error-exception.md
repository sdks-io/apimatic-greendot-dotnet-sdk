
# Post Order Response Error Exception

Represents the response returned after posting an order in the order management API.
Inherits standard response metadata and order details from Gd.Bos.DataTransfer.Response.OrderManagement.Models.OrderResponseBase.
Used to provide feedback about the outcome of a post order operation, including identifiers, status, and response details.

*This model accepts additional fields of type object.*

## Structure

`PostOrderResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceNumber` | `string` | Optional | Gets or sets the client reference number associated with the order.<br>Used to correlate the order with the client's internal systems. |
| `OrderIdentifier` | `string` | Optional | Gets or sets the unique identifier for the order.<br>Used to track and reference the order within the system. |
| `Status` | `string` | Optional | Gets or sets the status of the order.<br>Indicates the current state of the order (e.g., "Pending", "Completed", "Cancelled"). |
| `OrderCreated` | `DateTime?` | Optional | Gets or sets the date and time when the order was created.<br>Nullable; may be omitted if not available. |
| `ResponseDetails` | [`ResponseDetails`](../../doc/models/response-details.md) | Optional | Represents the details of a response in the order management system. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "clientReferenceNumber": "clientReferenceNumber8",
  "orderIdentifier": "orderIdentifier2",
  "status": "status6",
  "orderCreated": "2016-03-13T12:52:32.123Z",
  "responseDetails": {
    "code": 38,
    "subCode": 96,
    "description": "description0",
    "url": "url4"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

