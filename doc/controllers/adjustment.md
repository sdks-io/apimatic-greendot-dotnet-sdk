# Adjustment

```csharp
AdjustmentApi adjustmentApi = client.AdjustmentApi;
```

## Class Name

`AdjustmentApi`

## Methods

* [Adjust Balance](../../doc/controllers/adjustment.md#adjust-balance)
* [Get Adjust Balance Status](../../doc/controllers/adjustment.md#get-adjust-balance-status)


# Adjust Balance

The following adjustment types must be specifically configured for a program code in order to be used by a partner.

- promo and promoReversal
- instructionCredit and instructionDebit
- disbursement, disbursementReversal
- anyDebitOut, anyDebitOutReversal
- achOut, achOutReversal

If an adjustmentType has not been configured for a program code, then the request will be rejected.

If you have any further questions, please contact your Green Dot Product liaisons. Request Parameters.

```csharp
AdjustBalanceAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string xGdMaxRetryDuration = null,
    string xGdCallMode = null,
    Models.AdjustBalanceRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account to adjust. |
| `xGdMaxRetryDuration` | `string` | Header, Optional | The maximum retry duration for the adjustment operation (optional). |
| `xGdCallMode` | `string` | Header, Optional | The call mode for AB testing or routing (optional). |
| `body` | [`AdjustBalanceRequest`](../../doc/models/adjust-balance-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.AdjustBalanceRequest containing adjustment details such as amount, type, and description. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AdjustBalanceResponse](../../doc/models/adjust-balance-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<AdjustBalanceResponse> result = await adjustmentApi.AdjustBalanceAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AdjustBalanceResponseErrorException)
    {
       // TODO: Handle AdjustBalanceResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AdjustBalanceResponseErrorException`](../../doc/models/adjust-balance-response-error-exception.md) |
| 500 | Internal Server Error | [`AdjustBalanceResponseErrorException`](../../doc/models/adjust-balance-response-error-exception.md) |
| 503 | Service Unavailable | [`AdjustBalanceResponseErrorException`](../../doc/models/adjust-balance-response-error-exception.md) |


# Get Adjust Balance Status

Check the Status of Adjustments to BaaS Account Balances

```csharp
GetAdjustBalanceStatusAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string adjustmentIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. |
| `adjustmentIdentifier` | `string` | Template, Required | The unique identifier for the adjustment request. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAdjustAccountBalanceStatusResponse](../../doc/models/get-adjust-account-balance-status-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string adjustmentIdentifier = "adjustmentIdentifier2";
try
{
    ApiResponse<GetAdjustAccountBalanceStatusResponse> result = await adjustmentApi.GetAdjustBalanceStatusAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        adjustmentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAdjustAccountBalanceStatusResponseErrorException)
    {
       // TODO: Handle GetAdjustAccountBalanceStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAdjustAccountBalanceStatusResponseErrorException`](../../doc/models/get-adjust-account-balance-status-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAdjustAccountBalanceStatusResponseErrorException`](../../doc/models/get-adjust-account-balance-status-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAdjustAccountBalanceStatusResponseErrorException`](../../doc/models/get-adjust-account-balance-status-response-error-exception.md) |

