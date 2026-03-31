
# Inbox Message

Represents an inbox message for an account, including message content, status, type, category, format, and metadata.
Used to deliver notifications, alerts, and communications to users within a partner program.

## Structure

`InboxMessage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MessageKey` | `long?` | Optional | The unique key identifying the inbox message.<br>Used for message retrieval, management, and tracking. |
| `Subject` | `string` | Optional | The subject or title of the inbox message.<br>Provides a brief summary or headline for the message content. |
| `Message` | `string` | Optional | The body content of the inbox message.<br>Contains the full text or HTML of the notification or communication. |
| `IsRead` | `bool?` | Optional | Indicates whether the inbox message has been read by the user.<br>True if the message has been opened or marked as read; otherwise, false. |
| `NotificationTypeKey` | `int?` | Optional | The key representing the notification type for the message (e.g., transaction alert, account update).<br>Used to categorize the message by its notification purpose. |
| `CategoryKey` | `int?` | Optional | The key representing the category of the message.<br>Used to group messages by business or functional category. |
| `Category` | `string` | Optional | The name or description of the message category.<br>Provides a human-readable label for the message's category. |
| `Format` | [`Format?`](../../doc/models/format.md) | Optional | The format of the inbox message, such as alerts, email, or link.<br>Defined by the Gd.Bos.DataTransfer.InboxMessage.Format enumeration: Alerts, Email, Link. |
| `CreateDate` | `DateTime?` | Optional | The date and time when the inbox message was created, in ISO 8601 format.<br>Used for sorting, filtering, and display purposes. |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the inbox message.<br>Used to scope the message to the correct user or account. |

## Example (as JSON)

```json
{
  "messageKey": 160,
  "subject": "subject2",
  "message": "message8",
  "isRead": false,
  "notificationTypeKey": 254
}
```

