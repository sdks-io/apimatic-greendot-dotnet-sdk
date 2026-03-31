
# Stop Paper Check Payment Request

Represents a request to stop payment on a paper check.
Contains account identifier, check number, and check inventory status.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`StopPaperCheckPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with the check. |
| `CheckNumber` | `string` | Optional | The number of the paper check for which payment is to be stopped. |
| `CheckInventoryStatus` | `string` | Optional | The inventory status of the check. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "checkNumber": "checkNumber4",
  "checkInventoryStatus": "checkInventoryStatus4"
}
```

