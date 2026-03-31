
# Get Inbox Message Count Response Error Exception

Represents the response returned after retrieving the count of inbox messages for an account.
Contains the total number of messages matching the request criteria, along with standard response metadata.
Used to provide message count information for display, notification badges, or analytics within a partner program.

*This model accepts additional fields of type object.*

## Structure

`GetInboxMessageCountResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `int?` | Optional | The total number of inbox messages matching the request criteria.<br>Used for notification badges, message analytics, or pagination. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "count": 208,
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

