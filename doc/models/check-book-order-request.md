
# Check Book Order Request

Represents a request to order a checkbook for an account.
Contains account identifier, order confirmation token, and order status.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CheckBookOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account for which the checkbook is being ordered. |
| `OrderConfirmationToken` | `string` | Optional | The token confirming the checkbook order, used for validation or tracking. |
| `CheckBookOrderStatus` | `string` | Optional | The status of the checkbook order (e.g., "Pending", "Confirmed", "Cancelled"). |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "orderConfirmationToken": "orderConfirmationToken6",
  "checkBookOrderStatus": "checkBookOrderStatus2"
}
```

