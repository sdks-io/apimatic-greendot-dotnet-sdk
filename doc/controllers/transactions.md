# Transactions

```csharp
TransactionsApi transactionsApi = client.TransactionsApi;
```

## Class Name

`TransactionsApi`

## Methods

* [Get Transaction Pagination](../../doc/controllers/transactions.md#get-transaction-pagination)
* [Get Transactions](../../doc/controllers/transactions.md#get-transactions)
* [Get Interest Earned](../../doc/controllers/transactions.md#get-interest-earned)
* [Get Direct Deposits](../../doc/controllers/transactions.md#get-direct-deposits)
* [Get Direct Depositor](../../doc/controllers/transactions.md#get-direct-depositor)
* [Get Cash Back Rewards Transactions](../../doc/controllers/transactions.md#get-cash-back-rewards-transactions)
* [Get Related Transactions](../../doc/controllers/transactions.md#get-related-transactions)
* [Get Overdraft Fee Auth Transactions](../../doc/controllers/transactions.md#get-overdraft-fee-auth-transactions)
* [Get Overdraft Transactions](../../doc/controllers/transactions.md#get-overdraft-transactions)


# Get Transaction Pagination

Retrieves a paginated list of transactions for the specified account, allowing clients to page through large sets of transaction data.

```csharp
GetTransactionPaginationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int? offset = null,
    int? limit = null,
    string purseIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | This value identifies the program type of the account to be created. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier (UID) or GUID for the account involved in this transaction. |
| `offset` | `int?` | Query, Optional | The zero-based index of the first transaction to return. Used for pagination. Optional. |
| `limit` | `int?` | Query, Optional | The maximum number of transactions to return in the response. Optional. |
| `purseIdentifier` | `string` | Query, Optional | The unique identifier filter to retrieve transactions associated with a specific purse. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransactionPaginationResponse](../../doc/models/get-transaction-pagination-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetTransactionPaginationResponse> result = await transactionsApi.GetTransactionPaginationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransactionPaginationResponseErrorException)
    {
       // TODO: Handle GetTransactionPaginationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransactionPaginationResponseErrorException`](../../doc/models/get-transaction-pagination-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransactionPaginationResponseErrorException`](../../doc/models/get-transaction-pagination-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransactionPaginationResponseErrorException`](../../doc/models/get-transaction-pagination-response-error-exception.md) |


# Get Transactions

Retrieves a list of transactions for the specified account, with optional filters for date range, transaction type, status, and purse. Supports inclusion of all authorizations. Returns transaction details and metadata.

```csharp
GetTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null,
    int? offset = null,
    int? limit = null,
    string transactionType = null,
    string transactionStatus = null,
    string purseIdentifier = null,
    bool? includeAllAuthorizations = false)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier (UID or GUID) of the account whose transactions are being retrieved. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for filtering transactions, in ISO 8601 format (yyyy-MM-dd). Optional. |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for filtering transactions, in ISO 8601 format (yyyy-MM-dd). Optional. |
| `offset` | `int?` | Query, Optional | The zero-based index of the first transaction to return. Used for pagination. Optional. |
| `limit` | `int?` | Query, Optional | The maximum number of transactions to return in the response. Optional. |
| `transactionType` | `string` | Query, Optional | The type of transaction to filter by (e.g., \"purchase\", \"deposit\"). Optional. |
| `transactionStatus` | `string` | Query, Optional | The status of the transaction to filter by (e.g., \"posted\", \"refund\"). Optional. |
| `purseIdentifier` | `string` | Query, Optional | The unique identifier of the purse to filter transactions. Optional. |
| `includeAllAuthorizations` | `bool?` | Query, Optional | If true, includes all authorization transactions in the response. Optional.<br><br>**Default**: `false` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransactionsResponse](../../doc/models/get-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
bool? includeAllAuthorizations = false;
try
{
    ApiResponse<GetTransactionsResponse> result = await transactionsApi.GetTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        null,
        null,
        null,
        null,
        null,
        null,
        null,
        includeAllAuthorizations
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransactionsResponseErrorException)
    {
       // TODO: Handle GetTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransactionsResponseErrorException`](../../doc/models/get-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransactionsResponseErrorException`](../../doc/models/get-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransactionsResponseErrorException`](../../doc/models/get-transactions-response-error-exception.md) |


# Get Interest Earned

Retrieves the total interest earned for a specified purse within a given date range.

```csharp
GetInterestEarnedAsync(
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
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier (UID or GUID) of the account. |
| `purseIdentifier` | `string` | Template, Required | The unique identifier of the purse for which interest is being calculated. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for the interest calculation |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for the interest calculation |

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
    ApiResponse<GetInterestEarnedResponse> result = await transactionsApi.GetInterestEarnedAsync(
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


# Get Direct Deposits

Retrieves a list of direct deposit transactions for the specified account, optionally filtered by date range.

```csharp
GetDirectDepositsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account whose direct deposits are being retrieved. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for filtering direct deposits. |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for filtering direct deposits. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetDirectDepositsResponse](../../doc/models/get-direct-deposits-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetDirectDepositsResponse> result = await transactionsApi.GetDirectDepositsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetDirectDepositsResponseErrorException)
    {
       // TODO: Handle GetDirectDepositsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetDirectDepositsResponseErrorException`](../../doc/models/get-direct-deposits-response-error-exception.md) |
| 500 | Internal Server Error | [`GetDirectDepositsResponseErrorException`](../../doc/models/get-direct-deposits-response-error-exception.md) |
| 503 | Service Unavailable | [`GetDirectDepositsResponseErrorException`](../../doc/models/get-direct-deposits-response-error-exception.md) |


# Get Direct Depositor

Retrieves information about the direct deposit depositor for the specified account.

```csharp
GetDirectDepositorAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account whose direct depositor information is being retrieved. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetDirectDepositorResponse](../../doc/models/get-direct-depositor-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetDirectDepositorResponse> result = await transactionsApi.GetDirectDepositorAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetDirectDepositorResponseErrorException)
    {
       // TODO: Handle GetDirectDepositorResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetDirectDepositorResponseErrorException`](../../doc/models/get-direct-depositor-response-error-exception.md) |
| 500 | Internal Server Error | [`GetDirectDepositorResponseErrorException`](../../doc/models/get-direct-depositor-response-error-exception.md) |
| 503 | Service Unavailable | [`GetDirectDepositorResponseErrorException`](../../doc/models/get-direct-depositor-response-error-exception.md) |


# Get Cash Back Rewards Transactions

Retrieves a list of cash back reward transactions for the specified account, with optional filters for date range and purchase inclusion.

```csharp
GetCashBackRewardsTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null,
    int? offset = null,
    int? limit = null,
    bool? includePurchase = false)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account whose cash back reward transactions are being retrieved. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for filtering cash back rewards. |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for filtering cash back rewards. |
| `offset` | `int?` | Query, Optional | The zero-based index of the first transaction to return. Used for pagination. |
| `limit` | `int?` | Query, Optional | The maximum number of transactions to return in the response. |
| `includePurchase` | `bool?` | Query, Optional | If true, includes purchase transactions in the response.<br><br>**Default**: `false` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCashBackRewardTransactionsResponse](../../doc/models/get-cash-back-reward-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
bool? includePurchase = false;
try
{
    ApiResponse<GetCashBackRewardTransactionsResponse> result = await transactionsApi.GetCashBackRewardsTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        null,
        null,
        null,
        null,
        includePurchase
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCashBackRewardTransactionsResponseErrorException)
    {
       // TODO: Handle GetCashBackRewardTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCashBackRewardTransactionsResponseErrorException`](../../doc/models/get-cash-back-reward-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCashBackRewardTransactionsResponseErrorException`](../../doc/models/get-cash-back-reward-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCashBackRewardTransactionsResponseErrorException`](../../doc/models/get-cash-back-reward-transactions-response-error-exception.md) |


# Get Related Transactions

Retrieves transactions related to a specific transaction identifier for the specified account.

```csharp
GetRelatedTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transactionIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account involved in this transaction. |
| `transactionIdentifier` | `string` | Query, Optional | The unique identifier of the transaction for which related transactions are being retrieved. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetRelatedTransactionsResponse](../../doc/models/get-related-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetRelatedTransactionsResponse> result = await transactionsApi.GetRelatedTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetRelatedTransactionsResponseErrorException)
    {
       // TODO: Handle GetRelatedTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetRelatedTransactionsResponseErrorException`](../../doc/models/get-related-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetRelatedTransactionsResponseErrorException`](../../doc/models/get-related-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetRelatedTransactionsResponseErrorException`](../../doc/models/get-related-transactions-response-error-exception.md) |


# Get Overdraft Fee Auth Transactions

Retrieves a list of overdraft fee authorization transactions for the specified account within a given date range.

```csharp
GetOverdraftFeeAuthTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account involved in this transaction. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for filtering overdraft fee authorizations. |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for filtering overdraft fee authorizations. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetOverdraftTransactionsResponse](../../doc/models/get-overdraft-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetOverdraftTransactionsResponse> result = await transactionsApi.GetOverdraftFeeAuthTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetOverdraftTransactionsResponseErrorException)
    {
       // TODO: Handle GetOverdraftTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |


# Get Overdraft Transactions

Retrieves a list of overdraft transactions for the specified account within a given date range.

```csharp
GetOverdraftTransactionsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique Identifier for the account involved in this transaction. |
| `startDate` | `string` | Query, Optional | The start date (inclusive) for filtering overdraft transactions. |
| `endDate` | `string` | Query, Optional | The end date (inclusive) for filtering overdraft transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetOverdraftTransactionsResponse](../../doc/models/get-overdraft-transactions-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetOverdraftTransactionsResponse> result = await transactionsApi.GetOverdraftTransactionsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetOverdraftTransactionsResponseErrorException)
    {
       // TODO: Handle GetOverdraftTransactionsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |
| 500 | Internal Server Error | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |
| 503 | Service Unavailable | [`GetOverdraftTransactionsResponseErrorException`](../../doc/models/get-overdraft-transactions-response-error-exception.md) |

