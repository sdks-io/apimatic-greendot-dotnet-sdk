# Transaction Event

```csharp
TransactionEventApi transactionEventApi = client.TransactionEventApi;
```

## Class Name

`TransactionEventApi`


# Create One Pay Transaction Event

Create One Pay Transaction Event

```csharp
CreateOnePayTransactionEventAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.OnePayTransactionEventRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account whose payment instrument is being retrieved. |
| `body` | [`OnePayTransactionEventRequest`](../../doc/models/one-pay-transaction-event-request.md) | Body, Optional | The request body containing details of the One Pay Transaction Event to be added. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.OnePayTransactionEventResponse](../../doc/models/one-pay-transaction-event-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<OnePayTransactionEventResponse> result = await transactionEventApi.CreateOnePayTransactionEventAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is OnePayTransactionEventResponseErrorException)
    {
       // TODO: Handle OnePayTransactionEventResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`OnePayTransactionEventResponseErrorException`](../../doc/models/one-pay-transaction-event-response-error-exception.md) |
| 500 | Internal Server Error | [`OnePayTransactionEventResponseErrorException`](../../doc/models/one-pay-transaction-event-response-error-exception.md) |
| 503 | Service Unavailable | [`OnePayTransactionEventResponseErrorException`](../../doc/models/one-pay-transaction-event-response-error-exception.md) |

