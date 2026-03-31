
# Document Statement

Represents a document statement available for an account or user.

## Structure

`DocumentStatement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the document statement. |
| `Year` | `int?` | Optional | The year the document statement pertains to. |
| `Title` | `string` | Optional | The title or description of the document statement. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "year": 254,
  "title": "title4"
}
```

