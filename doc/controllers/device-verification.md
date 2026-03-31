# Device Verification

```csharp
DeviceVerificationApi deviceVerificationApi = client.DeviceVerificationApi;
```

## Class Name

`DeviceVerificationApi`

## Methods

* [Verify Device](../../doc/controllers/device-verification.md#verify-device)
* [Update Device](../../doc/controllers/device-verification.md#update-device)


# Verify Device

Verifies a device for a user account using device fingerprint, event type, and other metadata.

```csharp
VerifyDeviceAsync(
    string xGdRequestId,
    string programCode,
    Models.DeviceVerificationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`DeviceVerificationRequest`](../../doc/models/device-verification-request.md) | Body, Optional | The request payload containing device verification details.<br><br>- <b>EventType</b>: The type of device verification event.<br><br>- <b>BlackBox</b>: The device fingerprint or black box data.<br><br>- <b>EndUserIpAddress</b>: The IP address of the end user.<br><br>- <b>AccountIdentifier</b>: The account identifier (optional).<br><br>- <b>UserIdentifier</b>: The user identifier (optional).<br><br>- <b>TransferIdentifier</b>: The transfer identifier (optional).<br><br>- <b>DeviceSessionToken</b>: The device session token (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeviceVerificationResponse](../../doc/models/device-verification-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<DeviceVerificationResponse> result = await deviceVerificationApi.VerifyDeviceAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeviceVerificationResponseErrorException)
    {
       // TODO: Handle DeviceVerificationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeviceVerificationResponseErrorException`](../../doc/models/device-verification-response-error-exception.md) |
| 500 | Internal Server Error | [`DeviceVerificationResponseErrorException`](../../doc/models/device-verification-response-error-exception.md) |
| 503 | Service Unavailable | [`DeviceVerificationResponseErrorException`](../../doc/models/device-verification-response-error-exception.md) |


# Update Device

Updates the device verification status for a user account.

```csharp
UpdateDeviceAsync(
    string xGdRequestId,
    string programCode,
    Models.UpdateVerificationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`UpdateVerificationRequest`](../../doc/models/update-verification-request.md) | Body, Optional | The request payload containing update details.<br><br>- <b>DeviceVerificationRequestKey</b>: The key for the device verification request.<br><br>- <b>EventType</b>: The type of device verification event.<br><br>- <b>AccountIdentifier</b>: The account identifier (optional).<br><br>- <b>UserIdentifier</b>: The user identifier (optional).<br><br>- <b>TransferIdentifier</b>: The transfer identifier (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateVerificationResponse](../../doc/models/update-verification-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateVerificationResponse> result = await deviceVerificationApi.UpdateDeviceAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateVerificationResponseErrorException)
    {
       // TODO: Handle UpdateVerificationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateVerificationResponseErrorException`](../../doc/models/update-verification-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateVerificationResponseErrorException`](../../doc/models/update-verification-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateVerificationResponseErrorException`](../../doc/models/update-verification-response-error-exception.md) |

