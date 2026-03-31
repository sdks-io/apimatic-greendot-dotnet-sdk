# E Cash

```csharp
ECashApi eCashApi = client.ECashApi;
```

## Class Name

`ECashApi`

## Methods

* [Get E Cash Partners](../../doc/controllers/e-cash.md#get-e-cash-partners)
* [Get E Cash Partners by Location](../../doc/controllers/e-cash.md#get-e-cash-partners-by-location)
* [Get Barcodes](../../doc/controllers/e-cash.md#get-barcodes)
* [Get Barcode Details](../../doc/controllers/e-cash.md#get-barcode-details)
* [Generate Barcode](../../doc/controllers/e-cash.md#generate-barcode)


# Get E Cash Partners

Lists participating eCash partners for the specified program code.

```csharp
GetECashPartnersAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetECashPartnersResponse](../../doc/models/get-e-cash-partners-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetECashPartnersResponse> result = await eCashApi.GetECashPartnersAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetECashPartnersResponseErrorException)
    {
       // TODO: Handle GetECashPartnersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetECashPartnersResponseErrorException`](../../doc/models/get-e-cash-partners-response-error-exception.md) |
| 500 | Internal Server Error | [`GetECashPartnersResponseErrorException`](../../doc/models/get-e-cash-partners-response-error-exception.md) |
| 503 | Service Unavailable | [`GetECashPartnersResponseErrorException`](../../doc/models/get-e-cash-partners-response-error-exception.md) |


# Get E Cash Partners by Location

Returns a list of participating eCash partners (retailers) near a specified location for the given account. You can search by latitude, longitude, ZIP code, city, state, and radius. This endpoint is useful for finding nearby eCash partners where users can perform cash transactions. All location parameters are optional, but at least one should be provided to filter results. The response includes partner details that match the specified criteria.

```csharp
GetECashPartnersByLocationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    double? latitude = null,
    double? longitude = null,
    string zip = null,
    string city = null,
    string state = null,
    double? radius = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `latitude` | `double?` | Query, Optional | Latitude for location search. |
| `longitude` | `double?` | Query, Optional | Longitude for location search. |
| `zip` | `string` | Query, Optional | ZIP code for location search. |
| `city` | `string` | Query, Optional | City for location search. |
| `state` | `string` | Query, Optional | State for location search. |
| `radius` | `double?` | Query, Optional | Search radius in miles. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetECashPartnersByLocationResponse](../../doc/models/get-e-cash-partners-by-location-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetECashPartnersByLocationResponse> result = await eCashApi.GetECashPartnersByLocationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetECashPartnersByLocationResponseErrorException)
    {
       // TODO: Handle GetECashPartnersByLocationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetECashPartnersByLocationResponseErrorException`](../../doc/models/get-e-cash-partners-by-location-response-error-exception.md) |
| 500 | Internal Server Error | [`GetECashPartnersByLocationResponseErrorException`](../../doc/models/get-e-cash-partners-by-location-response-error-exception.md) |
| 503 | Service Unavailable | [`GetECashPartnersByLocationResponseErrorException`](../../doc/models/get-e-cash-partners-by-location-response-error-exception.md) |


# Get Barcodes

Gets Active Barcodes Associated with Account Identifier

```csharp
GetBarcodesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBarcodesResponse](../../doc/models/get-barcodes-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetBarcodesResponse> result = await eCashApi.GetBarcodesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBarcodesResponseErrorException)
    {
       // TODO: Handle GetBarcodesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |


# Get Barcode Details

Retrieves specific barcode details. This endpoint allows you to retrieve the details about a specific barcode associated with a user’s account, based on the accountIdentifier.

```csharp
GetBarcodeDetailsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string barcodeHumanReadable)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `barcodeHumanReadable` | `string` | Template, Required | The human-readable barcode string. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBarcodesResponse](../../doc/models/get-barcodes-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string barcodeHumanReadable = "barcodeHumanReadable8";
try
{
    ApiResponse<GetBarcodesResponse> result = await eCashApi.GetBarcodeDetailsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        barcodeHumanReadable
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBarcodesResponseErrorException)
    {
       // TODO: Handle GetBarcodesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBarcodesResponseErrorException`](../../doc/models/get-barcodes-response-error-exception.md) |


# Generate Barcode

Generates a new barcode for an eCash Partner (retailer). Barcodes are retailer specific and can only be used once. Expiration date and time will be returned in the response.

```csharp
GenerateBarcodeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.GenerateBarcodeRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `body` | [`GenerateBarcodeRequest`](../../doc/models/generate-barcode-request.md) | Body, Optional | The request payload containing barcode generation details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GenerateBarcodeResponse](../../doc/models/generate-barcode-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GenerateBarcodeResponse> result = await eCashApi.GenerateBarcodeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GenerateBarcodeResponseErrorException)
    {
       // TODO: Handle GenerateBarcodeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GenerateBarcodeResponseErrorException`](../../doc/models/generate-barcode-response-error-exception.md) |
| 500 | Internal Server Error | [`GenerateBarcodeResponseErrorException`](../../doc/models/generate-barcode-response-error-exception.md) |
| 503 | Service Unavailable | [`GenerateBarcodeResponseErrorException`](../../doc/models/generate-barcode-response-error-exception.md) |

