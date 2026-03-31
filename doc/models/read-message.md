
# Read Message

Represents a message to be marked as read or updated in status for an account.
Used in requests to update the read status of inbox messages, supporting notification management and user experience.

## Structure

`ReadMessage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageKey` | `long?` | Optional | The unique key identifying the inbox message to be updated.<br>Used to target the specific message for status change. |
| `Status` | `int?` | Optional | The status to set for the message (e.g., 1 for read, 0 for unread).<br>Valid values are defined in the message status enumeration. |

## Example (as JSON)

```json
{
  "messageKey": 174,
  "status": 146
}
```

