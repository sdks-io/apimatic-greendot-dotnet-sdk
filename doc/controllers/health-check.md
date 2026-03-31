# Health Check

```csharp
HealthCheckApi healthCheckApi = client.HealthCheckApi;
```

## Class Name

`HealthCheckApi`

## Methods

* [Health Check](../../doc/controllers/health-check.md#health-check)
* [Ping](../../doc/controllers/health-check.md#ping)


# Health Check

Checks the health of the service and returns a status response.

```csharp
HealthCheckAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.HealthCheckResponse](../../doc/models/health-check-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<HealthCheckResponse> result = await healthCheckApi.HealthCheckAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is HealthCheckResponseErrorException)
    {
       // TODO: Handle HealthCheckResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`HealthCheckResponseErrorException`](../../doc/models/health-check-response-error-exception.md) |
| 500 | Internal Server Error | [`HealthCheckResponseErrorException`](../../doc/models/health-check-response-error-exception.md) |
| 503 | Service Unavailable | [`HealthCheckResponseErrorException`](../../doc/models/health-check-response-error-exception.md) |


# Ping

This endpoint checks if the Green Dot services are reachable and healthy. It returns a simple status response.

```csharp
PingAsync(
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Request ID |

## Response Type

`Task`

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
try
{
    await healthCheckApi.PingAsync(xGdRequestId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | `ApiException` |
| 500 | Internal Server Error | `ApiException` |
| 503 | Service Unavailable | `ApiException` |

