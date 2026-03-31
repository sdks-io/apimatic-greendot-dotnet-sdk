
# Close Account Request

Represents a request to close an account, including the reason and source of the closure.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CloseAccountRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason for closing the account.<br>Must be provided and should match allowed values (e.g., "customerInitiatedSpendDown"). |
| `Source` | `string` | Optional | The source system or party initiating the account closure (e.g., "Partner").<br>Optional; if not provided, may be set by the API. |

## Example (as JSON)

```json
{
  "reason": "reason6",
  "source": "source6"
}
```

