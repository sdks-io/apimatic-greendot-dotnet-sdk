# AB Testing Admin

```csharp
AbTestingAdminApi abTestingAdminApi = client.AbTestingAdminApi;
```

## Class Name

`AbTestingAdminApi`

## Methods

* [Get AB Testing Policy](../../doc/controllers/ab-testing-admin.md#get-ab-testing-policy)
* [Set AB Testing Policy](../../doc/controllers/ab-testing-admin.md#set-ab-testing-policy)


# Get AB Testing Policy

Retrieves the AB testing policy for the specified type. The policy type must be a valid value from the ABTestingPolicyType enumeration.

```csharp
GetAbTestingPolicyAsync(
    string policyType,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `policyType` | `string` | Template, Required | The type of AB testing policy to retrieve. Valid values are "Adjustment" or "Transfer". |
| `xGdRequestId` | `string` | Header, Required | Request ID |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAbTestingPolicyResponse](../../doc/models/get-ab-testing-policy-response.md).

## Example Usage

```csharp
string policyType = "policyType4";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetAbTestingPolicyResponse> result = await abTestingAdminApi.GetAbTestingPolicyAsync(
        policyType,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAbTestingPolicyResponseErrorException)
    {
       // TODO: Handle GetAbTestingPolicyResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAbTestingPolicyResponseErrorException`](../../doc/models/get-ab-testing-policy-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAbTestingPolicyResponseErrorException`](../../doc/models/get-ab-testing-policy-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAbTestingPolicyResponseErrorException`](../../doc/models/get-ab-testing-policy-response-error-exception.md) |


# Set AB Testing Policy

Updates the AB testing policy for the specified type. The policy must have a valid percentage (0-100) and a non-negative amount threshold.

```csharp
SetAbTestingPolicyAsync(
    string xGdRequestId,
    Models.SetAbTestingPolicyRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Request ID |
| `body` | [`SetAbTestingPolicyRequest`](../../doc/models/set-ab-testing-policy-request.md) | Body, Optional | The request payload containing the AB testing policy details to update.<br><br>- <b>PolicyType</b>: The type of AB testing policy ("Adjustment" or "Transfer").<br><br>- <b>Expiry</b>: The expiration time span for the policy.<br><br>- <b>Policy</b>: The policy details, including percentage, amount threshold, and other settings. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SetAbTestingPolicyResponse](../../doc/models/set-ab-testing-policy-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<SetAbTestingPolicyResponse> result = await abTestingAdminApi.SetAbTestingPolicyAsync(xGdRequestId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SetAbTestingPolicyResponseErrorException)
    {
       // TODO: Handle SetAbTestingPolicyResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SetAbTestingPolicyResponseErrorException`](../../doc/models/set-ab-testing-policy-response-error-exception.md) |
| 500 | Internal Server Error | [`SetAbTestingPolicyResponseErrorException`](../../doc/models/set-ab-testing-policy-response-error-exception.md) |
| 503 | Service Unavailable | [`SetAbTestingPolicyResponseErrorException`](../../doc/models/set-ab-testing-policy-response-error-exception.md) |

