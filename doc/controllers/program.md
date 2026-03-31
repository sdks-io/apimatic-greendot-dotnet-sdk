# Program

```csharp
ProgramApi programApi = client.ProgramApi;
```

## Class Name

`ProgramApi`

## Methods

* [Get Program Info](../../doc/controllers/program.md#get-program-info)
* [Get Interest Rate Tiers Getsinterestratetiers](../../doc/controllers/program.md#get-interest-rate-tiers-getsinterestratetiers)


# Get Program Info

Returns detailed information about the specified program, including its name and code.

```csharp
GetProgramInfoAsync(
    string xGdRequestId,
    string programCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The program code for which to retrieve information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetProgramInfoResponse](../../doc/models/get-program-info-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetProgramInfoResponse> result = await programApi.GetProgramInfoAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetProgramInfoResponseErrorException)
    {
       // TODO: Handle GetProgramInfoResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetProgramInfoResponseErrorException`](../../doc/models/get-program-info-response-error-exception.md) |
| 500 | Internal Server Error | [`GetProgramInfoResponseErrorException`](../../doc/models/get-program-info-response-error-exception.md) |
| 503 | Service Unavailable | [`GetProgramInfoResponseErrorException`](../../doc/models/get-program-info-response-error-exception.md) |


# Get Interest Rate Tiers Getsinterestratetiers

Returns a list of interest rate tiers and APY for the specified program code and optional effective date.

```csharp
GetInterestRateTiersGetsinterestratetiersAsync(
    string xGdRequestId,
    string programCode,
    DateTime? effectiveDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The program code for which to retrieve interest rate tiers. |
| `effectiveDate` | `DateTime?` | Query, Optional | The effective date for which to retrieve interest rate tiers (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetProgramInterestRateTierResponse](../../doc/models/get-program-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetProgramInterestRateTierResponse> result = await programApi.GetInterestRateTiersGetsinterestratetiersAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetProgramInterestRateTierResponseErrorException)
    {
       // TODO: Handle GetProgramInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetProgramInterestRateTierResponseErrorException`](../../doc/models/get-program-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`GetProgramInterestRateTierResponseErrorException`](../../doc/models/get-program-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`GetProgramInterestRateTierResponseErrorException`](../../doc/models/get-program-interest-rate-tier-response-error-exception.md) |

