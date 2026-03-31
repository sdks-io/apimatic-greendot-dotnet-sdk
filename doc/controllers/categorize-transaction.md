# Categorize Transaction

```csharp
CategorizeTransactionApi categorizeTransactionApi = client.CategorizeTransactionApi;
```

## Class Name

`CategorizeTransactionApi`

## Methods

* [Set User Category](../../doc/controllers/categorize-transaction.md#set-user-category)
* [Get Categoried Transaction](../../doc/controllers/categorize-transaction.md#get-categoried-transaction)
* [Get User Category Summary](../../doc/controllers/categorize-transaction.md#get-user-category-summary)


# Set User Category

Sets a user-defined category for a specific transaction.

```csharp
SetUserCategoryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.SetUserCategoryRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the transaction. |
| `body` | [`SetUserCategoryRequest`](../../doc/models/set-user-category-request.md) | Body, Optional | The request payload containing category details.<br><br>- <b>AccountIdentifier</b>: The account identifier.<br><br>- <b>TransactionIdentifier</b>: The transaction identifier.<br><br>- <b>Category</b>: The category to set for the transaction. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SetUserCategoryResponse](../../doc/models/set-user-category-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<SetUserCategoryResponse> result = await categorizeTransactionApi.SetUserCategoryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SetUserCategoryResponseErrorException)
    {
       // TODO: Handle SetUserCategoryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SetUserCategoryResponseErrorException`](../../doc/models/set-user-category-response-error-exception.md) |
| 500 | Internal Server Error | [`SetUserCategoryResponseErrorException`](../../doc/models/set-user-category-response-error-exception.md) |
| 503 | Service Unavailable | [`SetUserCategoryResponseErrorException`](../../doc/models/set-user-category-response-error-exception.md) |


# Get Categoried Transaction

Retrieves the user's categorized transactions within the specified date range.

```csharp
GetCategoriedTransactionAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose transactions are being retrieved. |
| `startDate` | `string` | Query, Optional | The start date for the transaction search (optional). |
| `endDate` | `string` | Query, Optional | The end date for the transaction search (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCategoriedTransactionResponse](../../doc/models/get-categoried-transaction-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCategoriedTransactionResponse> result = await categorizeTransactionApi.GetCategoriedTransactionAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCategoriedTransactionResponseErrorException)
    {
       // TODO: Handle GetCategoriedTransactionResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCategoriedTransactionResponseErrorException`](../../doc/models/get-categoried-transaction-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCategoriedTransactionResponseErrorException`](../../doc/models/get-categoried-transaction-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCategoriedTransactionResponseErrorException`](../../doc/models/get-categoried-transaction-response-error-exception.md) |


# Get User Category Summary

Retrieves a summary of the user's categorized transactions within the specified date range.

```csharp
GetUserCategorySummaryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose transaction summary is being retrieved. |
| `startDate` | `string` | Query, Optional | The start date for the summary (optional). |
| `endDate` | `string` | Query, Optional | The end date for the summary (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetUserCategorySummaryResponse](../../doc/models/get-user-category-summary-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetUserCategorySummaryResponse> result = await categorizeTransactionApi.GetUserCategorySummaryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetUserCategorySummaryResponseErrorException)
    {
       // TODO: Handle GetUserCategorySummaryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetUserCategorySummaryResponseErrorException`](../../doc/models/get-user-category-summary-response-error-exception.md) |
| 500 | Internal Server Error | [`GetUserCategorySummaryResponseErrorException`](../../doc/models/get-user-category-summary-response-error-exception.md) |
| 503 | Service Unavailable | [`GetUserCategorySummaryResponseErrorException`](../../doc/models/get-user-category-summary-response-error-exception.md) |

