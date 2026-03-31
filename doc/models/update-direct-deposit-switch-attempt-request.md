
# Update Direct Deposit Switch Attempt Request

Represents a request to update a direct deposit switch attempt.
Contains a dynamic patch object specifying the fields to update.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateDirectDepositSwitchAttemptRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PatchObj` | `object` | Optional | The dynamic object containing the fields and values to patch on the direct deposit switch attempt. |

## Example (as JSON)

```json
{
  "patchObj": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

