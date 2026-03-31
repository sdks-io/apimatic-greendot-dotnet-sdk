# Kyc

```csharp
KycApi kycApi = client.KycApi;
```

## Class Name

`KycApi`

## Methods

* [Create Kyc 1](../../doc/controllers/kyc.md#create-kyc-1)
* [Create IDV Validation](../../doc/controllers/kyc.md#create-idv-validation)
* [Create Kyc 2](../../doc/controllers/kyc.md#create-kyc-2)
* [Create OOW](../../doc/controllers/kyc.md#create-oow)
* [Create Scan Capture Validation](../../doc/controllers/kyc.md#create-scan-capture-validation)
* [IDV Uuid Validation](../../doc/controllers/kyc.md#idv-uuid-validation)
* [Generate Doc V Document Request](../../doc/controllers/kyc.md#generate-doc-v-document-request)


# Create Kyc 1

Creates a KYC1 gate request for a user, submitting SSN suffix for verification. Returns pending KYC gate and status.

```csharp
CreateKyc1Async(
    string xGdRequestId,
    string userIdentifier,
    string programCode,
    Models.CreateKyc1Request body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose KYC1 request is being created. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `body` | [`CreateKyc1Request`](../../doc/models/create-kyc-1-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateKyc1Request object containing user information and SSN suffix. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateKyc1Response](../../doc/models/create-kyc-1-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string userIdentifier = "userIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<CreateKyc1Response> result = await kycApi.CreateKyc1Async(
        xGdRequestId,
        userIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateKyc1ResponseErrorException)
    {
       // TODO: Handle CreateKyc1ResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |


# Create IDV Validation

Submits identification verification information for a user. Supports account upgrade flow and sends PN webhook if cure is none.

```csharp
CreateIdvValidationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    Models.CreateIdvRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose identity is being verified. |
| `body` | [`CreateIdvRequest`](../../doc/models/create-idv-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateIDVRequest object containing identity verification details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateIdvResponse](../../doc/models/create-idv-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<CreateIdvResponse> result = await kycApi.CreateIdvValidationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateIdvResponseErrorException)
    {
       // TODO: Handle CreateIdvResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |


# Create Kyc 2

Creates a KYC2 gate request for a user, submitting SSN for verification. Returns pending KYC gate, status, and attempts remaining.

```csharp
CreateKyc2Async(
    string xGdRequestId,
    string userIdentifier,
    string programCode,
    Models.CreateKyc2Request body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose KYC2 request is being created. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `body` | [`CreateKyc2Request`](../../doc/models/create-kyc-2-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateKyc2Request object containing user information and SSN. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateKyc2Response](../../doc/models/create-kyc-2-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string userIdentifier = "userIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<CreateKyc2Response> result = await kycApi.CreateKyc2Async(
        xGdRequestId,
        userIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateKyc2ResponseErrorException)
    {
       // TODO: Handle CreateKyc2ResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateKyc2ResponseErrorException`](../../doc/models/create-kyc-2-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateKyc2ResponseErrorException`](../../doc/models/create-kyc-2-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateKyc2ResponseErrorException`](../../doc/models/create-kyc-2-response-error-exception.md) |


# Create OOW

Submits out-of-wallet (OOW) answers for KYC verification. Returns pending KYC gate and status.

```csharp
CreateOowAsync(
    string xGdRequestId,
    string programCode,
    string userIdentifier,
    Models.CreateOowRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose OOW request is being created. |
| `body` | [`CreateOowRequest`](../../doc/models/create-oow-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateOOWRequest object containing OOW answer selections. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateKyc1Response](../../doc/models/create-kyc-1-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<CreateKyc1Response> result = await kycApi.CreateOowAsync(
        xGdRequestId,
        programCode,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateKyc1ResponseErrorException)
    {
       // TODO: Handle CreateKyc1ResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateKyc1ResponseErrorException`](../../doc/models/create-kyc-1-response-error-exception.md) |


# Create Scan Capture Validation

Submits Matricula Consular ID images for verification. Returns onboarding ID and verification status.

```csharp
CreateScanCaptureValidationAsync(
    string xGdRequestId,
    string programCode,
    Models.CreateScanCaptureRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `body` | [`CreateScanCaptureRequest`](../../doc/models/create-scan-capture-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateScanCaptureRequest object containing ID images and product code. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateScanCaptureResponse](../../doc/models/create-scan-capture-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<CreateScanCaptureResponse> result = await kycApi.CreateScanCaptureValidationAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateScanCaptureResponseErrorException)
    {
       // TODO: Handle CreateScanCaptureResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateScanCaptureResponseErrorException`](../../doc/models/create-scan-capture-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateScanCaptureResponseErrorException`](../../doc/models/create-scan-capture-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateScanCaptureResponseErrorException`](../../doc/models/create-scan-capture-response-error-exception.md) |


# IDV Uuid Validation

Validates user’s identification documents uploaded via Doc V SDK. Returns KYC state data.

```csharp
IdvUuidValidationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    Models.IdvSocureRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose documents are being validated. |
| `body` | [`IdvSocureRequest`](../../doc/models/idv-socure-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.IDVSocureRequest object containing document UUID and transaction token. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateIdvResponse](../../doc/models/create-idv-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<CreateIdvResponse> result = await kycApi.IdvUuidValidationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateIdvResponseErrorException)
    {
       // TODO: Handle CreateIdvResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateIdvResponseErrorException`](../../doc/models/create-idv-response-error-exception.md) |


# Generate Doc V Document Request

Returns a DocVTransaction Token for Socure DocV SDK initialization and an optional upload URL for user identity documents.

```csharp
GenerateDocVDocumentRequestAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier (GUID) for tracking and idempotency. Required in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The unique code identifying the partner program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user for whom the document request is generated. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GenerateDocumentResponse](../../doc/models/generate-document-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GenerateDocumentResponse> result = await kycApi.GenerateDocVDocumentRequestAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GenerateDocumentResponseErrorException)
    {
       // TODO: Handle GenerateDocumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GenerateDocumentResponseErrorException`](../../doc/models/generate-document-response-error-exception.md) |
| 500 | Internal Server Error | [`GenerateDocumentResponseErrorException`](../../doc/models/generate-document-response-error-exception.md) |
| 503 | Service Unavailable | [`GenerateDocumentResponseErrorException`](../../doc/models/generate-document-response-error-exception.md) |

