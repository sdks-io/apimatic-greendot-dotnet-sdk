
# Check Book Order

Represents a checkbook order for an account.
Contains confirmation token, order date, order status, and the range of check numbers included in the order.
Used in checkbook order responses and related operations.

## Structure

`CheckBookOrder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrderConfirmationToken` | `string` | Optional | The token confirming the checkbook order, used for validation or tracking. |
| `CheckBookOrderDate` | `DateTime?` | Optional | The date when the checkbook order was placed. |
| `CheckBookOrderStatus` | `string` | Optional | The status of the checkbook order (e.g., "Pending", "Confirmed", "Cancelled"). |
| `FirstCheckNumber` | `string` | Optional | The first check number included in the checkbook order. |
| `LastCheckNumber` | `string` | Optional | The last check number included in the checkbook order. |

## Example (as JSON)

```json
{
  "orderConfirmationToken": "orderConfirmationToken2",
  "checkBookOrderDate": "2016-03-13T12:52:32.123Z",
  "checkBookOrderStatus": "checkBookOrderStatus4",
  "firstCheckNumber": "firstCheckNumber4",
  "lastCheckNumber": "lastCheckNumber0"
}
```

