
# Mark Message as Read Response Error Exception

Represents the response returned after marking one or more inbox messages as read for an account.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase, including response header and response details.
Used to communicate the outcome of a mark-as-read operation, including success, error codes, and tracking information.

*This model accepts additional fields of type object.*

## Structure

`MarkMessageAsReadResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "responseDetails": [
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

