# Authentication

```csharp
AuthenticationApi authenticationApi = client.AuthenticationApi;
```

## Class Name

`AuthenticationApi`


# Authentication

Create New User

```csharp
AuthenticationAsync(
    string xGdRequestId,
    Models.AuthenticationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the header. |
| `body` | [`AuthenticationRequest`](../../doc/models/authentication-request.md) | Body, Optional | The authentication request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AuthenticationResponse](../../doc/models/authentication-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AuthenticationResponse> result = await authenticationApi.AuthenticationAsync(xGdRequestId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AuthenticationResponseErrorException)
    {
       // TODO: Handle AuthenticationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AuthenticationResponseErrorException`](../../doc/models/authentication-response-error-exception.md) |
| 500 | Internal Server Error | [`AuthenticationResponseErrorException`](../../doc/models/authentication-response-error-exception.md) |
| 503 | Service Unavailable | [`AuthenticationResponseErrorException`](../../doc/models/authentication-response-error-exception.md) |

