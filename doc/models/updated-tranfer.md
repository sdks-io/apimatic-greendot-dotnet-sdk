
# Updated Tranfer

Represents the updated status of a transfer operation.
Contains the transfer status value, which reflects the current state of the transfer (e.g., "Pending", "Completed", "Failed").
Used to communicate or persist transfer status updates in API responses, workflows, or business logic.

## Structure

`UpdatedTranfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferStatus` | `string` | Optional | The current status of the transfer (e.g., "Pending", "Completed", "Failed"). |

## Example (as JSON)

```json
{
  "transferStatus": "transferStatus4"
}
```

