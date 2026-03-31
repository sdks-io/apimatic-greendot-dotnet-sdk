
# Get Inbox Message Count Response

Represents the response returned after retrieving the count of inbox messages for an account.
Contains the total number of messages matching the request criteria, along with standard response metadata.
Used to provide message count information for display, notification badges, or analytics within a partner program.

## Structure

`GetInboxMessageCountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `int?` | Optional | The total number of inbox messages matching the request criteria.<br>Used for notification badges, message analytics, or pagination. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "count": 14,
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

