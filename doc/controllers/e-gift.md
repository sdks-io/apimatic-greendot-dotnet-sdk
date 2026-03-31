# E Gift

```csharp
EGiftApi eGiftApi = client.EGiftApi;
```

## Class Name

`EGiftApi`

## Methods

* [Get E Gift Catalog](../../doc/controllers/e-gift.md#get-e-gift-catalog)
* [Purchase E Gift](../../doc/controllers/e-gift.md#purchase-e-gift)
* [Get E Gift Wallet](../../doc/controllers/e-gift.md#get-e-gift-wallet)
* [Get E Gift](../../doc/controllers/e-gift.md#get-e-gift)
* [Delete E Gift](../../doc/controllers/e-gift.md#delete-e-gift)
* [Get E Gift Balance](../../doc/controllers/e-gift.md#get-e-gift-balance)
* [Update E Gift Balance](../../doc/controllers/e-gift.md#update-e-gift-balance)
* [E Gift Get Life Time Rewards](../../doc/controllers/e-gift.md#e-gift-get-life-time-rewards)


# Get E Gift Catalog

Get the eGift catalog for the specified account and program.

```csharp
GetEGiftCatalogAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift catalog is being requested. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftCatalogResponse](../../doc/models/e-gift-catalog-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<EGiftCatalogResponse> result = await eGiftApi.GetEGiftCatalogAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftCatalogResponseErrorException)
    {
       // TODO: Handle EGiftCatalogResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftCatalogResponseErrorException`](../../doc/models/e-gift-catalog-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftCatalogResponseErrorException`](../../doc/models/e-gift-catalog-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftCatalogResponseErrorException`](../../doc/models/e-gift-catalog-response-error-exception.md) |


# Purchase E Gift

Purchase an eGift for the specified account.

```csharp
PurchaseEGiftAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.EGiftPurchaseRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account making the purchase. |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `body` | [`EGiftPurchaseRequest`](../../doc/models/e-gift-purchase-request.md) | Body, Optional | The purchase request containing product and recipient details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftPurchaseResponse](../../doc/models/e-gift-purchase-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<EGiftPurchaseResponse> result = await eGiftApi.PurchaseEGiftAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftPurchaseResponseErrorException)
    {
       // TODO: Handle EGiftPurchaseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftPurchaseResponseErrorException`](../../doc/models/e-gift-purchase-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftPurchaseResponseErrorException`](../../doc/models/e-gift-purchase-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftPurchaseResponseErrorException`](../../doc/models/e-gift-purchase-response-error-exception.md) |


# Get E Gift Wallet

Get the eGift wallet for the specified account and program, optionally including deleted eGifts.

```csharp
GetEGiftWalletAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    bool? includeDeleted = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift wallet is being requested. |
| `includeDeleted` | `bool?` | Query, Optional | Whether to include deleted eGifts in the response. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftWalletResponse](../../doc/models/e-gift-wallet-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<EGiftWalletResponse> result = await eGiftApi.GetEGiftWalletAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftWalletResponseErrorException)
    {
       // TODO: Handle EGiftWalletResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftWalletResponseErrorException`](../../doc/models/e-gift-wallet-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftWalletResponseErrorException`](../../doc/models/e-gift-wallet-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftWalletResponseErrorException`](../../doc/models/e-gift-wallet-response-error-exception.md) |


# Get E Gift

Retrieve the details of a specific eGift for the given account and program, optionally including deleted eGifts.

```csharp
GetEGiftAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string egiftId,
    bool? includeDeleted = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift is being requested. |
| `egiftId` | `string` | Template, Required | The unique identifier of the eGift to retrieve. |
| `includeDeleted` | `bool?` | Query, Optional | Whether to include deleted eGifts in the response. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftResponse](../../doc/models/e-gift-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string egiftId = "egiftId6";
try
{
    ApiResponse<EGiftResponse> result = await eGiftApi.GetEGiftAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        egiftId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftResponseErrorException)
    {
       // TODO: Handle EGiftResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftResponseErrorException`](../../doc/models/e-gift-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftResponseErrorException`](../../doc/models/e-gift-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftResponseErrorException`](../../doc/models/e-gift-response-error-exception.md) |


# Delete E Gift

Delete a specific eGift for the given account and program.

```csharp
DeleteEGiftAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string egiftId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift is being deleted. |
| `egiftId` | `string` | Template, Required | The unique identifier of the eGift to delete. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftDeleteResponse](../../doc/models/e-gift-delete-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string egiftId = "egiftId6";
try
{
    ApiResponse<EGiftDeleteResponse> result = await eGiftApi.DeleteEGiftAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        egiftId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftDeleteResponseErrorException)
    {
       // TODO: Handle EGiftDeleteResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftDeleteResponseErrorException`](../../doc/models/e-gift-delete-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftDeleteResponseErrorException`](../../doc/models/e-gift-delete-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftDeleteResponseErrorException`](../../doc/models/e-gift-delete-response-error-exception.md) |


# Get E Gift Balance

Retrieve the balance details of a specific eGift for the given account and program, optionally including deleted eGifts.

```csharp
GetEGiftBalanceAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string egiftId,
    bool? includeDeleted = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift balance is being requested. |
| `egiftId` | `string` | Template, Required | The unique identifier of the eGift to retrieve the balance for. |
| `includeDeleted` | `bool?` | Query, Optional | Whether to include deleted eGifts in the response. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftBalanceResponse](../../doc/models/e-gift-balance-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string egiftId = "egiftId6";
try
{
    ApiResponse<EGiftBalanceResponse> result = await eGiftApi.GetEGiftBalanceAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        egiftId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftBalanceResponseErrorException)
    {
       // TODO: Handle EGiftBalanceResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftBalanceResponseErrorException`](../../doc/models/e-gift-balance-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftBalanceResponseErrorException`](../../doc/models/e-gift-balance-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftBalanceResponseErrorException`](../../doc/models/e-gift-balance-response-error-exception.md) |


# Update E Gift Balance

Update the balance of a specific eGift for the given account and program.

```csharp
UpdateEGiftBalanceAsync(
    string programCode,
    string accountIdentifier,
    string egiftId,
    string xGdRequestId,
    Models.EGiftUpdateBalanceRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift balance is being updated. |
| `egiftId` | `string` | Template, Required | The unique identifier of the eGift to update the balance for. |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `body` | [`EGiftUpdateBalanceRequest`](../../doc/models/e-gift-update-balance-request.md) | Body, Optional | The request containing the details for updating the eGift balance. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftUpdateBalanceResponse](../../doc/models/e-gift-update-balance-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string egiftId = "egiftId6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<EGiftUpdateBalanceResponse> result = await eGiftApi.UpdateEGiftBalanceAsync(
        programCode,
        accountIdentifier,
        egiftId,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftUpdateBalanceResponseErrorException)
    {
       // TODO: Handle EGiftUpdateBalanceResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftUpdateBalanceResponseErrorException`](../../doc/models/e-gift-update-balance-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftUpdateBalanceResponseErrorException`](../../doc/models/e-gift-update-balance-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftUpdateBalanceResponseErrorException`](../../doc/models/e-gift-update-balance-response-error-exception.md) |


# E Gift Get Life Time Rewards

Retrieve the lifetime rewards for the specified account and program.

```csharp
EGiftGetLifeTimeRewardsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request ID for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose eGift lifetime rewards are being requested. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EGiftGetLifeTimeRewardsResponse](../../doc/models/e-gift-get-life-time-rewards-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<EGiftGetLifeTimeRewardsResponse> result = await eGiftApi.EGiftGetLifeTimeRewardsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EGiftGetLifeTimeRewardsResponseErrorException)
    {
       // TODO: Handle EGiftGetLifeTimeRewardsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EGiftGetLifeTimeRewardsResponseErrorException`](../../doc/models/e-gift-get-life-time-rewards-response-error-exception.md) |
| 500 | Internal Server Error | [`EGiftGetLifeTimeRewardsResponseErrorException`](../../doc/models/e-gift-get-life-time-rewards-response-error-exception.md) |
| 503 | Service Unavailable | [`EGiftGetLifeTimeRewardsResponseErrorException`](../../doc/models/e-gift-get-life-time-rewards-response-error-exception.md) |

