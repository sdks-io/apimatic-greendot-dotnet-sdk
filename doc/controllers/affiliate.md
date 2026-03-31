# Affiliate

```csharp
AffiliateApi affiliateApi = client.AffiliateApi;
```

## Class Name

`AffiliateApi`

## Methods

* [Create Affiliate](../../doc/controllers/affiliate.md#create-affiliate)
* [Get Affiliates List](../../doc/controllers/affiliate.md#get-affiliates-list)
* [Update Affiliate](../../doc/controllers/affiliate.md#update-affiliate)
* [Get Affiliate](../../doc/controllers/affiliate.md#get-affiliate)
* [Delete Affiliate](../../doc/controllers/affiliate.md#delete-affiliate)
* [Create Affiliate Settlement](../../doc/controllers/affiliate.md#create-affiliate-settlement)
* [Update Affiliate Settlement](../../doc/controllers/affiliate.md#update-affiliate-settlement)
* [Get Affiliate Settlement](../../doc/controllers/affiliate.md#get-affiliate-settlement)
* [Delete Affiliate Settlement](../../doc/controllers/affiliate.md#delete-affiliate-settlement)


# Create Affiliate

Creates a new affiliate for the specified program.

```csharp
CreateAffiliateAsync(
    string xGdRequestId,
    string programCode,
    Models.CreateAffiliateRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code to associate the affiliate with. |
| `body` | [`CreateAffiliateRequest`](../../doc/models/create-affiliate-request.md) | Body, Optional | The affiliate creation request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateAffiliateResponse](../../doc/models/create-affiliate-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<CreateAffiliateResponse> result = await affiliateApi.CreateAffiliateAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateAffiliateResponseErrorException)
    {
       // TODO: Handle CreateAffiliateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateAffiliateResponseErrorException`](../../doc/models/create-affiliate-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateAffiliateResponseErrorException`](../../doc/models/create-affiliate-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateAffiliateResponseErrorException`](../../doc/models/create-affiliate-response-error-exception.md) |


# Get Affiliates List

Retrieves the list of affiliates for the specified program.

```csharp
GetAffiliatesListAsync(
    string xGdRequestId,
    string programCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code to retrieve affiliates for. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAffiliatesListResponse](../../doc/models/get-affiliates-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetAffiliatesListResponse> result = await affiliateApi.GetAffiliatesListAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAffiliatesListResponseErrorException)
    {
       // TODO: Handle GetAffiliatesListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAffiliatesListResponseErrorException`](../../doc/models/get-affiliates-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAffiliatesListResponseErrorException`](../../doc/models/get-affiliates-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAffiliatesListResponseErrorException`](../../doc/models/get-affiliates-list-response-error-exception.md) |


# Update Affiliate

Updates an existing affiliate for the specified program.

```csharp
UpdateAffiliateAsync(
    string xGdRequestId,
    string programCode,
    string affiliateIdentifier,
    Models.UpdateAffiliateRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate. |
| `affiliateIdentifier` | `string` | Template, Required | The identifier of the affiliate to update. |
| `body` | [`UpdateAffiliateRequest`](../../doc/models/update-affiliate-request.md) | Body, Optional | The affiliate update request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateAffiliateResponse](../../doc/models/update-affiliate-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateIdentifier = "affiliateIdentifier6";
try
{
    ApiResponse<UpdateAffiliateResponse> result = await affiliateApi.UpdateAffiliateAsync(
        xGdRequestId,
        programCode,
        affiliateIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateAffiliateResponseErrorException)
    {
       // TODO: Handle UpdateAffiliateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateAffiliateResponseErrorException`](../../doc/models/update-affiliate-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateAffiliateResponseErrorException`](../../doc/models/update-affiliate-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateAffiliateResponseErrorException`](../../doc/models/update-affiliate-response-error-exception.md) |


# Get Affiliate

Retrieves the details of a specific affiliate for the specified program.

```csharp
GetAffiliateAsync(
    string xGdRequestId,
    string programCode,
    string affiliateIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate. |
| `affiliateIdentifier` | `string` | Template, Required | The identifier of the affiliate to retrieve. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAffiliateResponse](../../doc/models/get-affiliate-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateIdentifier = "affiliateIdentifier6";
try
{
    ApiResponse<GetAffiliateResponse> result = await affiliateApi.GetAffiliateAsync(
        xGdRequestId,
        programCode,
        affiliateIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAffiliateResponseErrorException)
    {
       // TODO: Handle GetAffiliateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAffiliateResponseErrorException`](../../doc/models/get-affiliate-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAffiliateResponseErrorException`](../../doc/models/get-affiliate-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAffiliateResponseErrorException`](../../doc/models/get-affiliate-response-error-exception.md) |


# Delete Affiliate

Deletes a specific affiliate for the specified program.

```csharp
DeleteAffiliateAsync(
    string xGdRequestId,
    string programCode,
    string affiliateIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate. |
| `affiliateIdentifier` | `string` | Template, Required | The identifier of the affiliate to delete. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteAffiliateResponse](../../doc/models/delete-affiliate-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateIdentifier = "affiliateIdentifier6";
try
{
    ApiResponse<DeleteAffiliateResponse> result = await affiliateApi.DeleteAffiliateAsync(
        xGdRequestId,
        programCode,
        affiliateIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteAffiliateResponseErrorException)
    {
       // TODO: Handle DeleteAffiliateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteAffiliateResponseErrorException`](../../doc/models/delete-affiliate-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteAffiliateResponseErrorException`](../../doc/models/delete-affiliate-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteAffiliateResponseErrorException`](../../doc/models/delete-affiliate-response-error-exception.md) |


# Create Affiliate Settlement

Creates a new affiliate settlement for the specified program.

```csharp
CreateAffiliateSettlementAsync(
    string xGdRequestId,
    string programCode,
    Models.CreateAffiliateSettlementRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code to associate the affiliate settlement with. |
| `body` | [`CreateAffiliateSettlementRequest`](../../doc/models/create-affiliate-settlement-request.md) | Body, Optional | The affiliate settlement creation request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateAffiliateSettlementResponse](../../doc/models/create-affiliate-settlement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<CreateAffiliateSettlementResponse> result = await affiliateApi.CreateAffiliateSettlementAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateAffiliateSettlementResponseErrorException)
    {
       // TODO: Handle CreateAffiliateSettlementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateAffiliateSettlementResponseErrorException`](../../doc/models/create-affiliate-settlement-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateAffiliateSettlementResponseErrorException`](../../doc/models/create-affiliate-settlement-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateAffiliateSettlementResponseErrorException`](../../doc/models/create-affiliate-settlement-response-error-exception.md) |


# Update Affiliate Settlement

Updates an existing affiliate settlement for the specified program.

```csharp
UpdateAffiliateSettlementAsync(
    string xGdRequestId,
    string programCode,
    string affiliateSettlementsIdentifier,
    Models.UpdateAffiliateSettlementRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate settlement. |
| `affiliateSettlementsIdentifier` | `string` | Template, Required | The identifier of the affiliate settlement to update. |
| `body` | [`UpdateAffiliateSettlementRequest`](../../doc/models/update-affiliate-settlement-request.md) | Body, Optional | The affiliate settlement update request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateAffiliateSettlementResponse](../../doc/models/update-affiliate-settlement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateSettlementsIdentifier = "affiliateSettlementsIdentifier4";
try
{
    ApiResponse<UpdateAffiliateSettlementResponse> result = await affiliateApi.UpdateAffiliateSettlementAsync(
        xGdRequestId,
        programCode,
        affiliateSettlementsIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateAffiliateSettlementResponseErrorException)
    {
       // TODO: Handle UpdateAffiliateSettlementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateAffiliateSettlementResponseErrorException`](../../doc/models/update-affiliate-settlement-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateAffiliateSettlementResponseErrorException`](../../doc/models/update-affiliate-settlement-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateAffiliateSettlementResponseErrorException`](../../doc/models/update-affiliate-settlement-response-error-exception.md) |


# Get Affiliate Settlement

Retrieves the details of a specific affiliate settlement for the specified program.

```csharp
GetAffiliateSettlementAsync(
    string xGdRequestId,
    string programCode,
    string affiliateSettlementIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate settlement. |
| `affiliateSettlementIdentifier` | `string` | Template, Required | The identifier of the affiliate settlement to retrieve. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAffiliateSettlementResponse](../../doc/models/get-affiliate-settlement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateSettlementIdentifier = "affiliateSettlementIdentifier6";
try
{
    ApiResponse<GetAffiliateSettlementResponse> result = await affiliateApi.GetAffiliateSettlementAsync(
        xGdRequestId,
        programCode,
        affiliateSettlementIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAffiliateSettlementResponseErrorException)
    {
       // TODO: Handle GetAffiliateSettlementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAffiliateSettlementResponseErrorException`](../../doc/models/get-affiliate-settlement-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAffiliateSettlementResponseErrorException`](../../doc/models/get-affiliate-settlement-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAffiliateSettlementResponseErrorException`](../../doc/models/get-affiliate-settlement-response-error-exception.md) |


# Delete Affiliate Settlement

Deletes a specific affiliate settlement for the specified program.

```csharp
DeleteAffiliateSettlementAsync(
    string xGdRequestId,
    string programCode,
    string affiliateSettlementIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the affiliate settlement. |
| `affiliateSettlementIdentifier` | `string` | Template, Required | The identifier of the affiliate settlement to delete. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteAffiliateSettlementResponse](../../doc/models/delete-affiliate-settlement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string affiliateSettlementIdentifier = "affiliateSettlementIdentifier6";
try
{
    ApiResponse<DeleteAffiliateSettlementResponse> result = await affiliateApi.DeleteAffiliateSettlementAsync(
        xGdRequestId,
        programCode,
        affiliateSettlementIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteAffiliateSettlementResponseErrorException)
    {
       // TODO: Handle DeleteAffiliateSettlementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteAffiliateSettlementResponseErrorException`](../../doc/models/delete-affiliate-settlement-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteAffiliateSettlementResponseErrorException`](../../doc/models/delete-affiliate-settlement-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteAffiliateSettlementResponseErrorException`](../../doc/models/delete-affiliate-settlement-response-error-exception.md) |

