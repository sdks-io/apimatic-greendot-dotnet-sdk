
# Experian Update Opt in Request

Represents a request to update the Experian opt-in status for a specific account.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`ExperianUpdateOptInRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OptIn` | `bool` | Required | Gets or sets a value indicating whether the account is opted in to Experian services. |

## Example (as JSON)

```json
{
  "optIn": false
}
```

