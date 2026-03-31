# Scc Eligibilities

```csharp
SccEligibilitiesApi sccEligibilitiesApi = client.SccEligibilitiesApi;
```

## Class Name

`SccEligibilitiesApi`

## Methods

* [Scc Eligibilities Check](../../doc/controllers/scc-eligibilities.md#scc-eligibilities-check)
* [Check Credit Line Increase Eligibility](../../doc/controllers/scc-eligibilities.md#check-credit-line-increase-eligibility)
* [Check Credit Line Decrease Eligibility](../../doc/controllers/scc-eligibilities.md#check-credit-line-decrease-eligibility)


# Scc Eligibilities Check

Checks the SCC (Secured Credit Card) eligibilities for a user within a specific program.

```csharp
SccEligibilitiesCheckAsync(
    string userIdentifier,
    string programCode,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose SCC eligibilities are being checked. |
| `programCode` | `string` | Template, Required | The code of the program for which the SCC eligibilities are being checked. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the request header (X-GD-RequestId). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SccEligibilitiesResponse](../../doc/models/scc-eligibilities-response.md).

## Example Usage

```csharp
string userIdentifier = "userIdentifier6";
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<SccEligibilitiesResponse> result = await sccEligibilitiesApi.SccEligibilitiesCheckAsync(
        userIdentifier,
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SccEligibilitiesResponseErrorException)
    {
       // TODO: Handle SccEligibilitiesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SccEligibilitiesResponseErrorException`](../../doc/models/scc-eligibilities-response-error-exception.md) |
| 500 | Internal Server Error | [`SccEligibilitiesResponseErrorException`](../../doc/models/scc-eligibilities-response-error-exception.md) |
| 503 | Service Unavailable | [`SccEligibilitiesResponseErrorException`](../../doc/models/scc-eligibilities-response-error-exception.md) |


# Check Credit Line Increase Eligibility

Checks if the specified account is eligible for a credit line increase within a given program.

```csharp
CheckCreditLineIncreaseEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the request header (X-GD-RequestId). |
| `programCode` | `string` | Template, Required | The code of the program for which the credit line increase eligibility is being checked. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose credit line increase eligibility is being checked. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckCreditLineIncreaseEligibilityResponse](../../doc/models/check-credit-line-increase-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CheckCreditLineIncreaseEligibilityResponse> result = await sccEligibilitiesApi.CheckCreditLineIncreaseEligibilityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CheckCreditLineIncreaseEligibilityResponseErrorException)
    {
       // TODO: Handle CheckCreditLineIncreaseEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CheckCreditLineIncreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-increase-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`CheckCreditLineIncreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-increase-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`CheckCreditLineIncreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-increase-eligibility-response-error-exception.md) |


# Check Credit Line Decrease Eligibility

Checks if the specified account is eligible for a credit line decrease within a given program.

```csharp
CheckCreditLineDecreaseEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the request header (X-GD-RequestId). |
| `programCode` | `string` | Template, Required | The code of the program for which the credit line decrease eligibility is being checked. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose credit line decrease eligibility is being checked. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckCreditLineDecreaseEligibilityResponse](../../doc/models/check-credit-line-decrease-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CheckCreditLineDecreaseEligibilityResponse> result = await sccEligibilitiesApi.CheckCreditLineDecreaseEligibilityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CheckCreditLineDecreaseEligibilityResponseErrorException)
    {
       // TODO: Handle CheckCreditLineDecreaseEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CheckCreditLineDecreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-decrease-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`CheckCreditLineDecreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-decrease-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`CheckCreditLineDecreaseEligibilityResponseErrorException`](../../doc/models/check-credit-line-decrease-eligibility-response-error-exception.md) |

