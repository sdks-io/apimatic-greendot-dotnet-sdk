# Event

```csharp
EventApi eventApi = client.EventApi;
```

## Class Name

`EventApi`

## Methods

* [Test Event Web Hook Set Config](../../doc/controllers/event.md#test-event-web-hook-set-config)
* [Test Event Web Hook Rcv](../../doc/controllers/event.md#test-event-web-hook-rcv)
* [Test Event Web Hook](../../doc/controllers/event.md#test-event-web-hook)


# Test Event Web Hook Set Config

Sets the minimum and maximum delay, HTTP status code, response body, and content type for the test event webhook loopback endpoint.

```csharp
TestEventWebHookSetConfigAsync(
    string xGdRequestId,
    string programCode,
    Models.TestEventWebHookSetConfigRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code from the route parameter. |
| `body` | [`TestEventWebHookSetConfigRequest`](../../doc/models/test-event-web-hook-set-config-request.md) | Body, Optional | The configuration request body containing delay and response settings. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResponseBase](../../doc/models/response-base.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<ResponseBase> result = await eventApi.TestEventWebHookSetConfigAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseBaseErrorException)
    {
       // TODO: Handle ResponseBaseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 500 | Internal Server Error | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |
| 503 | Service Unavailable | [`ResponseBaseErrorException`](../../doc/models/response-base-error-exception.md) |


# Test Event Web Hook Rcv

Receives a webhook event payload, validates its JSON schema and signature, simulates a configurable delay, and can return custom HTTP responses for testing webhook integrations.This endpoint is intended for use in integration and end-to-end testing scenarios where webhook consumers need to validate their handling of event payloads, delays, and custom responses.<br> The endpoint performs the following: <br>· Validates the incoming JSON payload against the expected schema for <c>EventWebHookPocRequest</c>.<br>· Validates the x-gd-signature header if present, using the program-specific signing key.<br>· Simulates a configurable delay if set via the configuration endpoint.<br>· Returns a custom HTTP response if configured, otherwise returns a standard response with event identifiers.<br>

```csharp
TestEventWebHookRcvAsync(
    string xGdRequestId,
    string programCode,
    string xGdSignature = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. Used for request tracking and logging. |
| `programCode` | `string` | Template, Required | The program code from the route parameter. Used to determine the correct signing key for signature validation. |
| `xGdSignature` | `string` | Header, Optional | The x-gd-signature header value. Used to validate the authenticity of the webhook payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EventWebHookPocResponse](../../doc/models/event-web-hook-poc-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<EventWebHookPocResponse> result = await eventApi.TestEventWebHookRcvAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EventWebHookPocResponseErrorException)
    {
       // TODO: Handle EventWebHookPocResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |
| 500 | Internal Server Error | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |
| 503 | Service Unavailable | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |


# Test Event Web Hook

·Receives an event webhook request, processes the event and account data, and posts the data back to the specified URL.<br>·This endpoint is intended for testing webhook integrations, simulating event delivery, and validating downstream system behavior.<br>·It supports custom postback headers and provides detailed diagnostic information in the response.<br>

```csharp
TestEventWebHookAsync(
    string xGdRequestId,
    string programCode,
    Models.EventWebHookPocRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId HTTP header.<br>Used for tracking and correlating requests across distributed systems. |
| `programCode` | `string` | Template, Required | The program code extracted from the route parameter.<br>Identifies the specific program context for which the webhook event is being processed. |
| `body` | [`EventWebHookPocRequest`](../../doc/models/event-web-hook-poc-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.POC.EventWebHookPocRequest object containing the event webhook POC request body.<br>This includes event and account information, postback URL, and any custom headers to be included in the postback. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EventWebHookPocResponse](../../doc/models/event-web-hook-poc-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<EventWebHookPocResponse> result = await eventApi.TestEventWebHookAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EventWebHookPocResponseErrorException)
    {
       // TODO: Handle EventWebHookPocResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |
| 500 | Internal Server Error | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |
| 503 | Service Unavailable | [`EventWebHookPocResponseErrorException`](../../doc/models/event-web-hook-poc-response-error-exception.md) |

