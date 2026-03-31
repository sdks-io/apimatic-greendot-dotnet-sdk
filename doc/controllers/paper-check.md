# Paper Check

```csharp
PaperCheckApi paperCheckApi = client.PaperCheckApi;
```

## Class Name

`PaperCheckApi`

## Methods

* [Stop Paper Check Payment](../../doc/controllers/paper-check.md#stop-paper-check-payment)
* [Check Book Order](../../doc/controllers/paper-check.md#check-book-order)
* [Get Check Book Orders](../../doc/controllers/paper-check.md#get-check-book-orders)
* [Get Check Book Images](../../doc/controllers/paper-check.md#get-check-book-images)


# Stop Paper Check Payment

Stops payment on a paper check. Partners can request a stop payment on checks by providing the check number and account identifier.

```csharp
StopPaperCheckPaymentAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.StopPaperCheckPaymentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the paper check. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`StopPaperCheckPaymentRequest`](../../doc/models/stop-paper-check-payment-request.md) | Body, Optional | The request payload containing paper check payment details.<br><br>- <b>AccountIdentifier</b>: The account identifier.<br><br>- <b>CheckNumber</b>: The check number to stop payment on.<br><br>- <b>CheckInventoryStatus</b>: The status of the check inventory. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.StopPaperCheckPaymentResponse](../../doc/models/stop-paper-check-payment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<StopPaperCheckPaymentResponse> result = await paperCheckApi.StopPaperCheckPaymentAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is StopPaperCheckPaymentResponseErrorException)
    {
       // TODO: Handle StopPaperCheckPaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`StopPaperCheckPaymentResponseErrorException`](../../doc/models/stop-paper-check-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`StopPaperCheckPaymentResponseErrorException`](../../doc/models/stop-paper-check-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`StopPaperCheckPaymentResponseErrorException`](../../doc/models/stop-paper-check-payment-response-error-exception.md) |


# Check Book Order

Updates the status of a paper check book order, such as marking it as not received.

```csharp
CheckBookOrderAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.CheckBookOrderRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the check book order. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`CheckBookOrderRequest`](../../doc/models/check-book-order-request.md) | Body, Optional | The request payload containing check book order details.<br><br>- <b>AccountIdentifier</b>: The account identifier.<br><br>- <b>OrderConfirmationToken</b>: The confirmation token for the check book order.<br><br>- <b>CheckBookOrderStatus</b>: The status of the check book order. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckBookOrderResponse](../../doc/models/check-book-order-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CheckBookOrderResponse> result = await paperCheckApi.CheckBookOrderAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CheckBookOrderResponseErrorException)
    {
       // TODO: Handle CheckBookOrderResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CheckBookOrderResponseErrorException`](../../doc/models/check-book-order-response-error-exception.md) |
| 500 | Internal Server Error | [`CheckBookOrderResponseErrorException`](../../doc/models/check-book-order-response-error-exception.md) |
| 503 | Service Unavailable | [`CheckBookOrderResponseErrorException`](../../doc/models/check-book-order-response-error-exception.md) |


# Get Check Book Orders

Retrieves the list of check book orders for the specified account. Optionally filter by order confirmation token.

```csharp
GetCheckBookOrdersAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string orderConfirmationToken = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the check book orders. |
| `orderConfirmationToken` | `string` | Query, Optional | The confirmation token for the check book order (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCheckBookOrdersResponse](../../doc/models/get-check-book-orders-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCheckBookOrdersResponse> result = await paperCheckApi.GetCheckBookOrdersAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCheckBookOrdersResponseErrorException)
    {
       // TODO: Handle GetCheckBookOrdersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCheckBookOrdersResponseErrorException`](../../doc/models/get-check-book-orders-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCheckBookOrdersResponseErrorException`](../../doc/models/get-check-book-orders-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCheckBookOrdersResponseErrorException`](../../doc/models/get-check-book-orders-response-error-exception.md) |


# Get Check Book Images

Retrieves images of check payments for the specified account and check number, including the requested image face type.

```csharp
GetCheckBookImagesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string checkNumber = null,
    string imageFaceType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the check payment images. |
| `checkNumber` | `string` | Query, Optional | The check number for which images are requested. |
| `imageFaceType` | `string` | Query, Optional | The face type of the check image (e.g., front, back). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCheckBookImageResponse](../../doc/models/get-check-book-image-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCheckBookImageResponse> result = await paperCheckApi.GetCheckBookImagesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCheckBookImageResponseErrorException)
    {
       // TODO: Handle GetCheckBookImageResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCheckBookImageResponseErrorException`](../../doc/models/get-check-book-image-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCheckBookImageResponseErrorException`](../../doc/models/get-check-book-image-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCheckBookImageResponseErrorException`](../../doc/models/get-check-book-image-response-error-exception.md) |

