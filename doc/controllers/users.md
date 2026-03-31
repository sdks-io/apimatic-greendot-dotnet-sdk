# Users

```csharp
UsersApi usersApi = client.UsersApi;
```

## Class Name

`UsersApi`

## Methods

* [Update User Update User Updatesexisting](../../doc/controllers/users.md#update-user-update-user-updatesexisting)
* [Update User Name](../../doc/controllers/users.md#update-user-name)
* [Validate Ssn](../../doc/controllers/users.md#validate-ssn)
* [Get Validate Ssn](../../doc/controllers/users.md#get-validate-ssn)
* [Validate Identity](../../doc/controllers/users.md#validate-identity)
* [Get Validate Identity](../../doc/controllers/users.md#get-validate-identity)
* [Get Credit Line Range](../../doc/controllers/users.md#get-credit-line-range)
* [Upload Consumer Profile Attachment](../../doc/controllers/users.md#upload-consumer-profile-attachment)
* [Get Consumer Profile Extension](../../doc/controllers/users.md#get-consumer-profile-extension)
* [Update Credit Line Source](../../doc/controllers/users.md#update-credit-line-source)
* [Get Credit Scores](../../doc/controllers/users.md#get-credit-scores)
* [Get Users Require IDV](../../doc/controllers/users.md#get-users-require-idv)


# Update User Update User Updatesexisting

Updates the user profile for the specified user identifier. Only the fields provided in the request will be updated. Returns the updated user details or validation errors.

```csharp
UpdateUserUpdateUserUpdatesexistingAsync(
    string userIdentifier,
    string xGdRequestId,
    string programCode,
    Models.UpdateUserRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user to update. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. This identifies the specific program context for the user update. |
| `body` | [`UpdateUserRequest`](../../doc/models/update-user-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdateUserRequest object containing updated user profile information.<br>Only the fields to be updated need to be provided. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateUserResponse](../../doc/models/update-user-response.md).

## Example Usage

```csharp
string userIdentifier = "userIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateUserResponse> result = await usersApi.UpdateUserUpdateUserUpdatesexistingAsync(
        userIdentifier,
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateUserResponseErrorException)
    {
       // TODO: Handle UpdateUserResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateUserResponseErrorException`](../../doc/models/update-user-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateUserResponseErrorException`](../../doc/models/update-user-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateUserResponseErrorException`](../../doc/models/update-user-response-error-exception.md) |


# Update User Name

Updates the legal name of a user due to a legal event such as marriage, divorce, or court order. Requires supporting documentation and may trigger card re-issuance and CRM case creation.

```csharp
UpdateUserNameAsync(
    string userIdentifier,
    string accountIdentifier,
    string programCode,
    string xGdRequestId,
    Models.UpdateUserNameRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose name is being updated. Must be a valid GUID. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `body` | [`UpdateUserNameRequestEncrypted`](../../doc/models/update-user-name-request-encrypted.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdateUserNameRequestEncrypted object containing the new legal name and supporting documentation. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateUserNameResponse](../../doc/models/update-user-name-response.md).

## Example Usage

```csharp
string userIdentifier = "userIdentifier6";
string accountIdentifier = "accountIdentifier2";
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdateUserNameResponse> result = await usersApi.UpdateUserNameAsync(
        userIdentifier,
        accountIdentifier,
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateUserNameResponseErrorException)
    {
       // TODO: Handle UpdateUserNameResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateUserNameResponseErrorException`](../../doc/models/update-user-name-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateUserNameResponseErrorException`](../../doc/models/update-user-name-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateUserNameResponseErrorException`](../../doc/models/update-user-name-response-error-exception.md) |


# Validate Ssn

Validates the Social Security Number (SSN) for the specified user. Returns validation status and any errors encountered during the process.

```csharp
ValidateSsnAsync(
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    string xGdRequestId,
    Models.ValidateSsnRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose SSN is being validated. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `body` | [`ValidateSsnRequest`](../../doc/models/validate-ssn-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.ValidateSsnRequest object containing the SSN hash code to validate. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ValidateSsnResponse](../../doc/models/validate-ssn-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<ValidateSsnResponse> result = await usersApi.ValidateSsnAsync(
        programCode,
        accountIdentifier,
        userIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ValidateSsnResponseErrorException)
    {
       // TODO: Handle ValidateSsnResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidateSsnResponseErrorException`](../../doc/models/validate-ssn-response-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ValidateSsnResponseErrorException`](../../doc/models/validate-ssn-response-error-exception.md) |
| 500 | Internal Server Error | [`ValidateSsnResponseErrorException`](../../doc/models/validate-ssn-response-error-exception.md) |
| 503 | Service Unavailable | [`ValidateSsnResponseErrorException`](../../doc/models/validate-ssn-response-error-exception.md) |


# Get Validate Ssn

Retrieves the SSN validation status for the specified user and account. Returns the validation status and any related information.

```csharp
GetValidateSsnAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose SSN validation status is being retrieved. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetValidateSsnResponse](../../doc/models/get-validate-ssn-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetValidateSsnResponse> result = await usersApi.GetValidateSsnAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetValidateSsnResponseErrorException)
    {
       // TODO: Handle GetValidateSsnResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetValidateSsnResponseErrorException`](../../doc/models/get-validate-ssn-response-error-exception.md) |
| 500 | Internal Server Error | [`GetValidateSsnResponseErrorException`](../../doc/models/get-validate-ssn-response-error-exception.md) |
| 503 | Service Unavailable | [`GetValidateSsnResponseErrorException`](../../doc/models/get-validate-ssn-response-error-exception.md) |


# Validate Identity

Validates the identity information for the specified user. Returns validation status and any errors encountered during the process.

```csharp
ValidateIdentityAsync(
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    string xGdRequestId,
    Models.ValidateIdentityRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose identity is being validated. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `body` | [`ValidateIdentityRequest`](../../doc/models/validate-identity-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.ValidateIdentityRequest object containing the identity hash code to validate. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ValidateIdentityResponse](../../doc/models/validate-identity-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<ValidateIdentityResponse> result = await usersApi.ValidateIdentityAsync(
        programCode,
        accountIdentifier,
        userIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ValidateIdentityResponseErrorException)
    {
       // TODO: Handle ValidateIdentityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidateIdentityResponseErrorException`](../../doc/models/validate-identity-response-error-exception.md) |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ValidateIdentityResponseErrorException`](../../doc/models/validate-identity-response-error-exception.md) |
| 500 | Internal Server Error | [`ValidateIdentityResponseErrorException`](../../doc/models/validate-identity-response-error-exception.md) |
| 503 | Service Unavailable | [`ValidateIdentityResponseErrorException`](../../doc/models/validate-identity-response-error-exception.md) |


# Get Validate Identity

Retrieves the identity validation status for the specified user and account. Returns the validation status and any related information.

```csharp
GetValidateIdentityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose identity validation status is being retrieved. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetValidateIdentityResponse](../../doc/models/get-validate-identity-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetValidateIdentityResponse> result = await usersApi.GetValidateIdentityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetValidateIdentityResponseErrorException)
    {
       // TODO: Handle GetValidateIdentityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetValidateIdentityResponseErrorException`](../../doc/models/get-validate-identity-response-error-exception.md) |
| 500 | Internal Server Error | [`GetValidateIdentityResponseErrorException`](../../doc/models/get-validate-identity-response-error-exception.md) |
| 503 | Service Unavailable | [`GetValidateIdentityResponseErrorException`](../../doc/models/get-validate-identity-response-error-exception.md) |


# Get Credit Line Range

Retrieves the eligible credit line range for the specified account based on provided income and expense information. Returns the calculated range or an error if the input is invalid.

```csharp
GetCreditLineRangeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    double? income = null,
    string incomeFrequency = null,
    double? expense = null,
    string expenseFrequency = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve the credit line range. Must be a valid GUID. |
| `income` | `double?` | Query, Optional | The user's monthly income amount. Optional; must be non-negative if provided. |
| `incomeFrequency` | `string` | Query, Optional | The frequency of the income (e.g., "monthly", "weekly"). Optional. |
| `expense` | `double?` | Query, Optional | The user's monthly expense amount. Optional; must be non-negative if provided. |
| `expenseFrequency` | `string` | Query, Optional | The frequency of the expense (e.g., "monthly", "weekly"). Optional. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCreditLineRangeResponse](../../doc/models/get-credit-line-range-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCreditLineRangeResponse> result = await usersApi.GetCreditLineRangeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCreditLineRangeResponseErrorException)
    {
       // TODO: Handle GetCreditLineRangeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCreditLineRangeResponseErrorException`](../../doc/models/get-credit-line-range-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCreditLineRangeResponseErrorException`](../../doc/models/get-credit-line-range-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCreditLineRangeResponseErrorException`](../../doc/models/get-credit-line-range-response-error-exception.md) |


# Upload Consumer Profile Attachment

Uploads an attachment to the specified user's consumer profile. The request must include the attachment data and metadata. Returns the result of the upload operation.

```csharp
UploadConsumerProfileAttachmentAsync(
    string programCode,
    string userIdentifier,
    string xGdRequestId,
    Models.UploadConsumerProfileAttachmentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user to whom the attachment will be added. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `body` | [`UploadConsumerProfileAttachmentRequest`](../../doc/models/upload-consumer-profile-attachment-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UploadConsumerProfileAttachmentRequest object containing the attachment data and metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UploadConsumerProfileAttachmentResponse](../../doc/models/upload-consumer-profile-attachment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UploadConsumerProfileAttachmentResponse> result = await usersApi.UploadConsumerProfileAttachmentAsync(
        programCode,
        userIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UploadConsumerProfileAttachmentResponseErrorException)
    {
       // TODO: Handle UploadConsumerProfileAttachmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UploadConsumerProfileAttachmentResponseErrorException`](../../doc/models/upload-consumer-profile-attachment-response-error-exception.md) |
| 500 | Internal Server Error | [`UploadConsumerProfileAttachmentResponseErrorException`](../../doc/models/upload-consumer-profile-attachment-response-error-exception.md) |
| 503 | Service Unavailable | [`UploadConsumerProfileAttachmentResponseErrorException`](../../doc/models/upload-consumer-profile-attachment-response-error-exception.md) |


# Get Consumer Profile Extension

Retrieves extension attributes for the specified user's consumer profile. Returns the requested attributes or all supported attributes if none are specified.

```csharp
GetConsumerProfileExtensionAsync(
    string programCode,
    string userIdentifier,
    string xGdRequestId,
    string consumerProfileExtensionAttributes = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose profile extension attributes are being retrieved. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `consumerProfileExtensionAttributes` | `string` | Query, Optional | A pipe-delimited string of extension attribute names to retrieve (e.g., "MLAStatus\|SCRAStatus"). Optional; defaults to all supported attributes if not provided. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetConsumerProfileExtensionResponse](../../doc/models/get-consumer-profile-extension-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetConsumerProfileExtensionResponse> result = await usersApi.GetConsumerProfileExtensionAsync(
        programCode,
        userIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetConsumerProfileExtensionResponseErrorException)
    {
       // TODO: Handle GetConsumerProfileExtensionResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetConsumerProfileExtensionResponseErrorException`](../../doc/models/get-consumer-profile-extension-response-error-exception.md) |
| 500 | Internal Server Error | [`GetConsumerProfileExtensionResponseErrorException`](../../doc/models/get-consumer-profile-extension-response-error-exception.md) |
| 503 | Service Unavailable | [`GetConsumerProfileExtensionResponseErrorException`](../../doc/models/get-consumer-profile-extension-response-error-exception.md) |


# Update Credit Line Source

Updates the source information for a credit line on the specified account. Returns the result of the update operation.

```csharp
UpdateCreditLineSourceAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.UpdateCreditLineSourceRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to update the credit line source. Must be a valid GUID. |
| `body` | [`UpdateCreditLineSourceRequest`](../../doc/models/update-credit-line-source-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdateCreditLineSourceRequest object containing the updated source information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateCreditLineSourceResponse](../../doc/models/update-credit-line-source-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<UpdateCreditLineSourceResponse> result = await usersApi.UpdateCreditLineSourceAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateCreditLineSourceResponseErrorException)
    {
       // TODO: Handle UpdateCreditLineSourceResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateCreditLineSourceResponseErrorException`](../../doc/models/update-credit-line-source-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateCreditLineSourceResponseErrorException`](../../doc/models/update-credit-line-source-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateCreditLineSourceResponseErrorException`](../../doc/models/update-credit-line-source-response-error-exception.md) |


# Get Credit Scores

Retrieves credit scores for the specified user and account. Optional date range filters can be provided. Returns the user's credit scores and related information.

```csharp
GetCreditScoresAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    Models.GetCreditScoresRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the user. Must be a valid GUID. |
| `userIdentifier` | `string` | Template, Required | The unique identifier of the user whose credit scores are being retrieved. Must be a valid GUID. |
| `body` | [`GetCreditScoresRequest`](../../doc/models/get-credit-scores-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.GetCreditScoresRequest object containing optional date range filters for the credit scores. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCreditScoresResponse](../../doc/models/get-credit-scores-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetCreditScoresResponse> result = await usersApi.GetCreditScoresAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCreditScoresResponseErrorException)
    {
       // TODO: Handle GetCreditScoresResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCreditScoresResponseErrorException`](../../doc/models/get-credit-scores-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCreditScoresResponseErrorException`](../../doc/models/get-credit-scores-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCreditScoresResponseErrorException`](../../doc/models/get-credit-scores-response-error-exception.md) |


# Get Users Require IDV

Retrieves a list of users who require identity verification (IDV) for the specified account. Returns the list of users and their verification status.

```csharp
GetUsersRequireIdvAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking.<br>Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve users requiring IDV. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetUsersRequireIdvResponse](../../doc/models/get-users-require-idv-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetUsersRequireIdvResponse> result = await usersApi.GetUsersRequireIdvAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetUsersRequireIdvResponseErrorException)
    {
       // TODO: Handle GetUsersRequireIdvResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetUsersRequireIdvResponseErrorException`](../../doc/models/get-users-require-idv-response-error-exception.md) |
| 500 | Internal Server Error | [`GetUsersRequireIdvResponseErrorException`](../../doc/models/get-users-require-idv-response-error-exception.md) |
| 503 | Service Unavailable | [`GetUsersRequireIdvResponseErrorException`](../../doc/models/get-users-require-idv-response-error-exception.md) |

