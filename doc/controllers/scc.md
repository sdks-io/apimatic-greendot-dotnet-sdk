# Scc

```csharp
SccApi sccApi = client.SccApi;
```

## Class Name

`SccApi`

## Methods

* [OD Fee Eligible Transactions](../../doc/controllers/scc.md#od-fee-eligible-transactions)
* [Get Collection Account Status History](../../doc/controllers/scc.md#get-collection-account-status-history)


# OD Fee Eligible Transactions

Get OD Fee Eligible Transactions for a specified account identifier and program code.

```csharp
OdFeeEligibleTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which OD Fee Eligible Transactions are requested. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetOdFeeEligibleTransactionsResponse](../../doc/models/get-od-fee-eligible-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetOdFeeEligibleTransactionsResponse> result = await sccApi.OdFeeEligibleTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetOdFeeEligibleTransactionsResponseErrorException)
    {
       // TODO: Handle GetOdFeeEligibleTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetOdFeeEligibleTransactionsResponseErrorException`](../../doc/models/get-od-fee-eligible-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetOdFeeEligibleTransactionsResponseErrorException`](../../doc/models/get-od-fee-eligible-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetOdFeeEligibleTransactionsResponseErrorException`](../../doc/models/get-od-fee-eligible-transactions-response-error-exception.md) |


# Get Collection Account Status History

Get the collection account status history for a specified account identifier and program code.

```csharp
GetCollectionAccountStatusHistoryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which the collection account status history is requested. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCollectionAccountStatusHistoryResponse](../../doc/models/get-collection-account-status-history-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCollectionAccountStatusHistoryResponse> result = await sccApi.GetCollectionAccountStatusHistoryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCollectionAccountStatusHistoryResponseErrorException)
    {
       // TODO: Handle GetCollectionAccountStatusHistoryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCollectionAccountStatusHistoryResponseErrorException`](../../doc/models/get-collection-account-status-history-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCollectionAccountStatusHistoryResponseErrorException`](../../doc/models/get-collection-account-status-history-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCollectionAccountStatusHistoryResponseErrorException`](../../doc/models/get-collection-account-status-history-response-error-exception.md) |

