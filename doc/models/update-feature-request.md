
# Update Feature Request

Represents a request to update the authorization status of a specific VIP feature for an account.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateFeatureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Authorize` | `bool?` | Optional | Gets or sets a value indicating whether the feature should be authorized.<br>Serialized as "authorize" in the request payload. |

## Example (as JSON)

```json
{
  "authorize": false
}
```

