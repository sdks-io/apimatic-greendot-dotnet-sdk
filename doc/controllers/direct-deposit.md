# Direct Deposit

```csharp
DirectDepositApi directDepositApi = client.DirectDepositApi;
```

## Class Name

`DirectDepositApi`

## Methods

* [Create Manual Form](../../doc/controllers/direct-deposit.md#create-manual-form)
* [Create Switch Attempt](../../doc/controllers/direct-deposit.md#create-switch-attempt)
* [Get All Switch Attempts](../../doc/controllers/direct-deposit.md#get-all-switch-attempts)
* [Update Switch Attempt](../../doc/controllers/direct-deposit.md#update-switch-attempt)
* [Get Latest Switch Attempt](../../doc/controllers/direct-deposit.md#get-latest-switch-attempt)


# Create Manual Form

Creates a manual form for a direct deposit switch, allowing users to manually initiate a direct deposit setup. The request payload must include account and bank details.

```csharp
CreateManualFormAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateDirectDepositManualFormRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the direct deposit context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |
| `body` | [`CreateDirectDepositManualFormRequest`](../../doc/models/create-direct-deposit-manual-form-request.md) | Body, Optional | The manual form request payload, which includes the full name, account number, routing number, bank name, and address. See Gd.Bos.DataTransfer.Request.CreateDirectDepositManualFormRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateDirectDepositManualFormResponse](../../doc/models/create-direct-deposit-manual-form-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateDirectDepositManualFormResponse> result = await directDepositApi.CreateManualFormAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateDirectDepositManualFormResponseErrorException)
    {
       // TODO: Handle CreateDirectDepositManualFormResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateDirectDepositManualFormResponseErrorException`](../../doc/models/create-direct-deposit-manual-form-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateDirectDepositManualFormResponseErrorException`](../../doc/models/create-direct-deposit-manual-form-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateDirectDepositManualFormResponseErrorException`](../../doc/models/create-direct-deposit-manual-form-response-error-exception.md) |


# Create Switch Attempt

Creates a new direct deposit switch attempt for the specified account, initiating the process to switch direct deposit to a new account. The response includes vendor and switch details.

```csharp
CreateSwitchAttemptAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the direct deposit context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateDirectDepositSwitchAttemptResponse](../../doc/models/create-direct-deposit-switch-attempt-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateDirectDepositSwitchAttemptResponse> result = await directDepositApi.CreateSwitchAttemptAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateDirectDepositSwitchAttemptResponseErrorException)
    {
       // TODO: Handle CreateDirectDepositSwitchAttemptResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/create-direct-deposit-switch-attempt-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/create-direct-deposit-switch-attempt-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/create-direct-deposit-switch-attempt-response-error-exception.md) |


# Get All Switch Attempts

Retrieves all direct deposit switch attempts for the specified account. The response includes a list of switch attempts with status and vendor information.

```csharp
GetAllSwitchAttemptsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the direct deposit context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllDdSwitchAttemptsResponse](../../doc/models/get-all-dd-switch-attempts-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAllDdSwitchAttemptsResponse> result = await directDepositApi.GetAllSwitchAttemptsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllDdSwitchAttemptsResponseErrorException)
    {
       // TODO: Handle GetAllDdSwitchAttemptsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAllDdSwitchAttemptsResponseErrorException`](../../doc/models/get-all-dd-switch-attempts-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAllDdSwitchAttemptsResponseErrorException`](../../doc/models/get-all-dd-switch-attempts-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAllDdSwitchAttemptsResponseErrorException`](../../doc/models/get-all-dd-switch-attempts-response-error-exception.md) |


# Update Switch Attempt

Updates an existing direct deposit switch attempt for the specified account and switch ID. The request payload must include the patch object with the fields to update.

```csharp
UpdateSwitchAttemptAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string switchId,
    Models.UpdateDirectDepositSwitchAttemptRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the direct deposit context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |
| `switchId` | `string` | Template, Required | The unique identifier for the switch attempt to update. |
| `body` | [`UpdateDirectDepositSwitchAttemptRequest`](../../doc/models/update-direct-deposit-switch-attempt-request.md) | Body, Optional | The update request payload, which includes a patch object with fields to update. See Gd.Bos.DataTransfer.Request.UpdateDirectDepositSwitchAttemptRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateDirectDepositSwitchAttemptResponse](../../doc/models/update-direct-deposit-switch-attempt-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string switchId = "switchId0";
try
{
    ApiResponse<UpdateDirectDepositSwitchAttemptResponse> result = await directDepositApi.UpdateSwitchAttemptAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        switchId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateDirectDepositSwitchAttemptResponseErrorException)
    {
       // TODO: Handle UpdateDirectDepositSwitchAttemptResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/update-direct-deposit-switch-attempt-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/update-direct-deposit-switch-attempt-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateDirectDepositSwitchAttemptResponseErrorException`](../../doc/models/update-direct-deposit-switch-attempt-response-error-exception.md) |


# Get Latest Switch Attempt

Retrieves the latest direct deposit switch attempt for the specified account. The response includes switch status and vendor information.

```csharp
GetLatestSwitchAttemptAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the direct deposit context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetLatestDdSwitchAttemptResponse](../../doc/models/get-latest-dd-switch-attempt-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetLatestDdSwitchAttemptResponse> result = await directDepositApi.GetLatestSwitchAttemptAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetLatestDdSwitchAttemptResponseErrorException)
    {
       // TODO: Handle GetLatestDdSwitchAttemptResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetLatestDdSwitchAttemptResponseErrorException`](../../doc/models/get-latest-dd-switch-attempt-response-error-exception.md) |
| 500 | Internal Server Error | [`GetLatestDdSwitchAttemptResponseErrorException`](../../doc/models/get-latest-dd-switch-attempt-response-error-exception.md) |
| 503 | Service Unavailable | [`GetLatestDdSwitchAttemptResponseErrorException`](../../doc/models/get-latest-dd-switch-attempt-response-error-exception.md) |

