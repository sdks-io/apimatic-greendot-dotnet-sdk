# Transfers

```csharp
TransfersApi transfersApi = client.TransfersApi;
```

## Class Name

`TransfersApi`

## Methods

* [Create ACH Transfer](../../doc/controllers/transfers.md#create-ach-transfer)
* [Get ACH Delivery Date](../../doc/controllers/transfers.md#get-ach-delivery-date)
* [Create Mrdc Transfer](../../doc/controllers/transfers.md#create-mrdc-transfer)
* [Assess Mrdc Transfer](../../doc/controllers/transfers.md#assess-mrdc-transfer)
* [Update Mrdc Funds Available Date](../../doc/controllers/transfers.md#update-mrdc-funds-available-date)
* [Transfer Create Transfer B2 CA 2 A](../../doc/controllers/transfers.md#transfer-create-transfer-b2-ca-2-a)
* [Assess Transfer](../../doc/controllers/transfers.md#assess-transfer)
* [Assess ACH Transfer](../../doc/controllers/transfers.md#assess-ach-transfer)
* [Assess Update Transfer](../../doc/controllers/transfers.md#assess-update-transfer)
* [Update Transfer Update Existing Transfer](../../doc/controllers/transfers.md#update-transfer-update-existing-transfer)
* [Create Wire Out](../../doc/controllers/transfers.md#create-wire-out)
* [Ach Link External Account Request](../../doc/controllers/transfers.md#ach-link-external-account-request)
* [Get Transfer by Token](../../doc/controllers/transfers.md#get-transfer-by-token)
* [Get Bank Name](../../doc/controllers/transfers.md#get-bank-name)
* [Get Bank Eligibility](../../doc/controllers/transfers.md#get-bank-eligibility)
* [Get Transfer Limits and Fee Rates V2](../../doc/controllers/transfers.md#get-transfer-limits-and-fee-rates-v2)
* [Submit Check](../../doc/controllers/transfers.md#submit-check)
* [Create External Account Link Token](../../doc/controllers/transfers.md#create-external-account-link-token)
* [Single Commit](../../doc/controllers/transfers.md#single-commit)
* [Single Commit Health Check](../../doc/controllers/transfers.md#single-commit-health-check)
* [GFT Transfer](../../doc/controllers/transfers.md#gft-transfer)


# Create ACH Transfer

Creates a new ACH Out or ACH Pull transfer to move funds between a Green Dot account and an external bank account. Supports daily limits for ACH Out transfers. On success, returns details of the created ACH transfer. Refer to the API documentation for event types and webhook behavior.

```csharp
CreateAchTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.CreateAchRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. This identifies the specific partner or program for which the transfer is being created. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request across multiple components. Must be provided for each new request. |
| `body` | [`CreateAchRequest`](../../doc/models/create-ach-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateACHRequest object containing details for the ACH transfer, including source and destination account information, amount, and transfer type. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateAchResponse](../../doc/models/create-ach-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreateAchResponse> result = await transfersApi.CreateAchTransferAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateAchResponseErrorException)
    {
       // TODO: Handle CreateAchResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateAchResponseErrorException`](../../doc/models/create-ach-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateAchResponseErrorException`](../../doc/models/create-ach-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateAchResponseErrorException`](../../doc/models/create-ach-response-error-exception.md) |


# Get ACH Delivery Date

Retrieves the expected funding date and time (achDeliveryDate) for ACH Pull transfers. Requires transfer type, optional schedule date, and delivery type. Returns the expected funding date for the transfer.

```csharp
GetAchDeliveryDateAsync(
    string programCode,
    string xGdRequestId,
    string achTransferType = null,
    string scheduleDate = null,
    string achDeliveryType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `achTransferType` | `string` | Query, Optional | The ACH transfer type. "1" for achOut, "2" for achPull. |
| `scheduleDate` | `string` | Query, Optional | The scheduled date for the transfer (optional, format: yyyy-MM-dd). |
| `achDeliveryType` | `string` | Query, Optional | The ACH delivery type. "0"=Default, "1"=Same Day, "2"=Next Day, "3"=Three Business Days. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAchDeliveryDateResponse](../../doc/models/get-ach-delivery-date-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetAchDeliveryDateResponse> result = await transfersApi.GetAchDeliveryDateAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAchDeliveryDateResponseErrorException)
    {
       // TODO: Handle GetAchDeliveryDateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAchDeliveryDateResponseErrorException`](../../doc/models/get-ach-delivery-date-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAchDeliveryDateResponseErrorException`](../../doc/models/get-ach-delivery-date-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAchDeliveryDateResponseErrorException`](../../doc/models/get-ach-delivery-date-response-error-exception.md) |


# Create Mrdc Transfer

Creates a new Mobile Remote Deposit Capture (MRDC) transfer and runs check deposits through a pre-validation process. User must accept the 'Funds Available Date' or a 'Manual Review'.

```csharp
CreateMrdcTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.CreateMrdcTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`CreateMrdcTransferRequest`](../../doc/models/create-mrdc-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreateMrdcTransferRequest containing check deposit and account details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateMrdcTransferResponse](../../doc/models/create-mrdc-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreateMrdcTransferResponse> result = await transfersApi.CreateMrdcTransferAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateMrdcTransferResponseErrorException)
    {
       // TODO: Handle CreateMrdcTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateMrdcTransferResponseErrorException`](../../doc/models/create-mrdc-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateMrdcTransferResponseErrorException`](../../doc/models/create-mrdc-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateMrdcTransferResponseErrorException`](../../doc/models/create-mrdc-transfer-response-error-exception.md) |


# Assess Mrdc Transfer

Checks if the account meets eligibility requirements for submitting a check via MRDC. Returns any unmet prerequisites required for MRDC check submission.

```csharp
AssessMrdcTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.AssessMrdcTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`AssessMrdcTransferRequest`](../../doc/models/assess-mrdc-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.AssessMrdcTransferRequest containing account and check details for eligibility assessment. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateMrdcAssessmentResponse](../../doc/models/create-mrdc-assessment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreateMrdcAssessmentResponse> result = await transfersApi.AssessMrdcTransferAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateMrdcAssessmentResponseErrorException)
    {
       // TODO: Handle CreateMrdcAssessmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateMrdcAssessmentResponseErrorException`](../../doc/models/create-mrdc-assessment-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateMrdcAssessmentResponseErrorException`](../../doc/models/create-mrdc-assessment-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateMrdcAssessmentResponseErrorException`](../../doc/models/create-mrdc-assessment-response-error-exception.md) |


# Update Mrdc Funds Available Date

Modifies the funding date of a specific MRDC transaction. The new date must be a business day between the current and scheduled funding dates.

```csharp
UpdateMrdcFundsAvailableDateAsync(
    string xGdRequestId,
    string transferIdentifier,
    string programCode,
    Models.UpdateFundsAvailableDateRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier for the MRDC transfer to update. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `body` | [`UpdateFundsAvailableDateRequest`](../../doc/models/update-funds-available-date-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdateFundsAvailableDateRequest containing the new funding date. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateFundsAvailableDateResponse](../../doc/models/update-funds-available-date-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string transferIdentifier = "transferIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateFundsAvailableDateResponse> result = await transfersApi.UpdateMrdcFundsAvailableDateAsync(
        xGdRequestId,
        transferIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateFundsAvailableDateResponseErrorException)
    {
       // TODO: Handle UpdateFundsAvailableDateResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateFundsAvailableDateResponseErrorException`](../../doc/models/update-funds-available-date-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateFundsAvailableDateResponseErrorException`](../../doc/models/update-funds-available-date-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateFundsAvailableDateResponseErrorException`](../../doc/models/update-funds-available-date-response-error-exception.md) |


# Transfer Create Transfer B2 CA 2 A

Transfers funds from a program funding source to a consumer account. The transferType differentiates B2C, A2A, or P2P transactions. Returns details of the created transfer.

```csharp
TransferCreateTransferB2Ca2AAsync(
    string programCode,
    string xGdRequestId,
    string xGdCallMode = null,
    string xGdMaxRetryDuration = null,
    Models.TransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `xGdCallMode` | `string` | Header, Optional | The call mode for AB testing or routing (optional). |
| `xGdMaxRetryDuration` | `string` | Header, Optional | The maximum retry duration for the transfer (optional). |
| `body` | [`TransferRequest`](../../doc/models/transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.TransferRequest containing transfer details, including source, target, and transfer type. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransferResponse](../../doc/models/transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
TransferRequest body = new TransferRequest
{
    TransferIdentifier = "00000000-0000-0000-0000-000000000000",
    TransferType = "A2AOut",
    TransferAuthorizationType = "execute",
    Initiator = "{accountIdentifierSource}",
    TransferDescription = "peerPayment",
};

try
{
    ApiResponse<TransferResponse> result = await transfersApi.TransferCreateTransferB2Ca2AAsync(
        programCode,
        xGdRequestId,
        null,
        null,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseDetailErrorException)
    {
       // TODO: Handle ResponseDetailErrorException exception here
    }
    if (e is TransferResponseErrorException)
    {
       // TODO: Handle TransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`TransferResponseErrorException`](../../doc/models/transfer-response-error-exception.md) |
| 404 | Not Found | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 500 | Internal Server Error | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 503 | Service Unavailable | [`TransferResponseErrorException`](../../doc/models/transfer-response-error-exception.md) |


# Assess Transfer

Assesses if the required prerequisites are met for various transfer types (P2P, ACH Out, IFT). Verifies user identity and returns any unmet requirements.

```csharp
AssessTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.AssessTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`AssessTransferRequest`](../../doc/models/assess-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.AssessTransferRequest containing transfer type and account details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssessTransferResponse](../../doc/models/assess-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AssessTransferResponse> result = await transfersApi.AssessTransferAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AssessTransferResponseErrorException)
    {
       // TODO: Handle AssessTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |


# Assess ACH Transfer

Verifies ACH Pull limits, frequency, delivery type, and bank account verification method for ACH authorization. Returns assessment results and any unmet requirements.

```csharp
AssessAchTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.AssessAchRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`AssessAchRequest`](../../doc/models/assess-ach-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.AssessACHRequest containing ACH transfer details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssessTransferResponse](../../doc/models/assess-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AssessTransferResponse> result = await transfersApi.AssessAchTransferAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AssessTransferResponseErrorException)
    {
       // TODO: Handle AssessTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`AssessTransferResponseErrorException`](../../doc/models/assess-transfer-response-error-exception.md) |


# Assess Update Transfer

Assesses the prerequisites and eligibility for updating an existing transfer. Returns assessment results and any unmet requirements.

```csharp
AssessUpdateTransferAsync(
    string programCode,
    string transferIdentifier,
    string xGdRequestId,
    Models.AssessUpdateTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier for the transfer to assess. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`AssessUpdateTransferRequest`](../../doc/models/assess-update-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.AssessUpdateTransferRequest containing update details for the transfer. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssessUpdateTransferResponse](../../doc/models/assess-update-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string transferIdentifier = "transferIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AssessUpdateTransferResponse> result = await transfersApi.AssessUpdateTransferAsync(
        programCode,
        transferIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AssessUpdateTransferResponseErrorException)
    {
       // TODO: Handle AssessUpdateTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AssessUpdateTransferResponseErrorException`](../../doc/models/assess-update-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`AssessUpdateTransferResponseErrorException`](../../doc/models/assess-update-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`AssessUpdateTransferResponseErrorException`](../../doc/models/assess-update-transfer-response-error-exception.md) |


# Update Transfer Update Existing Transfer

Updates an existing transfer, including reversals. Reversals are subject to account status and balance requirements. Returns updated transfer details.

```csharp
UpdateTransferUpdateExistingTransferAsync(
    string programCode,
    string transferIdentifier,
    string xGdRequestId,
    Models.UpdateTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `transferIdentifier` | `string` | Template, Required | The unique identifier for the transfer to update. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`UpdateTransferRequest`](../../doc/models/update-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdateTransferRequest containing updated transfer details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateTransferResponse](../../doc/models/update-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string transferIdentifier = "transferIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdateTransferResponse> result = await transfersApi.UpdateTransferUpdateExistingTransferAsync(
        programCode,
        transferIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateTransferResponseErrorException)
    {
       // TODO: Handle UpdateTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateTransferResponseErrorException`](../../doc/models/update-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateTransferResponseErrorException`](../../doc/models/update-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateTransferResponseErrorException`](../../doc/models/update-transfer-response-error-exception.md) |


# Create Wire Out

This new endpoint allows Partners to wire out transactions and testing in PIE.

Note: This feature must be explicitly requested and configured on a per partner basis. Contact your Green Dot Account Liaison for assistance.

How it works: Call POST …/accounts/{accountIdentifier}/wires and include the following information:

```csharp
CreateWireOutAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.WireOutRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account from which the wire will be sent. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`WireOutRequest`](../../doc/models/wire-out-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.WireOutRequest containing wire transfer details, including beneficiary and bank information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.WireOutResponse](../../doc/models/wire-out-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<WireOutResponse> result = await transfersApi.CreateWireOutAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is WireOutResponseErrorException)
    {
       // TODO: Handle WireOutResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`WireOutResponseErrorException`](../../doc/models/wire-out-response-error-exception.md) |
| 500 | Internal Server Error | [`WireOutResponseErrorException`](../../doc/models/wire-out-response-error-exception.md) |
| 503 | Service Unavailable | [`WireOutResponseErrorException`](../../doc/models/wire-out-response-error-exception.md) |


# Ach Link External Account Request

Links one or more external bank accounts to a specified account using ACH. Requires selected bank account tokens and provider information. Returns reference IDs for linked accounts.

```csharp
AchLinkExternalAccountRequestAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.AchLinkExternalAccountRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account to link the external bank account to. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`AchLinkExternalAccountRequest`](../../doc/models/ach-link-external-account-request.md) | Body, Optional | The M:Gd.Bos.Controllers.TransfersController.AchLinkExternalAccountRequest(System.String,System.String,Gd.Bos.DataTransfer.Request.AchLinkExternalAccountRequest,System.String) containing selected external bank accounts and provider information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AchLinkExternalAccountResponse](../../doc/models/ach-link-external-account-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AchLinkExternalAccountResponse> result = await transfersApi.AchLinkExternalAccountRequestAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AchLinkExternalAccountResponseErrorException)
    {
       // TODO: Handle AchLinkExternalAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AchLinkExternalAccountResponseErrorException`](../../doc/models/ach-link-external-account-response-error-exception.md) |
| 500 | Internal Server Error | [`AchLinkExternalAccountResponseErrorException`](../../doc/models/ach-link-external-account-response-error-exception.md) |
| 503 | Service Unavailable | [`AchLinkExternalAccountResponseErrorException`](../../doc/models/ach-link-external-account-response-error-exception.md) |


# Get Transfer by Token

Retrieves transfer details using a guest checkout token. Allows partners to access transfer information for users without authentication.

```csharp
GetTransferByTokenAsync(
    string programCode,
    string transferToken,
    string xGdRequestId,
    Models.GetTransferByTokenRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `transferToken` | `string` | Template, Required | The unique token identifying the transfer for guest checkout. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`GetTransferByTokenRequest`](../../doc/models/get-transfer-by-token-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.GetTransferByTokenRequest containing additional request details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransferByTokenResponse](../../doc/models/get-transfer-by-token-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string transferToken = "transferToken4";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetTransferByTokenResponse> result = await transfersApi.GetTransferByTokenAsync(
        programCode,
        transferToken,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransferByTokenResponseErrorException)
    {
       // TODO: Handle GetTransferByTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransferByTokenResponseErrorException`](../../doc/models/get-transfer-by-token-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransferByTokenResponseErrorException`](../../doc/models/get-transfer-by-token-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransferByTokenResponseErrorException`](../../doc/models/get-transfer-by-token-response-error-exception.md) |


# Get Bank Name

Retrieves the bank name associated with a specific routing number. Partners can use this to validate or display bank information for user-entered routing numbers.

```csharp
GetBankNameAsync(
    string xGdRequestId,
    string programCode,
    string routingNumber = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `routingNumber` | `string` | Query, Optional | The routing number for which to retrieve the bank name. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBankNameResponse](../../doc/models/get-bank-name-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetBankNameResponse> result = await transfersApi.GetBankNameAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBankNameResponseErrorException)
    {
       // TODO: Handle GetBankNameResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBankNameResponseErrorException`](../../doc/models/get-bank-name-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBankNameResponseErrorException`](../../doc/models/get-bank-name-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBankNameResponseErrorException`](../../doc/models/get-bank-name-response-error-exception.md) |


# Get Bank Eligibility

Checks if a bank, identified by its routing number, is eligible for ACH or other transfer types. Returns eligibility status and related information.

```csharp
GetBankEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string routingNumber)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `routingNumber` | `string` | Template, Required | The routing number for which to check eligibility. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBankEligibilityResponse](../../doc/models/get-bank-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string routingNumber = "routingNumber2";
try
{
    ApiResponse<GetBankEligibilityResponse> result = await transfersApi.GetBankEligibilityAsync(
        xGdRequestId,
        programCode,
        routingNumber
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBankEligibilityResponseErrorException)
    {
       // TODO: Handle GetBankEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBankEligibilityResponseErrorException`](../../doc/models/get-bank-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBankEligibilityResponseErrorException`](../../doc/models/get-bank-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBankEligibilityResponseErrorException`](../../doc/models/get-bank-eligibility-response-error-exception.md) |


# Get Transfer Limits and Fee Rates V2

Get GFT Transfer Fees and Limits

```csharp
GetTransferLimitsAndFeeRatesV2Async(
    string xGdRequestId,
    string programCode,
    string transferTypes = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `transferTypes` | `string` | Query, Optional | The transfer types. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeesAndLimitsResponse](../../doc/models/get-fees-and-limits-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetFeesAndLimitsResponse> result = await transfersApi.GetTransferLimitsAndFeeRatesV2Async(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeesAndLimitsResponseErrorException)
    {
       // TODO: Handle GetFeesAndLimitsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeesAndLimitsResponseErrorException`](../../doc/models/get-fees-and-limits-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeesAndLimitsResponseErrorException`](../../doc/models/get-fees-and-limits-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeesAndLimitsResponseErrorException`](../../doc/models/get-fees-and-limits-response-error-exception.md) |


# Submit Check

Submits a check for Mobile Remote Deposit Capture (MRDC) processing. Requires check and account details. Returns the result of the check submission.

```csharp
SubmitCheckAsync(
    string programCode,
    string xGdRequestId,
    Models.MrdcPartialTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`MrdcPartialTransferRequest`](../../doc/models/mrdc-partial-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.MrdcPartialTransferRequest containing check and account details for MRDC submission. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MrdcPartialTransferResponse](../../doc/models/mrdc-partial-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<MrdcPartialTransferResponse> result = await transfersApi.SubmitCheckAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is MrdcPartialTransferResponseErrorException)
    {
       // TODO: Handle MrdcPartialTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`MrdcPartialTransferResponseErrorException`](../../doc/models/mrdc-partial-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`MrdcPartialTransferResponseErrorException`](../../doc/models/mrdc-partial-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`MrdcPartialTransferResponseErrorException`](../../doc/models/mrdc-partial-transfer-response-error-exception.md) |


# Create External Account Link Token

Generates a secure link token for connecting an external bank account using a third-party provider. Returns the generated link token for use in account linking flows.

```csharp
CreateExternalAccountLinkTokenAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.ExternalAccountLinkTokenRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account to link. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`ExternalAccountLinkTokenRequest`](../../doc/models/external-account-link-token-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.ExternalAccountLinkTokenRequest containing provider information for token creation. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ExternalAccountLinkTokenResponse](../../doc/models/external-account-link-token-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<ExternalAccountLinkTokenResponse> result = await transfersApi.CreateExternalAccountLinkTokenAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ExternalAccountLinkTokenResponseErrorException)
    {
       // TODO: Handle ExternalAccountLinkTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ExternalAccountLinkTokenResponseErrorException`](../../doc/models/external-account-link-token-response-error-exception.md) |
| 500 | Internal Server Error | [`ExternalAccountLinkTokenResponseErrorException`](../../doc/models/external-account-link-token-response-error-exception.md) |
| 503 | Service Unavailable | [`ExternalAccountLinkTokenResponseErrorException`](../../doc/models/external-account-link-token-response-error-exception.md) |


# Single Commit

Executes a single-commit funds transfer in one step, using encrypted transfer route details. Returns the created transfer details, including identifier, status, and related accounts.

```csharp
SingleCommitAsync(
    string programCode,
    string xGdRequestId,
    Models.SingleCommitTransferRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. Identifies the specific program for which the transfer is being created. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`SingleCommitTransferRequestEncrypted`](../../doc/models/single-commit-transfer-request-encrypted.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.SingleCommitTransferRequestEncrypted containing all required information for executing a single-commit transfer, including encrypted transfer route details (source, target, and transaction amount). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransferResponse](../../doc/models/transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<TransferResponse> result = await transfersApi.SingleCommitAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is TransferResponseErrorException)
    {
       // TODO: Handle TransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`TransferResponseErrorException`](../../doc/models/transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`TransferResponseErrorException`](../../doc/models/transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`TransferResponseErrorException`](../../doc/models/transfer-response-error-exception.md) |


# Single Commit Health Check

```csharp
SingleCommitHealthCheckAsync(
    string programCode,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. Identifies the specific program whose Single Commit health is being checked. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SingleCommitHealthCheckResponse](../../doc/models/single-commit-health-check-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<SingleCommitHealthCheckResponse> result = await transfersApi.SingleCommitHealthCheckAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SingleCommitHealthCheckResponseErrorException)
    {
       // TODO: Handle SingleCommitHealthCheckResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SingleCommitHealthCheckResponseErrorException`](../../doc/models/single-commit-health-check-response-error-exception.md) |
| 500 | Internal Server Error | [`SingleCommitHealthCheckResponseErrorException`](../../doc/models/single-commit-health-check-response-error-exception.md) |
| 503 | Service Unavailable | [`SingleCommitHealthCheckResponseErrorException`](../../doc/models/single-commit-health-check-response-error-exception.md) |


# GFT Transfer

Creates a global fund transfer (GFT) from a partner to a user. Supports B2C, A2A, and partner account transfers. Returns the created transfer details.

```csharp
GftTransferAsync(
    string programCode,
    string xGdRequestId,
    Models.GftTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the partner implementation. |
| `xGdRequestId` | `string` | Header, Required | A unique identifier (GUID) for tracking the request. |
| `body` | [`GftTransferRequest`](../../doc/models/gft-transfer-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.GFTTransferRequest containing transfer details for a global fund transfer. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransferResponse](../../doc/models/get-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
GftTransferRequest body = new GftTransferRequest
{
    TransferId = "00000000-0000-0000-0000-000000000000",
    TransferType = "A2AOut",
};

try
{
    ApiResponse<GetTransferResponse> result = await transfersApi.GftTransferAsync(
        programCode,
        xGdRequestId,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseDetailErrorException)
    {
       // TODO: Handle ResponseDetailErrorException exception here
    }
    if (e is GetTransferResponseErrorException)
    {
       // TODO: Handle GetTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |
| 404 | Not Found | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 500 | Internal Server Error | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 503 | Service Unavailable | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |

