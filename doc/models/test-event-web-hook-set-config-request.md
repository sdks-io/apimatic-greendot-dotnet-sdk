
# Test Event Web Hook Set Config Request

Represents a request to configure the test event webhook behavior for integration testing.
Allows simulation of webhook response delays, HTTP status codes, and custom response bodies/content types.
Used to test webhook consumers by controlling the timing and content of webhook responses.

## Structure

`TestEventWebHookSetConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Minimum` | `int?` | Optional | Gets or sets the minimum amount of time (in milliseconds) to delay the webhook response.<br>A value of 0 means no delay will be applied. |
| `Maximum` | `int?` | Optional | Gets or sets the maximum amount of time (in milliseconds) to delay the webhook response.<br>A value of 0 means no delay will be applied. |
| `ResponseHttpStatusCode` | [`ResponseHttpStatusCode?`](../../doc/models/response-http-status-code.md) | Optional | Gets or sets the HTTP status code to be returned in the simulated webhook response.<br>If not provided, the default status code will be used. |
| `ResponseBody` | `string` | Optional | Gets or sets the HTTP response body to be returned when Gd.Bos.DataTransfer.Request.TestEventWebHookSetConfigRequest.ResponseHttpStatusCode is provided.<br>If null or empty, the response will not include a body. |
| `ResponseContentType` | `string` | Optional | Gets or sets the content type to return with the Gd.Bos.DataTransfer.Request.TestEventWebHookSetConfigRequest.ResponseHttpStatusCode.<br>If null or empty, defaults to "application/json" or as determined by the server. |

## Example (as JSON)

```json
{
  "minimum": 210,
  "maximum": 50,
  "responseHttpStatusCode": 302,
  "responseBody": "responseBody8",
  "responseContentType": "responseContentType4"
}
```

