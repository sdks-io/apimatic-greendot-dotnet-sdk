
# Response Base

Base class for all API responses, providing standard response metadata and details.
Contains the response header with request tracking information and a list of response details describing the outcome of the operation.
Used as a foundation for all response objects to ensure consistent structure and error handling across the API.

## Structure

`ResponseBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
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
  ]
}
```

