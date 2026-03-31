# Locator

```csharp
LocatorApi locatorApi = client.LocatorApi;
```

## Class Name

`LocatorApi`

## Methods

* [Get Atm Locations](../../doc/controllers/locator.md#get-atm-locations)
* [Get Retail Locations](../../doc/controllers/locator.md#get-retail-locations)


# Get Atm Locations

This endpoint provides the user with the ability to locate a nearby ATM. If the GET request is successful, the following response message will be returned along with a 200 HTTP status code

```csharp
GetAtmLocationsAsync(
    string xGdRequestId,
    string programCode,
    string address = null,
    string city = null,
    string state = null,
    string postalCode = null,
    string country = null,
    double? latitude = null,
    double? longitude = null,
    int? radius = null,
    int? offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the locator search context. |
| `address` | `string` | Query, Optional | The Street address or partial address to search for ATMs near a specific location. Optional. |
| `city` | `string` | Query, Optional | The City name to filter ATM locations. Optional. |
| `state` | `string` | Query, Optional | The State or province code (e.g., "CA" for California). Optional. |
| `postalCode` | `string` | Query, Optional | The Postal or ZIP code to filter ATM locations. Optional. |
| `country` | `string` | Query, Optional | The Country code (e.g., "US"). Optional. |
| `latitude` | `double?` | Query, Optional | The Latitude coordinate for proximity search. Optional, used with longitude. |
| `longitude` | `double?` | Query, Optional | The Longitude coordinate for proximity search. Optional, used with latitude. |
| `radius` | `int?` | Query, Optional | The Search radius in miles. Optional. Default is 100 miles if not specified or invalid. |
| `offset` | `int?` | Query, Optional | The Page number for paginated results. Optional. Default is 1. |
| `limit` | `int?` | Query, Optional | The Page size (number of results per page). Optional. Default is 20. Maximum is 100. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAtmLocationsResponse](../../doc/models/get-atm-locations-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetAtmLocationsResponse> result = await locatorApi.GetAtmLocationsAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAtmLocationsResponseErrorException)
    {
       // TODO: Handle GetAtmLocationsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAtmLocationsResponseErrorException`](../../doc/models/get-atm-locations-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAtmLocationsResponseErrorException`](../../doc/models/get-atm-locations-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAtmLocationsResponseErrorException`](../../doc/models/get-atm-locations-response-error-exception.md) |


# Get Retail Locations

The Retail Locator API allows you to search for retail locations (based on proximity) that allow swipeReload and eCash. Search participating retail locations

```csharp
GetRetailLocationsAsync(
    string xGdRequestId,
    string programCode,
    string city = null,
    string state = null,
    string postalCode = null,
    double? latitude = null,
    double? longitude = null,
    string featureSet = null,
    int? radius = null,
    int? offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the locator search context. |
| `city` | `string` | Query, Optional | The City name to filter retail locations. Optional. |
| `state` | `string` | Query, Optional | The State or province code (e.g., "CA" for California). Optional. |
| `postalCode` | `string` | Query, Optional | The Postal or ZIP code to filter retail locations. Optional. |
| `latitude` | `double?` | Query, Optional | The Latitude coordinate for proximity search. Optional, used with longitude. |
| `longitude` | `double?` | Query, Optional | The Longitude coordinate for proximity search. Optional, used with latitude. |
| `featureSet` | `string` | Query, Optional | The Comma-separated list of features to filter locations (e.g., "swipeReload,eCash"). Optional. |
| `radius` | `int?` | Query, Optional | The Search radius in miles. Optional. Default is 20 miles if not specified. |
| `offset` | `int?` | Query, Optional | The Page number for paginated results. Optional. Default is 1. Range: 1-100. |
| `limit` | `int?` | Query, Optional | The Page size (number of results per page). Optional. Default is 20. Range: 1-1000. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetRetailLocationsResponse](../../doc/models/get-retail-locations-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetRetailLocationsResponse> result = await locatorApi.GetRetailLocationsAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetRetailLocationsResponseErrorException)
    {
       // TODO: Handle GetRetailLocationsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetRetailLocationsResponseErrorException`](../../doc/models/get-retail-locations-response-error-exception.md) |
| 500 | Internal Server Error | [`GetRetailLocationsResponseErrorException`](../../doc/models/get-retail-locations-response-error-exception.md) |
| 503 | Service Unavailable | [`GetRetailLocationsResponseErrorException`](../../doc/models/get-retail-locations-response-error-exception.md) |

