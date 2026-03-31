
# Update Check Request

Represents a request to update the status or authorization of a check deposit transfer for a specific account.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateCheckRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the account associated with the check deposit transfer. |
| `TransferIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the transfer (check deposit) to be updated. |
| `TransferAuthorizationType` | `string` | Optional | The type of authorization action to perform on the transfer (e.g., "accept", "cancel"). |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier2",
  "transferIdentifier": "transferIdentifier6",
  "transferAuthorizationType": "transferAuthorizationType8"
}
```

