# Payment

```csharp
PaymentApi paymentApi = client.PaymentApi;
```

## Class Name

`PaymentApi`

## Methods

* [Get Payments](../../doc/controllers/payment.md#get-payments)
* [Authorize Payment](../../doc/controllers/payment.md#authorize-payment)
* [Get Purchase Status](../../doc/controllers/payment.md#get-purchase-status)


# Get Payments

Retrieves the last calculated minimum payment for a customer after scheduling a one-time SCC payment and choosing the minimum-amount option.

```csharp
GetPaymentsAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose payment details are being retrieved. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetSccPaymentResponse](../../doc/models/get-scc-payment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetSccPaymentResponse> result = await paymentApi.GetPaymentsAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetSccPaymentResponseErrorException)
    {
       // TODO: Handle GetSccPaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetSccPaymentResponseErrorException`](../../doc/models/get-scc-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetSccPaymentResponseErrorException`](../../doc/models/get-scc-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetSccPaymentResponseErrorException`](../../doc/models/get-scc-payment-response-error-exception.md) |


# Authorize Payment

Authorizes a closed loop transaction for the specified payment instrument and amount.

```csharp
AuthorizePaymentAsync(
    string xGdRequestId,
    string programCode,
    Models.AuthorizePaymentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`AuthorizePaymentRequest`](../../doc/models/authorize-payment-request.md) | Body, Optional | The request payload containing authorization details.<br><br>- <b>PaymentInstrumentIdentifier</b>: The payment instrument identifier.<br><br>- <b>TransactionAmount</b>: The amount to authorize.<br><br>- <b>Merchant</b>: The merchant details.<br><br>- <b>EncryptedCardData</b>: The encrypted card data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AuthorizePaymentResponse](../../doc/models/authorize-payment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<AuthorizePaymentResponse> result = await paymentApi.AuthorizePaymentAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AuthorizePaymentResponseErrorException)
    {
       // TODO: Handle AuthorizePaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AuthorizePaymentResponseErrorException`](../../doc/models/authorize-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`AuthorizePaymentResponseErrorException`](../../doc/models/authorize-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`AuthorizePaymentResponseErrorException`](../../doc/models/authorize-payment-response-error-exception.md) |


# Get Purchase Status

Retrieves the status of a closed loop transaction using the payment instrument identifier and retrieval reference number.

```csharp
GetPurchaseStatusAsync(
    string xGdRequestId,
    string programCode,
    string paymentInstrumentIdentifier,
    string retrievalReferenceNumber)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | The payment instrument identifier for the transaction. |
| `retrievalReferenceNumber` | `string` | Template, Required | The retrieval reference number for the transaction. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPurchaseStatusResponse](../../doc/models/get-purchase-status-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
string retrievalReferenceNumber = "retrievalReferenceNumber0";
try
{
    ApiResponse<GetPurchaseStatusResponse> result = await paymentApi.GetPurchaseStatusAsync(
        xGdRequestId,
        programCode,
        paymentInstrumentIdentifier,
        retrievalReferenceNumber
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPurchaseStatusResponseErrorException)
    {
       // TODO: Handle GetPurchaseStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPurchaseStatusResponseErrorException`](../../doc/models/get-purchase-status-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPurchaseStatusResponseErrorException`](../../doc/models/get-purchase-status-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPurchaseStatusResponseErrorException`](../../doc/models/get-purchase-status-response-error-exception.md) |

