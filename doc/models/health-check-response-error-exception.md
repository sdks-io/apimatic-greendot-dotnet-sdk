
# Health Check Response Error Exception

Response container for details responding to a health check request.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase and provides a property for health check details.

*This model accepts additional fields of type object.*

## Structure

`HealthCheckResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HealthCheck` | [`HealthCheck`](../../doc/models/health-check.md) | Optional | Represents the health check details of a service, including its status, timing information, and dependencies. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "healthCheck": {
    "serviceName": "serviceName0",
    "status": "status4",
    "totalTime": "totalTime2",
    "waitTime": {
      "key0": "waitTime6",
      "key1": "waitTime7"
    },
    "dependencies": [
      {
        "serviceName": "serviceName4",
        "status": "status8",
        "totalTime": "totalTime6",
        "waitTime": {
          "key0": "waitTime0"
        },
        "dependencies": [
          {},
          {}
        ]
      },
      {
        "serviceName": "serviceName4",
        "status": "status8",
        "totalTime": "totalTime6",
        "waitTime": {
          "key0": "waitTime0"
        },
        "dependencies": [
          {},
          {}
        ]
      },
      {
        "serviceName": "serviceName4",
        "status": "status8",
        "totalTime": "totalTime6",
        "waitTime": {
          "key0": "waitTime0"
        },
        "dependencies": [
          {},
          {}
        ]
      }
    ]
  },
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

