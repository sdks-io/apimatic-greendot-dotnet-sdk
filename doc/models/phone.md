
# Phone

Represents a phone contact, including the phone number and its type.
Used for storing and transferring phone contact information in requests and responses.

## Structure

`Phone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The phone number, typically in E.164 or local format. |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | The type of phone number (e.g., Mobile, Work, Home). |

## Example (as JSON)

```json
{
  "number": "number4",
  "type": 2
}
```

