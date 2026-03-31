# Contact Verification

```csharp
ContactVerificationApi contactVerificationApi = client.ContactVerificationApi;
```

## Class Name

`ContactVerificationApi`

## Methods

* [Generate Verifications](../../doc/controllers/contact-verification.md#generate-verifications)
* [Check Verifications](../../doc/controllers/contact-verification.md#check-verifications)
* [Address Verifications](../../doc/controllers/contact-verification.md#address-verifications)
* [Get Contact Verification Status](../../doc/controllers/contact-verification.md#get-contact-verification-status)


# Generate Verifications

Generates contact verifications for a given program and request. Returns the generated contact verification identifier.

```csharp
GenerateVerificationsAsync(
    string xGdRequestId,
    string programCode,
    Models.GenerateVerificationsRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The code of the program for which verifications are generated. |
| `body` | [`GenerateVerificationsRequest`](../../doc/models/generate-verifications-request.md) | Body, Optional | The request payload containing contact verification details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GenerateVerificationsResponse](../../doc/models/generate-verifications-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GenerateVerificationsResponse> result = await contactVerificationApi.GenerateVerificationsAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GenerateVerificationsResponseErrorException)
    {
       // TODO: Handle GenerateVerificationsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GenerateVerificationsResponseErrorException`](../../doc/models/generate-verifications-response-error-exception.md) |
| 500 | Internal Server Error | [`GenerateVerificationsResponseErrorException`](../../doc/models/generate-verifications-response-error-exception.md) |
| 503 | Service Unavailable | [`GenerateVerificationsResponseErrorException`](../../doc/models/generate-verifications-response-error-exception.md) |


# Check Verifications

Checks the contact verifications for a given program and contact verification identifier. Returns the result of the verification check.

```csharp
CheckVerificationsAsync(
    string xGdRequestId,
    string programCode,
    string contactVerificationIdentifier,
    Models.CheckVerificationsRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The code of the program for which verifications are checked. |
| `contactVerificationIdentifier` | `string` | Template, Required | The identifier of the contact verification to check. |
| `body` | [`CheckVerificationsRequest`](../../doc/models/check-verifications-request.md) | Body, Optional | The request payload containing verification code and details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CheckVerificationsResponse](../../doc/models/check-verifications-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string contactVerificationIdentifier = "contactVerificationIdentifier8";
try
{
    ApiResponse<CheckVerificationsResponse> result = await contactVerificationApi.CheckVerificationsAsync(
        xGdRequestId,
        programCode,
        contactVerificationIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CheckVerificationsResponseErrorException)
    {
       // TODO: Handle CheckVerificationsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CheckVerificationsResponseErrorException`](../../doc/models/check-verifications-response-error-exception.md) |
| 500 | Internal Server Error | [`CheckVerificationsResponseErrorException`](../../doc/models/check-verifications-response-error-exception.md) |
| 503 | Service Unavailable | [`CheckVerificationsResponseErrorException`](../../doc/models/check-verifications-response-error-exception.md) |


# Address Verifications

Validates the provided address for a given program and returns a list of suggested addresses and address validity indicators. This endpoint may be called to mitigate returned mail issues.

```csharp
AddressVerificationsAsync(
    string xGdRequestId,
    string programCode,
    Models.AddressVerificationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The code of the program for which address verification is performed. |
| `body` | [`AddressVerificationRequest`](../../doc/models/address-verification-request.md) | Body, Optional | The request payload containing address details to be verified. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddressVerificationResponse](../../doc/models/address-verification-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<AddressVerificationResponse> result = await contactVerificationApi.AddressVerificationsAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddressVerificationResponseErrorException)
    {
       // TODO: Handle AddressVerificationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddressVerificationResponseErrorException`](../../doc/models/address-verification-response-error-exception.md) |
| 500 | Internal Server Error | [`AddressVerificationResponseErrorException`](../../doc/models/address-verification-response-error-exception.md) |
| 503 | Service Unavailable | [`AddressVerificationResponseErrorException`](../../doc/models/address-verification-response-error-exception.md) |


# Get Contact Verification Status

Retrieves the contact verification status for a given session identifier and program.

```csharp
GetContactVerificationStatusAsync(
    string xGdRequestId,
    string programCode,
    string sessionIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the request header. |
| `programCode` | `string` | Template, Required | The code of the program for which the contact verification status is retrieved. |
| `sessionIdentifier` | `string` | Template, Required | The identifier of the contact verification session to retrieve the status for. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetContactVerificationStatusResponse](../../doc/models/get-contact-verification-status-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string sessionIdentifier = "sessionIdentifier0";
try
{
    ApiResponse<GetContactVerificationStatusResponse> result = await contactVerificationApi.GetContactVerificationStatusAsync(
        xGdRequestId,
        programCode,
        sessionIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetContactVerificationStatusResponseErrorException)
    {
       // TODO: Handle GetContactVerificationStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetContactVerificationStatusResponseErrorException`](../../doc/models/get-contact-verification-status-response-error-exception.md) |
| 500 | Internal Server Error | [`GetContactVerificationStatusResponseErrorException`](../../doc/models/get-contact-verification-status-response-error-exception.md) |
| 503 | Service Unavailable | [`GetContactVerificationStatusResponseErrorException`](../../doc/models/get-contact-verification-status-response-error-exception.md) |

