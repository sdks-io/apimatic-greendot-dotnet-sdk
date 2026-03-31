# Guest Verification

```csharp
GuestVerificationApi guestVerificationApi = client.GuestVerificationApi;
```

## Class Name

`GuestVerificationApi`


# Create Guest Verification

Creates a new payee (guest verification) using encrypted data.

```csharp
CreateGuestVerificationAsync(
    string programCode,
    string xGdRequestId,
    Models.CreateGuestVerificationEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the guest verification context. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `body` | [`CreateGuestVerificationEncryptedRequest`](../../doc/models/create-guest-verification-encrypted-request.md) | Body, Optional | The encrypted request payload containing guest verification details. See Gd.Bos.DataTransfer.Request.CreateGuestVerificationEncryptedRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateGuestVerificationResponse](../../doc/models/create-guest-verification-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreateGuestVerificationResponse> result = await guestVerificationApi.CreateGuestVerificationAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateGuestVerificationResponseErrorException)
    {
       // TODO: Handle CreateGuestVerificationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateGuestVerificationResponseErrorException`](../../doc/models/create-guest-verification-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateGuestVerificationResponseErrorException`](../../doc/models/create-guest-verification-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateGuestVerificationResponseErrorException`](../../doc/models/create-guest-verification-response-error-exception.md) |

