# Fee

```csharp
FeeApi feeApi = client.FeeApi;
```

## Class Name

`FeeApi`

## Methods

* [Get Fee Waivers](../../doc/controllers/fee.md#get-fee-waivers)
* [Get Fee Info by Product Code and Fee Type Key](../../doc/controllers/fee.md#get-fee-info-by-product-code-and-fee-type-key)


# Get Fee Waivers

Retrieves the list of fees waived for a user between the specified start and end dates.

```csharp
GetFeeWaiversAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.GetFeeWaiversRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose fee waivers are being retrieved. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `body` | [`GetFeeWaiversRequest`](../../doc/models/get-fee-waivers-request.md) | Body, Optional | The request payload containing the date range and account identifier. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeeWaiversResponse](../../doc/models/get-fee-waivers-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetFeeWaiversResponse> result = await feeApi.GetFeeWaiversAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeeWaiversResponseErrorException)
    {
       // TODO: Handle GetFeeWaiversResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeeWaiversResponseErrorException`](../../doc/models/get-fee-waivers-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeeWaiversResponseErrorException`](../../doc/models/get-fee-waivers-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeeWaiversResponseErrorException`](../../doc/models/get-fee-waivers-response-error-exception.md) |


# Get Fee Info by Product Code and Fee Type Key

Retrieves fee information for a given product code and fee type key.

```csharp
GetFeeInfoByProductCodeAndFeeTypeKeyAsync(
    string programCode,
    string xGdRequestId,
    Models.GetFeeInfoByProductCodeAndFeeTypeKeyRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `body` | [`GetFeeInfoByProductCodeAndFeeTypeKeyRequest`](../../doc/models/get-fee-info-by-product-code-and-fee-type-key-request.md) | Body, Optional | The request payload containing the product code and fee type key. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeeInfoByProductCodeAndFeeTypeKeyResponse](../../doc/models/get-fee-info-by-product-code-and-fee-type-key-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetFeeInfoByProductCodeAndFeeTypeKeyResponse> result = await feeApi.GetFeeInfoByProductCodeAndFeeTypeKeyAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException)
    {
       // TODO: Handle GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException`](../../doc/models/get-fee-info-by-product-code-and-fee-type-key-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException`](../../doc/models/get-fee-info-by-product-code-and-fee-type-key-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeeInfoByProductCodeAndFeeTypeKeyResponseErrorException`](../../doc/models/get-fee-info-by-product-code-and-fee-type-key-response-error-exception.md) |

