# Purse

```csharp
PurseApi purseApi = client.PurseApi;
```

## Class Name

`PurseApi`

## Methods

* [Create Purse](../../doc/controllers/purse.md#create-purse)
* [Get Purses](../../doc/controllers/purse.md#get-purses)
* [Create Credit Builder Purse](../../doc/controllers/purse.md#create-credit-builder-purse)
* [Update Purse](../../doc/controllers/purse.md#update-purse)
* [Close Purse](../../doc/controllers/purse.md#close-purse)
* [Calculate Interest](../../doc/controllers/purse.md#calculate-interest)


# Create Purse

Creates a new savings purse for an account. Only allowed if the account status is normal. Interest Rate Tier information is included if provided. Returns the created purse details.

```csharp
CreatePurseAsync(
    string accountIdentifier,
    string programCode,
    string xGdRequestId,
    Models.CreatePurseRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which the purse is created. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `body` | [`CreatePurseRequest`](../../doc/models/create-purse-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreatePurseRequest object containing purse details, such as type, description, goal amount, and interest rate tier. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePurseResponse](../../doc/models/create-purse-response.md).

## Example Usage

```csharp
string accountIdentifier = "accountIdentifier2";
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreatePurseResponse> result = await purseApi.CreatePurseAsync(
        accountIdentifier,
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreatePurseResponseErrorException)
    {
       // TODO: Handle CreatePurseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreatePurseResponseErrorException`](../../doc/models/create-purse-response-error-exception.md) |
| 500 | Internal Server Error | [`CreatePurseResponseErrorException`](../../doc/models/create-purse-response-error-exception.md) |
| 503 | Service Unavailable | [`CreatePurseResponseErrorException`](../../doc/models/create-purse-response-error-exception.md) |


# Get Purses

Retrieves all purses and balances for an account, including available and ledger balances. Returns purse details and transfer status.

```csharp
GetPursesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose purses are being retrieved. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPursesResponse](../../doc/models/get-purses-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetPursesResponse> result = await purseApi.GetPursesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPursesResponseErrorException)
    {
       // TODO: Handle GetPursesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPursesResponseErrorException`](../../doc/models/get-purses-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPursesResponseErrorException`](../../doc/models/get-purses-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPursesResponseErrorException`](../../doc/models/get-purses-response-error-exception.md) |


# Create Credit Builder Purse

Processes a payment on an existing Credit Builder purse associated with an account. Only allowed if the account status is normal. Returns the payment result, including transfer identifier and status.

```csharp
CreateCreditBuilderPurseAsync(
    string accountIdentifier,
    string programCode,
    string xGdRequestId,
    string purseIdentifier,
    Models.CreditBuilderPaymentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountIdentifier` | `string` | Template, Required | - |
| `programCode` | `string` | Template, Required | - |
| `xGdRequestId` | `string` | Header, Required | - |
| `purseIdentifier` | `string` | Template, Required | - |
| `body` | [`CreditBuilderPaymentRequest`](../../doc/models/credit-builder-payment-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreditBuilderPaymentResponse](../../doc/models/credit-builder-payment-response.md).

## Example Usage

```csharp
string accountIdentifier = "accountIdentifier2";
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<CreditBuilderPaymentResponse> result = await purseApi.CreateCreditBuilderPurseAsync(
        accountIdentifier,
        programCode,
        xGdRequestId,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreditBuilderPaymentResponseErrorException)
    {
       // TODO: Handle CreditBuilderPaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreditBuilderPaymentResponseErrorException`](../../doc/models/credit-builder-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`CreditBuilderPaymentResponseErrorException`](../../doc/models/credit-builder-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`CreditBuilderPaymentResponseErrorException`](../../doc/models/credit-builder-payment-response-error-exception.md) |


# Update Purse

Updates the details of a specific purse, such as description, goal amount, icon, and round-up settings. Returns the updated purse details.

```csharp
UpdatePurseAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier,
    Models.UpdatePurseRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose purse is being updated. |
| `purseIdentifier` | `string` | Template, Required | The unique identifier of the purse to update. |
| `body` | [`UpdatePurseRequest`](../../doc/models/update-purse-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdatePurseRequest object containing updated purse details, such as description, goal amount, and round-up settings. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdatePurseResponse](../../doc/models/update-purse-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<UpdatePurseResponse> result = await purseApi.UpdatePurseAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdatePurseResponseErrorException)
    {
       // TODO: Handle UpdatePurseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdatePurseResponseErrorException`](../../doc/models/update-purse-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdatePurseResponseErrorException`](../../doc/models/update-purse-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdatePurseResponseErrorException`](../../doc/models/update-purse-response-error-exception.md) |


# Close Purse

Closes an empty, non-spending savings purse for an account. Only allowed for purses with zero balance. Returns the status of the close operation.

```csharp
ClosePurseAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose purse is being closed. |
| `purseIdentifier` | `string` | Template, Required | The unique identifier of the purse to close. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ClosePurseResponse](../../doc/models/close-purse-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<ClosePurseResponse> result = await purseApi.ClosePurseAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ClosePurseResponseErrorException)
    {
       // TODO: Handle ClosePurseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ClosePurseResponseErrorException`](../../doc/models/close-purse-response-error-exception.md) |
| 500 | Internal Server Error | [`ClosePurseResponseErrorException`](../../doc/models/close-purse-response-error-exception.md) |
| 503 | Service Unavailable | [`ClosePurseResponseErrorException`](../../doc/models/close-purse-response-error-exception.md) |


# Calculate Interest

Calculates interest earned for a purse over a specified date range. Dates must be in YYYY-MM-DD format and the end date must be in the past. Returns the calculated interest amount.

```csharp
CalculateInterestAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose purse interest is being calculated. |
| `purseIdentifier` | `string` | Template, Required | The unique identifier of the purse for which interest is calculated. |
| `startDate` | `string` | Query, Optional | The start date for interest calculation (YYYY-MM-DD). Must be less than or equal to endDate. |
| `endDate` | `string` | Query, Optional | The end date for interest calculation (YYYY-MM-DD). Must be a past date. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetInterestEarnedResponse](../../doc/models/get-interest-earned-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<GetInterestEarnedResponse> result = await purseApi.CalculateInterestAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetInterestEarnedResponseErrorException)
    {
       // TODO: Handle GetInterestEarnedResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetInterestEarnedResponseErrorException`](../../doc/models/get-interest-earned-response-error-exception.md) |
| 500 | Internal Server Error | [`GetInterestEarnedResponseErrorException`](../../doc/models/get-interest-earned-response-error-exception.md) |
| 503 | Service Unavailable | [`GetInterestEarnedResponseErrorException`](../../doc/models/get-interest-earned-response-error-exception.md) |

