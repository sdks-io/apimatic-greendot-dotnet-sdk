
# Health Check

Represents the health check details of a service, including its status, timing information, and dependencies.

## Structure

`HealthCheck`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ServiceName` | `string` | Optional | Gets or sets the name of the service being checked. |
| `Status` | `string` | Optional | Gets or sets the current health status of the service (e.g., "Healthy", "Unhealthy"). |
| `TotalTime` | `string` | Optional | Gets or sets the total time taken to perform the health check, typically represented as a string (e.g., "00:00:01.234"). |
| `WaitTime` | `Dictionary<string, string>` | Optional | Gets or sets a dictionary containing wait times for various operations or dependencies, where the key is the operation name and the value is the wait time as a string. |
| `Dependencies` | [`List<HealthCheck>`](../../doc/models/health-check.md) | Optional | Gets or sets the list of health check results for dependent services. |

## Example (as JSON)

```json
{
  "serviceName": "serviceName6",
  "status": "status0",
  "totalTime": "totalTime2",
  "waitTime": {
    "key0": "waitTime4"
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
    }
  ]
}
```

