# Hosted User Experience

```csharp
HostedUserExperienceApi hostedUserExperienceApi = client.HostedUserExperienceApi;
```

## Class Name

`HostedUserExperienceApi`


# Get Hosted User Experience Configuration

Retrieves a PCI widget configuration and a hosted user experience URL for the specified activity and program. Validates the activity, finds the product code, and returns a secure URL for embedding in client applications.

```csharp
GetHostedUserExperienceConfigurationAsync(
    string programCode,
    string xGdRequestId,
    Models.GetConfigurationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the hosted user experience context. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `body` | [`GetConfigurationRequest`](../../doc/models/get-configuration-request.md) | Body, Optional | The request payload containing the activity name, success and error URLs, and optional activity data. See Gd.Bos.DataTransfer.Request.GetConfigurationRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetConfigurationResponse](../../doc/models/get-configuration-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetConfigurationResponse> result = await hostedUserExperienceApi.GetHostedUserExperienceConfigurationAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetConfigurationResponseErrorException)
    {
       // TODO: Handle GetConfigurationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetConfigurationResponseErrorException`](../../doc/models/get-configuration-response-error-exception.md) |
| 500 | Internal Server Error | [`GetConfigurationResponseErrorException`](../../doc/models/get-configuration-response-error-exception.md) |
| 503 | Service Unavailable | [`GetConfigurationResponseErrorException`](../../doc/models/get-configuration-response-error-exception.md) |

