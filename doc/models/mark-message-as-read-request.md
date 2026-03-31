
# Mark Message as Read Request

Represents a request to mark one or more inbox messages as read for an account.
Used to update the read status of messages, supporting notification management and user experience within a partner program.

## Structure

`MarkMessageAsReadRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Messages` | [`List<ReadMessage>`](../../doc/models/read-message.md) | Optional | The list of messages to be marked as read.<br>Each Gd.Bos.DataTransfer.ReadMessage entry specifies the message key and the status to be updated. |

## Example (as JSON)

```json
{
  "messages": [
    {
      "messageKey": 176,
      "status": 240
    },
    {
      "messageKey": 176,
      "status": 240
    },
    {
      "messageKey": 176,
      "status": 240
    }
  ]
}
```

