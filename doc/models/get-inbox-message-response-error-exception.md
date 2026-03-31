
# Get Inbox Message Response Error Exception

Represents the response returned after retrieving inbox messages for an account.
Contains the total count of messages and a list of inbox message objects, each with message details, status, and metadata.
Used to provide paginated message data for display, management, or notification purposes within a partner program.

*This model accepts additional fields of type object.*

## Structure

`GetInboxMessageResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `int?` | Optional | The total number of inbox messages matching the request criteria.<br>Used for pagination and to indicate the size of the result set. |
| `InboxMessages` | [`List<InboxMessage>`](../../doc/models/inbox-message.md) | Optional | The list of inbox messages returned in the response.<br>Each message includes details such as subject, content, read status, category, format, creation date, and account association. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "count": 156,
  "inboxMessages": [
    {
      "messageKey": 170,
      "subject": "subject6",
      "message": "message0",
      "isRead": false,
      "notificationTypeKey": 180
    },
    {
      "messageKey": 170,
      "subject": "subject6",
      "message": "message0",
      "isRead": false,
      "notificationTypeKey": 180
    },
    {
      "messageKey": 170,
      "subject": "subject6",
      "message": "message0",
      "isRead": false,
      "notificationTypeKey": 180
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

