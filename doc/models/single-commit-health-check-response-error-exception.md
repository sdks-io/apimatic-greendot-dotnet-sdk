
# Single Commit Health Check Response Error Exception

Represents the response returned after performing a health check for the single-commit transfer service or endpoint.
Contains the health check status and inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to indicate the operational status or readiness of the single-commit transfer service.

*This model accepts additional fields of type object.*

## Structure

`SingleCommitHealthCheckResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | Represents the health check status (e.g., "Healthy", "Unhealthy", "Degraded"). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": "status6",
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

