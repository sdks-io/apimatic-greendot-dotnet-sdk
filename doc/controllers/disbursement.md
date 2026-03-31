# Disbursement

```csharp
DisbursementApi disbursementApi = client.DisbursementApi;
```

## Class Name

`DisbursementApi`

## Methods

* [Create Bank Card Link](../../doc/controllers/disbursement.md#create-bank-card-link)
* [Create Cash Link](../../doc/controllers/disbursement.md#create-cash-link)
* [Create Ach Link](../../doc/controllers/disbursement.md#create-ach-link)
* [Get Transfer Status](../../doc/controllers/disbursement.md#get-transfer-status)
* [Transfer Create Disbursement Transfer](../../doc/controllers/disbursement.md#transfer-create-disbursement-transfer)
* [Update Transfer Update Disbursement Transfer](../../doc/controllers/disbursement.md#update-transfer-update-disbursement-transfer)


# Create Bank Card Link

Creates a new disbursement link to a bank card for the specified account and program.

```csharp
CreateBankCardLinkAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateDisbursementBankCardRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `body` | [`CreateDisbursementBankCardRequest`](../../doc/models/create-disbursement-bank-card-request.md) | Body, Optional | The request payload containing encrypted bank card data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateBankCardResponse](../../doc/models/create-bank-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateBankCardResponse> result = await disbursementApi.CreateBankCardLinkAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateBankCardResponseErrorException)
    {
       // TODO: Handle CreateBankCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateBankCardResponseErrorException`](../../doc/models/create-bank-card-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateBankCardResponseErrorException`](../../doc/models/create-bank-card-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateBankCardResponseErrorException`](../../doc/models/create-bank-card-response-error-exception.md) |


# Create Cash Link

Creates a new disbursement link for cash pickup for the specified account and program.

```csharp
CreateCashLinkAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateDisbursementCashRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `body` | [`CreateDisbursementCashRequest`](../../doc/models/create-disbursement-cash-request.md) | Body, Optional | The request payload containing encrypted cash data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateDisbursementCashResponse](../../doc/models/create-disbursement-cash-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateDisbursementCashResponse> result = await disbursementApi.CreateCashLinkAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateDisbursementCashResponseErrorException)
    {
       // TODO: Handle CreateDisbursementCashResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateDisbursementCashResponseErrorException`](../../doc/models/create-disbursement-cash-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateDisbursementCashResponseErrorException`](../../doc/models/create-disbursement-cash-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateDisbursementCashResponseErrorException`](../../doc/models/create-disbursement-cash-response-error-exception.md) |


# Create Ach Link

Creates a new disbursement link to an ACH (bank account) for the specified account and program.

```csharp
CreateAchLinkAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateDisbursementAchRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `body` | [`CreateDisbursementAchRequest`](../../doc/models/create-disbursement-ach-request.md) | Body, Optional | The request payload containing encrypted ACH data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateDisbursementAchResponse](../../doc/models/create-disbursement-ach-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateDisbursementAchResponse> result = await disbursementApi.CreateAchLinkAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateDisbursementAchResponseErrorException)
    {
       // TODO: Handle CreateDisbursementAchResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateDisbursementAchResponseErrorException`](../../doc/models/create-disbursement-ach-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateDisbursementAchResponseErrorException`](../../doc/models/create-disbursement-ach-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateDisbursementAchResponseErrorException`](../../doc/models/create-disbursement-ach-response-error-exception.md) |


# Get Transfer Status

Retrieves the status and details of a specific disbursement transfer for the given account and program.

```csharp
GetTransferStatusAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier of the transfer. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransferStatusResponse](../../doc/models/get-transfer-status-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<GetTransferStatusResponse> result = await disbursementApi.GetTransferStatusAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransferStatusResponseErrorException)
    {
       // TODO: Handle GetTransferStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransferStatusResponseErrorException`](../../doc/models/get-transfer-status-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransferStatusResponseErrorException`](../../doc/models/get-transfer-status-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransferStatusResponseErrorException`](../../doc/models/get-transfer-status-response-error-exception.md) |


# Transfer Create Disbursement Transfer

Performs a generic disbursement transfer for the specified account and program. Use for sending funds to a destination.

```csharp
TransferCreateDisbursementTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier,
    Models.CreateTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier of the transfer. |
| `body` | [`CreateTransferRequest`](../../doc/models/create-transfer-request.md) | Body, Optional | The request payload containing transfer details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateTransferResponse](../../doc/models/create-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<CreateTransferResponse> result = await disbursementApi.TransferCreateDisbursementTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateTransferResponseErrorException)
    {
       // TODO: Handle CreateTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateTransferResponseErrorException`](../../doc/models/create-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateTransferResponseErrorException`](../../doc/models/create-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateTransferResponseErrorException`](../../doc/models/create-transfer-response-error-exception.md) |


# Update Transfer Update Disbursement Transfer

Updates an existing disbursement transfer, such as canceling a claim code, for the specified account and program.

```csharp
UpdateTransferUpdateDisbursementTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier,
    Models.DisbursementUpdateTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier of the transfer. |
| `body` | [`DisbursementUpdateTransferRequest`](../../doc/models/disbursement-update-transfer-request.md) | Body, Optional | The request payload containing update details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DisbursementUpdateTransferResponse](../../doc/models/disbursement-update-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<DisbursementUpdateTransferResponse> result = await disbursementApi.UpdateTransferUpdateDisbursementTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DisbursementUpdateTransferResponseErrorException)
    {
       // TODO: Handle DisbursementUpdateTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DisbursementUpdateTransferResponseErrorException`](../../doc/models/disbursement-update-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`DisbursementUpdateTransferResponseErrorException`](../../doc/models/disbursement-update-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`DisbursementUpdateTransferResponseErrorException`](../../doc/models/disbursement-update-transfer-response-error-exception.md) |

