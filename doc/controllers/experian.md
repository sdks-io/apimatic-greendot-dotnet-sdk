# Experian

```csharp
ExperianApi experianApi = client.ExperianApi;
```

## Class Name

`ExperianApi`

## Methods

* [Update Optin](../../doc/controllers/experian.md#update-optin)
* [Opt In](../../doc/controllers/experian.md#opt-in)
* [Create Authorize Extend](../../doc/controllers/experian.md#create-authorize-extend)
* [Redirect Url](../../doc/controllers/experian.md#redirect-url)


# Update Optin

Updates the opt-in status for the specified account. This endpoint allows clients to set or update whether an account is opted in to Experian services.

```csharp
UpdateOptinAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.ExperianUpdateOptInRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the header. |
| `programCode` | `string` | Template, Required | The program code from the route. |
| `accountIdentifier` | `string` | Template, Required | The account identifier from the route. |
| `body` | [`ExperianUpdateOptInRequest`](../../doc/models/experian-update-opt-in-request.md) | Body, Optional | The request body containing the opt-in status. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ExperianUpdateOptInResponse](../../doc/models/experian-update-opt-in-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<ExperianUpdateOptInResponse> result = await experianApi.UpdateOptinAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ExperianUpdateOptInResponseErrorException)
    {
       // TODO: Handle ExperianUpdateOptInResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ExperianUpdateOptInResponseErrorException`](../../doc/models/experian-update-opt-in-response-error-exception.md) |
| 500 | Internal Server Error | [`ExperianUpdateOptInResponseErrorException`](../../doc/models/experian-update-opt-in-response-error-exception.md) |
| 503 | Service Unavailable | [`ExperianUpdateOptInResponseErrorException`](../../doc/models/experian-update-opt-in-response-error-exception.md) |


# Opt In

Retrieves the current Experian opt-in status for the specified account. This endpoint allows clients to check whether an account is currently opted in to Experian services.

```csharp
OptInAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the header. |
| `programCode` | `string` | Template, Required | The program code from the route. |
| `accountIdentifier` | `string` | Template, Required | The account identifier from the route. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetExperianOptInResponse](../../doc/models/get-experian-opt-in-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetExperianOptInResponse> result = await experianApi.OptInAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetExperianOptInResponseErrorException)
    {
       // TODO: Handle GetExperianOptInResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetExperianOptInResponseErrorException`](../../doc/models/get-experian-opt-in-response-error-exception.md) |
| 500 | Internal Server Error | [`GetExperianOptInResponseErrorException`](../../doc/models/get-experian-opt-in-response-error-exception.md) |
| 503 | Service Unavailable | [`GetExperianOptInResponseErrorException`](../../doc/models/get-experian-opt-in-response-error-exception.md) |


# Create Authorize Extend

Creates an authorization extension for the specified account, allowing extended access or permissions as defined in the request body.

```csharp
CreateAuthorizeExtendAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.ExperianCreateAuthorizeExtendRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the header. |
| `programCode` | `string` | Template, Required | The program code from the route. |
| `accountIdentifier` | `string` | Template, Required | The account identifier from the route. |
| `body` | [`ExperianCreateAuthorizeExtendRequest`](../../doc/models/experian-create-authorize-extend-request.md) | Body, Optional | The request body containing the authorization extension details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ExperianCreateAuthorizeExtendResponse](../../doc/models/experian-create-authorize-extend-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<ExperianCreateAuthorizeExtendResponse> result = await experianApi.CreateAuthorizeExtendAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ExperianCreateAuthorizeExtendResponseErrorException)
    {
       // TODO: Handle ExperianCreateAuthorizeExtendResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ExperianCreateAuthorizeExtendResponseErrorException`](../../doc/models/experian-create-authorize-extend-response-error-exception.md) |
| 500 | Internal Server Error | [`ExperianCreateAuthorizeExtendResponseErrorException`](../../doc/models/experian-create-authorize-extend-response-error-exception.md) |
| 503 | Service Unavailable | [`ExperianCreateAuthorizeExtendResponseErrorException`](../../doc/models/experian-create-authorize-extend-response-error-exception.md) |


# Redirect Url

Retrieves the redirect URL for a specified Experian feature for the given account. This endpoint allows clients to obtain the appropriate redirect URL based on the feature, client session, and account context.

```csharp
RedirectUrlAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string featureName,
    string clientSessionIdentifier,
    bool newAccountAdded)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the header. |
| `programCode` | `string` | Template, Required | The program code from the route. |
| `accountIdentifier` | `string` | Template, Required | The account identifier from the route. |
| `featureName` | `string` | Template, Required | The name of the Experian feature for which the redirect URL is requested. |
| `clientSessionIdentifier` | `string` | Template, Required | The client session identifier from the route. |
| `newAccountAdded` | `bool` | Template, Required | Indicates whether a new account was added. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetExperianRedirectUrlResponse](../../doc/models/get-experian-redirect-url-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string featureName = "featureName8";
string clientSessionIdentifier = "clientSessionIdentifier0";
bool newAccountAdded = false;
try
{
    ApiResponse<GetExperianRedirectUrlResponse> result = await experianApi.RedirectUrlAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        featureName,
        clientSessionIdentifier,
        newAccountAdded
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetExperianRedirectUrlResponseErrorException)
    {
       // TODO: Handle GetExperianRedirectUrlResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetExperianRedirectUrlResponseErrorException`](../../doc/models/get-experian-redirect-url-response-error-exception.md) |
| 500 | Internal Server Error | [`GetExperianRedirectUrlResponseErrorException`](../../doc/models/get-experian-redirect-url-response-error-exception.md) |
| 503 | Service Unavailable | [`GetExperianRedirectUrlResponseErrorException`](../../doc/models/get-experian-redirect-url-response-error-exception.md) |

