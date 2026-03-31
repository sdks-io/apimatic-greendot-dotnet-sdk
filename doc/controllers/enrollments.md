# Enrollments

```csharp
EnrollmentsApi enrollmentsApi = client.EnrollmentsApi;
```

## Class Name

`EnrollmentsApi`

## Methods

* [Get Activationlink](../../doc/controllers/enrollments.md#get-activationlink)
* [Create Samples Enrollment](../../doc/controllers/enrollments.md#create-samples-enrollment)
* [Create Enrollment](../../doc/controllers/enrollments.md#create-enrollment)
* [Create Scc Enrollment](../../doc/controllers/enrollments.md#create-scc-enrollment)
* [Create Retail Enrollment](../../doc/controllers/enrollments.md#create-retail-enrollment)
* [Retail Card Enrollment Recover](../../doc/controllers/enrollments.md#retail-card-enrollment-recover)
* [Get Enrollment](../../doc/controllers/enrollments.md#get-enrollment)
* [Get Enrollment Type by Mapping Identifier](../../doc/controllers/enrollments.md#get-enrollment-type-by-mapping-identifier)
* [Create Linked Account](../../doc/controllers/enrollments.md#create-linked-account)
* [Get Product Material Type List](../../doc/controllers/enrollments.md#get-product-material-type-list)


# Get Activationlink

Generates a custom activation URL for a customer who has completed account creation and enrolled in a partner DDA account. Requires account identifier, ID type, and country code.

```csharp
GetActivationlinkAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier = null,
    string idType = null,
    string countryCode = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `accountIdentifier` | `string` | Query, Optional | The Account identifier for which the activation link is generated. |
| `idType` | `string` | Query, Optional | The Type of identification used for the account. |
| `countryCode` | `string` | Query, Optional | The Country code of the account holder. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetActivationLinkResponse](../../doc/models/get-activation-link-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetActivationLinkResponse> result = await enrollmentsApi.GetActivationlinkAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetActivationLinkResponseErrorException)
    {
       // TODO: Handle GetActivationLinkResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetActivationLinkResponseErrorException`](../../doc/models/get-activation-link-response-error-exception.md) |
| 500 | Internal Server Error | [`GetActivationLinkResponseErrorException`](../../doc/models/get-activation-link-response-error-exception.md) |
| 503 | Service Unavailable | [`GetActivationLinkResponseErrorException`](../../doc/models/get-activation-link-response-error-exception.md) |


# Create Samples Enrollment

Enrolls a user for DM/WB activation using encrypted request data. Requires request ID, source, enrollment request identifier, program code, and encrypted enrollment payload.

```csharp
CreateSamplesEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string xGdSource = null,
    string xGdEnrollmentRequestIdentifier = null,
    Models.SamplesEnrollmentEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `xGdSource` | `string` | Header, Optional | The Source system or channel identifier. |
| `xGdEnrollmentRequestIdentifier` | `string` | Header, Optional | The Unique identifier for the enrollment request. |
| `body` | [`SamplesEnrollmentEncryptedRequest`](../../doc/models/samples-enrollment-encrypted-request.md) | Body, Optional | The encrypted samples enrollment request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SamplesEnrollmentResponse](../../doc/models/samples-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<SamplesEnrollmentResponse> result = await enrollmentsApi.CreateSamplesEnrollmentAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SamplesEnrollmentResponseErrorException)
    {
       // TODO: Handle SamplesEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SamplesEnrollmentResponseErrorException`](../../doc/models/samples-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`SamplesEnrollmentResponseErrorException`](../../doc/models/samples-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`SamplesEnrollmentResponseErrorException`](../../doc/models/samples-enrollment-response-error-exception.md) |


# Create Enrollment

Creates a new enrollment for a user, including account and card creation. Supports instant issue scenarios and account upgrades (for example, from GPG to DDA if the "upgradeFlag" parameter is true). This endpoint is also used for the card-in-hand use case to support instant issue enrollment.

Key operations performed:

- Create new user
- Create account
- Create payment instrument
- Support instant issue enrollment
- Support account upgrade

Note: If POST /enrollments is called with a valid request and enrollment fails during processing, the request will be automatically completed if the customer clears OFAC.

<table><thead><tr><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>200</td><td>Success</td></tr><tr><td>400</td><td>Bad request, such as unsupported operation</td></tr><tr><td>401</td><td>Unauthorized</td></tr></tbody></table>
<table><thead><tr><th>Group</th><th>Property</th><th>Required</th><th>Constraint/Scenario</th><th>HttpStatus</th><th>Code</th><th>Sub Code</th><th>Description</th></tr></thead><tbody><tr><td></td><td></td><td></td><td>PACKAGE_LOOKUP_EXCEPTION</td><td>400</td><td>5020</td><td>5021</td><td>Connection issue looking up package info</td></tr><tr><td></td><td></td><td></td><td>PACKAGE_NOT_FOUND</td><td>400</td><td>5020</td><td>5022</td><td>No package is associated with the provided identifier</td></tr><tr><td></td><td></td><td></td><td>PACKAGEID_IN_USE</td><td>400</td><td>5020</td><td>5023</td><td>The package associated with the identifier is already being used</td></tr><tr><td></td><td></td><td></td><td>INSTANT_ISSUE_NOT_SUPPORTED</td><td>400</td><td>5030</td><td>5031</td><td>Product does not support instant issue enrollment</td></tr><tr><td></td><td></td><td></td><td>INSTANT_ISSUE_REQUEST_PHYSICAL_CARD_NOT_SUPPORTED</td><td>400</td><td>5030</td><td>5032</td><td>Product does not support requesting a physical card during instant issue enrollment</td></tr><tr><td>instantIssue</td><td>type</td><td>Y ONLY if enrollment is instantIssue</td><td>INSTANT_ISSUE_TYPE</td><td>400</td><td>600</td><td>Required: 6181, Invalid: 6182</td><td>If instantIssue object is provided, then type must be provided. Must be CBS</td></tr><tr><td>instantIssue</td><td>mappingIdentifier</td><td>Y ONLY if enrollment is instantIssue</td><td>INSTANT_ISSUE_MAPPING_IDENTIFIER</td><td>400</td><td>600</td><td>Required: 6183, Invalid: 6184</td><td>If instantIssue object is provided, then mappingIdentifier must be provided</td></tr><tr><td></td><td>accountIdentifier</td><td>N</td><td>missing/invalid accountIdentifier</td><td>400</td><td>350</td><td>0</td><td>accountIdentifier is invalid</td></tr><tr><td></td><td></td><td></td><td>change user profile</td><td>400</td><td>4502</td><td>0</td><td>User profile cannot be changed</td></tr><tr><td></td><td></td><td></td><td>account status not normal</td><td>400</td><td>4503</td><td>0</td><td>Account status is not healthy</td></tr><tr><td></td><td></td><td></td><td>target product code same as current product code</td><td>400</td><td>4504</td><td>0</td><td>Account already upgraded successfully</td></tr><tr><td></td><td></td><td></td><td>same requestId, accountIdentifier is different</td><td>400</td><td>4505</td><td>0</td><td>Account not matched</td></tr><tr><td></td><td></td><td></td><td>target product code not allowed for upgrade</td><td>400</td><td>4506</td><td>0</td><td>Account already upgraded successfully</td></tr><tr><td></td><td></td><td></td><td>account not found</td><td>400</td><td>10</td><td>0</td><td>Account, account holder, or user not found</td></tr><tr><td></td><td></td><td></td><td>[CPM] upgrade service returned error</td><td>400</td><td>5030</td><td>0</td><td>A downstream provider did not return success for Upgrade Account</td></tr></tbody></table>


```csharp
CreateEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string xGdSource = null,
    string xGdBosIgnoreMfa = null,
    string xGdEnrollmentRequestIdentifier = null,
    Models.EnrollmentRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the enrollment flow. |
| `xGdSource` | `string` | Header, Optional | The source system or channel identifier). |
| `xGdBosIgnoreMfa` | `string` | Header, Optional | Flag to ignore multi-factor authentication; 'true' or 'false'. |
| `xGdEnrollmentRequestIdentifier` | `string` | Header, Optional | The unique identifier for the enrollment request. |
| `body` | [`EnrollmentRequestEncrypted`](../../doc/models/enrollment-request-encrypted.md) | Body, Optional | The encrypted enrollment request payload. See Gd.Bos.DataTransfer.Request.EnrollmentRequestEncrypted for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.EnrollmentResponse](../../doc/models/enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<EnrollmentResponse> result = await enrollmentsApi.CreateEnrollmentAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is EnrollmentResponseErrorException)
    {
       // TODO: Handle EnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`EnrollmentResponseErrorException`](../../doc/models/enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`EnrollmentResponseErrorException`](../../doc/models/enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`EnrollmentResponseErrorException`](../../doc/models/enrollment-response-error-exception.md) |


# Create Scc Enrollment

Enrolls a SCC user into a product and creates the account and card. The response is encrypted.

```csharp
CreateSccEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    Models.SccEnrollRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `body` | [`SccEnrollRequest`](../../doc/models/scc-enroll-request.md) | Body, Optional | The SCC enrollment request payload. See Gd.Bos.DataTransfer.Request.SccEnrollRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SccEnrollResponse](../../doc/models/scc-enroll-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<SccEnrollResponse> result = await enrollmentsApi.CreateSccEnrollmentAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SccEnrollResponseErrorException)
    {
       // TODO: Handle SccEnrollResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SccEnrollResponseErrorException`](../../doc/models/scc-enroll-response-error-exception.md) |
| 500 | Internal Server Error | [`SccEnrollResponseErrorException`](../../doc/models/scc-enroll-response-error-exception.md) |
| 503 | Service Unavailable | [`SccEnrollResponseErrorException`](../../doc/models/scc-enroll-response-error-exception.md) |


# Create Retail Enrollment

Enrolls a retail customer into a product, creates the account, and activates the card. The request payload is encrypted.

```csharp
CreateRetailEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    Models.RetailCardEnrollmentEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `body` | [`RetailCardEnrollmentEncryptedRequest`](../../doc/models/retail-card-enrollment-encrypted-request.md) | Body, Optional | The Retail card enrollment request payload. See Gd.Bos.DataTransfer.Request.RetailCardEnrollmentEncryptedRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RetailCardEnrollmentResponse](../../doc/models/retail-card-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<RetailCardEnrollmentResponse> result = await enrollmentsApi.CreateRetailEnrollmentAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RetailCardEnrollmentResponseErrorException)
    {
       // TODO: Handle RetailCardEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |


# Retail Card Enrollment Recover

Recovers a retail card for a customer. The request payload is encrypted.

```csharp
RetailCardEnrollmentRecoverAsync(
    string xGdRequestId,
    string programCode,
    Models.RetailCardEnrollmentRecoverRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `body` | [`RetailCardEnrollmentRecoverRequestEncrypted`](../../doc/models/retail-card-enrollment-recover-request-encrypted.md) | Body, Optional | The Retail card recovery request payload. See Gd.Bos.DataTransfer.Request.RetailCardEnrollmentRecoverRequestEncrypted for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RetailCardEnrollmentResponse](../../doc/models/retail-card-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<RetailCardEnrollmentResponse> result = await enrollmentsApi.RetailCardEnrollmentRecoverAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is RetailCardEnrollmentResponseErrorException)
    {
       // TODO: Handle RetailCardEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`RetailCardEnrollmentResponseErrorException`](../../doc/models/retail-card-enrollment-response-error-exception.md) |


# Get Enrollment

Retrieves enrollment details for an account. The response is encrypted.

```csharp
GetEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The nique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `accountIdentifier` | `string` | Template, Required | The Account identifier to retrieve. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetEnrollmentResponse](../../doc/models/get-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetEnrollmentResponse> result = await enrollmentsApi.GetEnrollmentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetEnrollmentResponseErrorException)
    {
       // TODO: Handle GetEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetEnrollmentResponseErrorException`](../../doc/models/get-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetEnrollmentResponseErrorException`](../../doc/models/get-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetEnrollmentResponseErrorException`](../../doc/models/get-enrollment-response-error-exception.md) |


# Get Enrollment Type by Mapping Identifier

Retrieves the enrollment type for a given mapping identifier.

```csharp
GetEnrollmentTypeByMappingIdentifierAsync(
    string xGdRequestId,
    string programCode,
    string mappingIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `mappingIdentifier` | `string` | Template, Required | The Mapping identifier to retrieve enrollment type. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetEnrollmentTypeByMappingIdentifierResponse](../../doc/models/get-enrollment-type-by-mapping-identifier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string mappingIdentifier = "mappingIdentifier0";
try
{
    ApiResponse<GetEnrollmentTypeByMappingIdentifierResponse> result = await enrollmentsApi.GetEnrollmentTypeByMappingIdentifierAsync(
        xGdRequestId,
        programCode,
        mappingIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetEnrollmentTypeByMappingIdentifierResponseErrorException)
    {
       // TODO: Handle GetEnrollmentTypeByMappingIdentifierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetEnrollmentTypeByMappingIdentifierResponseErrorException`](../../doc/models/get-enrollment-type-by-mapping-identifier-response-error-exception.md) |
| 500 | Internal Server Error | [`GetEnrollmentTypeByMappingIdentifierResponseErrorException`](../../doc/models/get-enrollment-type-by-mapping-identifier-response-error-exception.md) |
| 503 | Service Unavailable | [`GetEnrollmentTypeByMappingIdentifierResponseErrorException`](../../doc/models/get-enrollment-type-by-mapping-identifier-response-error-exception.md) |


# Create Linked Account

Enrolls a linked user into a product, creates the account and card, and links the account with a parent account.

```csharp
CreateLinkedAccountAsync(
    string xGdRequestId,
    string programCode,
    string xGdSource = null,
    string xGdBosIgnoreMfa = null,
    Models.EncryptedLinkedAccountRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `xGdSource` | `string` | Header, Optional | The Source system or channel identifier. |
| `xGdBosIgnoreMfa` | `string` | Header, Optional | The Flag to ignore multi-factor authentication. |
| `body` | [`EncryptedLinkedAccountRequest`](../../doc/models/encrypted-linked-account-request.md) | Body, Optional | The Linked account enrollment request payload. See Gd.Bos.DataTransfer.Request.EncryptedLinkedAccountRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LinkedAccountResponse](../../doc/models/linked-account-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
EncryptedLinkedAccountRequest body = new EncryptedLinkedAccountRequest
{
    RequestPhysicalCard = true,
};

try
{
    ApiResponse<LinkedAccountResponse> result = await enrollmentsApi.CreateLinkedAccountAsync(
        xGdRequestId,
        programCode,
        null,
        null,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is LinkedAccountResponseErrorException)
    {
       // TODO: Handle LinkedAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`LinkedAccountResponseErrorException`](../../doc/models/linked-account-response-error-exception.md) |
| 500 | Internal Server Error | [`LinkedAccountResponseErrorException`](../../doc/models/linked-account-response-error-exception.md) |
| 503 | Service Unavailable | [`LinkedAccountResponseErrorException`](../../doc/models/linked-account-response-error-exception.md) |


# Get Product Material Type List

Retrieves the list of product material types available for the enrollment flow.

```csharp
GetProductMaterialTypeListAsync(
    string xGdRequestId,
    string programCode,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The Unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The Program code for the enrollment flow. |
| `body` | `object` | Body, Optional | The Product material type list request payload. See Gd.Bos.DataTransfer.Request.GetPMTListRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPmtListResponse](../../doc/models/get-pmt-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetPmtListResponse> result = await enrollmentsApi.GetProductMaterialTypeListAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPmtListResponseErrorException)
    {
       // TODO: Handle GetPmtListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPmtListResponseErrorException`](../../doc/models/get-pmt-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPmtListResponseErrorException`](../../doc/models/get-pmt-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPmtListResponseErrorException`](../../doc/models/get-pmt-list-response-error-exception.md) |

