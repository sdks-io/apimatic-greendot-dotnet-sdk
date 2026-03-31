# Notification

```csharp
NotificationApi notificationApi = client.NotificationApi;
```

## Class Name

`NotificationApi`

## Methods

* [Create Notification Enrollment](../../doc/controllers/notification.md#create-notification-enrollment)
* [Get Notification Enrollment](../../doc/controllers/notification.md#get-notification-enrollment)
* [Get Inbox Messages](../../doc/controllers/notification.md#get-inbox-messages)
* [Mark Message as Read](../../doc/controllers/notification.md#mark-message-as-read)
* [Get Inbox Message Count](../../doc/controllers/notification.md#get-inbox-message-count)


# Create Notification Enrollment

Creates a notification enrollment for an account, enabling notification delivery based on user preferences. Requires account identifier, program code, and enrollment details. Returns enrollment status and details.

```csharp
CreateNotificationEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateNotificationEnrollmentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context for which the notification enrollment is created. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account to enroll for notifications. |
| `body` | [`CreateNotificationEnrollmentRequest`](../../doc/models/create-notification-enrollment-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateNotificationEnrollmentRequest object containing enrollment details, such as notification preferences and contact information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateNotificationEnrollmentResponse](../../doc/models/create-notification-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateNotificationEnrollmentResponse> result = await notificationApi.CreateNotificationEnrollmentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateNotificationEnrollmentResponseErrorException)
    {
       // TODO: Handle CreateNotificationEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateNotificationEnrollmentResponseErrorException`](../../doc/models/create-notification-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateNotificationEnrollmentResponseErrorException`](../../doc/models/create-notification-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateNotificationEnrollmentResponseErrorException`](../../doc/models/create-notification-enrollment-response-error-exception.md) |


# Get Notification Enrollment

Retrieves the notification enrollment details for an account, including notification preferences and contact information. Requires account identifier and program code. Returns enrollment details and status.

```csharp
GetNotificationEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context for which the notification enrollment is retrieved. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose notification enrollment is being retrieved. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetNotificationEnrollmentResponse](../../doc/models/get-notification-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetNotificationEnrollmentResponse> result = await notificationApi.GetNotificationEnrollmentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetNotificationEnrollmentResponseErrorException)
    {
       // TODO: Handle GetNotificationEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetNotificationEnrollmentResponseErrorException`](../../doc/models/get-notification-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetNotificationEnrollmentResponseErrorException`](../../doc/models/get-notification-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetNotificationEnrollmentResponseErrorException`](../../doc/models/get-notification-enrollment-response-error-exception.md) |


# Get Inbox Messages

Get Inbox Message

```csharp
GetInboxMessagesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int? categoryKey = null,
    string keyWords = null,
    int? offset = null,
    int? limit = null,
    string sccAccountIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context for which the inbox messages are retrieved. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose inbox messages are being retrieved. |
| `categoryKey` | `int?` | Query, Optional | Optional. The category key to filter messages by category. Valid values: 0-18. |
| `keyWords` | `string` | Query, Optional | Optional. Keywords to filter messages by content. |
| `offset` | `int?` | Query, Optional | Optional. The paging offset for message retrieval. Default is 0. |
| `limit` | `int?` | Query, Optional | Optional. The maximum number of messages to return. Default is 50. |
| `sccAccountIdentifier` | `string` | Query, Optional | Optional. The unique identifier of the SCC account for cross-account message retrieval. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetInboxMessageResponse](../../doc/models/get-inbox-message-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetInboxMessageResponse> result = await notificationApi.GetInboxMessagesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetInboxMessageResponseErrorException)
    {
       // TODO: Handle GetInboxMessageResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetInboxMessageResponseErrorException`](../../doc/models/get-inbox-message-response-error-exception.md) |
| 500 | Internal Server Error | [`GetInboxMessageResponseErrorException`](../../doc/models/get-inbox-message-response-error-exception.md) |
| 503 | Service Unavailable | [`GetInboxMessageResponseErrorException`](../../doc/models/get-inbox-message-response-error-exception.md) |


# Mark Message as Read

Updates the status of an inbox message to 'read' for an account. Requires account identifier, program code, and message details. Returns the status and details of the update operation.

```csharp
MarkMessageAsReadAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.MarkMessageAsReadRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context for which the message status is updated. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose message status is being updated. |
| `body` | [`MarkMessageAsReadRequest`](../../doc/models/mark-message-as-read-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.MarkMessageAsReadRequest object containing message identifiers and update details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MarkMessageAsReadResponse](../../doc/models/mark-message-as-read-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<MarkMessageAsReadResponse> result = await notificationApi.MarkMessageAsReadAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is MarkMessageAsReadResponseErrorException)
    {
       // TODO: Handle MarkMessageAsReadResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`MarkMessageAsReadResponseErrorException`](../../doc/models/mark-message-as-read-response-error-exception.md) |
| 500 | Internal Server Error | [`MarkMessageAsReadResponseErrorException`](../../doc/models/mark-message-as-read-response-error-exception.md) |
| 503 | Service Unavailable | [`MarkMessageAsReadResponseErrorException`](../../doc/models/mark-message-as-read-response-error-exception.md) |


# Get Inbox Message Count

Get Inbox Message Count

```csharp
GetInboxMessageCountAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int? status = null,
    string sccAccountIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context for which the message count is retrieved. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account whose message count is being retrieved. |
| `status` | `int?` | Query, Optional | Optional. The status to filter messages by (e.g., unread, read). Valid values are defined in the message status enumeration. |
| `sccAccountIdentifier` | `string` | Query, Optional | Optional. The unique identifier of the SCC account for cross-account message count retrieval. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetInboxMessageCountResponse](../../doc/models/get-inbox-message-count-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetInboxMessageCountResponse> result = await notificationApi.GetInboxMessageCountAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetInboxMessageCountResponseErrorException)
    {
       // TODO: Handle GetInboxMessageCountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetInboxMessageCountResponseErrorException`](../../doc/models/get-inbox-message-count-response-error-exception.md) |
| 500 | Internal Server Error | [`GetInboxMessageCountResponseErrorException`](../../doc/models/get-inbox-message-count-response-error-exception.md) |
| 503 | Service Unavailable | [`GetInboxMessageCountResponseErrorException`](../../doc/models/get-inbox-message-count-response-error-exception.md) |

