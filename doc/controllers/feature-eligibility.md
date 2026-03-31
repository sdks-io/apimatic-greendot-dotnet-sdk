# Feature Eligibility

```csharp
FeatureEligibilityApi featureEligibilityApi = client.FeatureEligibilityApi;
```

## Class Name

`FeatureEligibilityApi`

## Methods

* [Get All Feature Eligibility](../../doc/controllers/feature-eligibility.md#get-all-feature-eligibility)
* [Set Feature Eligibility](../../doc/controllers/feature-eligibility.md#set-feature-eligibility)


# Get All Feature Eligibility

```csharp
GetAllFeatureEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | - |
| `programCode` | `string` | Template, Required | - |
| `accountIdentifier` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeatureEligibilityResponse](../../doc/models/get-feature-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetFeatureEligibilityResponse> result = await featureEligibilityApi.GetAllFeatureEligibilityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeatureEligibilityResponseErrorException)
    {
       // TODO: Handle GetFeatureEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeatureEligibilityResponseErrorException`](../../doc/models/get-feature-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeatureEligibilityResponseErrorException`](../../doc/models/get-feature-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeatureEligibilityResponseErrorException`](../../doc/models/get-feature-eligibility-response-error-exception.md) |


# Set Feature Eligibility

```csharp
SetFeatureEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string featureId,
    bool? authorize = true)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | - |
| `programCode` | `string` | Template, Required | - |
| `accountIdentifier` | `string` | Template, Required | - |
| `featureId` | `string` | Template, Required | - |
| `authorize` | `bool?` | Query, Optional | **Default**: `true` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SetFeatureEligibilityResponse](../../doc/models/set-feature-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string featureId = "featureId4";
bool? authorize = true;
try
{
    ApiResponse<SetFeatureEligibilityResponse> result = await featureEligibilityApi.SetFeatureEligibilityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        featureId,
        authorize
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SetFeatureEligibilityResponseErrorException)
    {
       // TODO: Handle SetFeatureEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SetFeatureEligibilityResponseErrorException`](../../doc/models/set-feature-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`SetFeatureEligibilityResponseErrorException`](../../doc/models/set-feature-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`SetFeatureEligibilityResponseErrorException`](../../doc/models/set-feature-eligibility-response-error-exception.md) |

