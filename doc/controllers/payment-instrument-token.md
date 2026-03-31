# Payment Instrument Token

```csharp
PaymentInstrumentTokenApi paymentInstrumentTokenApi = client.PaymentInstrumentTokenApi;
```

## Class Name

`PaymentInstrumentTokenApi`

## Methods

* [Get Push Provision Config List](../../doc/controllers/payment-instrument-token.md#get-push-provision-config-list)
* [Get Payment Instrument Token List](../../doc/controllers/payment-instrument-token.md#get-payment-instrument-token-list)
* [Create Push Provision Data](../../doc/controllers/payment-instrument-token.md#create-push-provision-data)
* [Push Provision Data](../../doc/controllers/payment-instrument-token.md#push-provision-data)


# Get Push Provision Config List

This endpoint allows Partners to retrieve a list of options that can be used to add payment instruments to a digital wallet for a specific account.

```csharp
GetPushProvisionConfigListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking the request. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve push provision config options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPushProvisionConfigListResponse](../../doc/models/get-push-provision-config-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetPushProvisionConfigListResponse> result = await paymentInstrumentTokenApi.GetPushProvisionConfigListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPushProvisionConfigListResponseErrorException)
    {
       // TODO: Handle GetPushProvisionConfigListResponseErrorException exception here
    }
    if (e is ResponseBaseErrorException)
    {
       // TODO: Handle ResponseBaseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPushProvisionConfigListResponseErrorException`](../../doc/models/get-push-provision-config-list-response-error-exception.md) |
| 404 | Not Found | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 500 | Internal Server Error | [`GetPushProvisionConfigListResponseErrorException`](../../doc/models/get-push-provision-config-list-response-error-exception.md) |
| 503 | Service Unavailable | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |


# Get Payment Instrument Token List

This endpoint allows the retrieval of all eWallet tokens previously provisioned into a digital wallet for a specific account based on the accountIdentifier provided in the request. Optionally, results can be filtered by user, device, or payment instrument.

```csharp
GetPaymentInstrumentTokenListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier = null,
    string deviceId = null,
    string paymentInstrumentIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking the request. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve payment instrument tokens. |
| `userIdentifier` | `string` | Query, Optional | (Optional) The unique identifier of the user to filter tokens by user. |
| `deviceId` | `string` | Query, Optional | (Optional) The device identifier to filter tokens by device. (Obsolete: only available in some cases.) |
| `paymentInstrumentIdentifier` | `string` | Query, Optional | (Optional) The unique identifier of the payment instrument to filter tokens by instrument. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPaymentInstrumentTokenListResponse](../../doc/models/get-payment-instrument-token-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetPaymentInstrumentTokenListResponse> result = await paymentInstrumentTokenApi.GetPaymentInstrumentTokenListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPaymentInstrumentTokenListResponseErrorException)
    {
       // TODO: Handle GetPaymentInstrumentTokenListResponseErrorException exception here
    }
    if (e is ResponseBaseErrorException)
    {
       // TODO: Handle ResponseBaseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPaymentInstrumentTokenListResponseErrorException`](../../doc/models/get-payment-instrument-token-list-response-error-exception.md) |
| 404 | Not Found | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 500 | Internal Server Error | [`GetPaymentInstrumentTokenListResponseErrorException`](../../doc/models/get-payment-instrument-token-list-response-error-exception.md) |
| 503 | Service Unavailable | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |


# Create Push Provision Data

Creates Push Provisioning Data for App-Initiated Digital Wallet Operations. This endpoint generates the data required to provision a payment instrument into a digital wallet (e.g., Apple Pay, Google Pay, Samsung Pay) for a specific account and payment instrument. The request must include device and wallet provider information.

```csharp
CreatePushProvisionDataAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.CreatePushProvisionDataRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking the request. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to create push provision data. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | The unique identifier of the payment instrument to be provisioned into the digital wallet. |
| `body` | [`CreatePushProvisionDataRequest`](../../doc/models/create-push-provision-data-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreatePushProvisionDataRequest object containing wallet provider and device data required for provisioning. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePushProvisionDataResponse](../../doc/models/create-push-provision-data-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<CreatePushProvisionDataResponse> result = await paymentInstrumentTokenApi.CreatePushProvisionDataAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseBaseErrorException)
    {
       // TODO: Handle ResponseBaseErrorException exception here
    }
    if (e is CreatePushProvisionDataResponseErrorException)
    {
       // TODO: Handle CreatePushProvisionDataResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreatePushProvisionDataResponseErrorException`](../../doc/models/create-push-provision-data-response-error-exception.md) |
| 404 | Not Found | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 500 | Internal Server Error | [`CreatePushProvisionDataResponseErrorException`](../../doc/models/create-push-provision-data-response-error-exception.md) |
| 503 | Service Unavailable | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |


# Push Provision Data

Creates Push Provisioning Data for App-Initiated Digital Wallet Operations. This endpoint generates the data required to provision a payment instrument into a digital wallet (e.g., Apple Pay, Google Pay, Samsung Pay) for a specific account and payment instrument. The request must include device and wallet provider information.

```csharp
PushProvisionDataAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.CreatePushProvisionDataRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking the request. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to create push provision data. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | The unique identifier of the payment instrument to be provisioned into the digital wallet. |
| `body` | [`CreatePushProvisionDataRequest`](../../doc/models/create-push-provision-data-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreatePushProvisionDataRequest object containing wallet provider and device data required for provisioning. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePushProvisionDataResponse](../../doc/models/create-push-provision-data-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<CreatePushProvisionDataResponse> result = await paymentInstrumentTokenApi.PushProvisionDataAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseBaseErrorException)
    {
       // TODO: Handle ResponseBaseErrorException exception here
    }
    if (e is CreatePushProvisionDataResponseErrorException)
    {
       // TODO: Handle CreatePushProvisionDataResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreatePushProvisionDataResponseErrorException`](../../doc/models/create-push-provision-data-response-error-exception.md) |
| 404 | Not Found | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 500 | Internal Server Error | [`CreatePushProvisionDataResponseErrorException`](../../doc/models/create-push-provision-data-response-error-exception.md) |
| 503 | Service Unavailable | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |

