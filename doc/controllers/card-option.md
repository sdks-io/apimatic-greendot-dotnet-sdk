# Card Option

```csharp
CardOptionApi cardOptionApi = client.CardOptionApi;
```

## Class Name

`CardOptionApi`


# Get Replacement Cards

Retrieves all available card replacement options for the specified account and program. Use this endpoint to determine which card types or options can be issued as replacements for a given account.

```csharp
GetReplacementCardsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve card options. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetReplacementCardResponse](../../doc/models/get-replacement-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetReplacementCardResponse> result = await cardOptionApi.GetReplacementCardsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetReplacementCardResponseErrorException)
    {
       // TODO: Handle GetReplacementCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetReplacementCardResponseErrorException`](../../doc/models/get-replacement-card-response-error-exception.md) |
| 500 | Internal Server Error | [`GetReplacementCardResponseErrorException`](../../doc/models/get-replacement-card-response-error-exception.md) |
| 503 | Service Unavailable | [`GetReplacementCardResponseErrorException`](../../doc/models/get-replacement-card-response-error-exception.md) |

