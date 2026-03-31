# Dispute Automation

```csharp
DisputeAutomationApi disputeAutomationApi = client.DisputeAutomationApi;
```

## Class Name

`DisputeAutomationApi`

## Methods

* [Get Tokenized Url](../../doc/controllers/dispute-automation.md#get-tokenized-url)
* [OAuth Token](../../doc/controllers/dispute-automation.md#oauth-token)


# Get Tokenized Url

Generates a tokenized URL for dispute workflows, allowing secure access to dispute resolution pages for the specified account.

```csharp
GetTokenizedUrlAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string xGdClientIp = null,
    Models.GetTokenizedUrlRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the dispute. |
| `xGdClientIp` | `string` | Header, Optional | The IP address of the client making the request. |
| `body` | [`GetTokenizedUrlRequest`](../../doc/models/get-tokenized-url-request.md) | Body, Optional | The request payload containing dispute URL generation details.<br><br>- <b>CaseType</b>: The type of dispute case.<br><br>- <b>AccessToken</b>: The access token for authentication.<br><br>- <b>QfdChannel</b>: The channel for dispute processing. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTokenizedUrlResponse](../../doc/models/get-tokenized-url-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetTokenizedUrlResponse> result = await disputeAutomationApi.GetTokenizedUrlAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTokenizedUrlResponseErrorException)
    {
       // TODO: Handle GetTokenizedUrlResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTokenizedUrlResponseErrorException`](../../doc/models/get-tokenized-url-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTokenizedUrlResponseErrorException`](../../doc/models/get-tokenized-url-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTokenizedUrlResponseErrorException`](../../doc/models/get-tokenized-url-response-error-exception.md) |


# OAuth Token

Creates an OAuth token for dispute workflows, enabling secure authentication for dispute resolution operations.

```csharp
OauthTokenAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the dispute. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateDisputeTokenResponse](../../doc/models/create-dispute-token-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateDisputeTokenResponse> result = await disputeAutomationApi.OauthTokenAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateDisputeTokenResponseErrorException)
    {
       // TODO: Handle CreateDisputeTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateDisputeTokenResponseErrorException`](../../doc/models/create-dispute-token-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateDisputeTokenResponseErrorException`](../../doc/models/create-dispute-token-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateDisputeTokenResponseErrorException`](../../doc/models/create-dispute-token-response-error-exception.md) |

