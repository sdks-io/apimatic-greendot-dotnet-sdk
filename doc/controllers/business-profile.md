# Business Profile

```csharp
BusinessProfileApi businessProfileApi = client.BusinessProfileApi;
```

## Class Name

`BusinessProfileApi`

## Methods

* [Get Business Profile](../../doc/controllers/business-profile.md#get-business-profile)
* [Update Business Profile](../../doc/controllers/business-profile.md#update-business-profile)
* [Get Business Profile Unencrypted](../../doc/controllers/business-profile.md#get-business-profile-unencrypted)
* [Get Business Lookup Data](../../doc/controllers/business-profile.md#get-business-lookup-data)
* [Save Business Address](../../doc/controllers/business-profile.md#save-business-address)
* [Create Owner](../../doc/controllers/business-profile.md#create-owner)
* [Update Business Owner](../../doc/controllers/business-profile.md#update-business-owner)
* [Delete Owner](../../doc/controllers/business-profile.md#delete-owner)
* [Save Business Info](../../doc/controllers/business-profile.md#save-business-info)
* [Get Business Metadata](../../doc/controllers/business-profile.md#get-business-metadata)
* [Save Business Application](../../doc/controllers/business-profile.md#save-business-application)


# Get Business Profile

Retrieves the business profile data associated with a business account.

```csharp
GetBusinessProfileAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBusinessProfileResponse](../../doc/models/get-business-profile-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetBusinessProfileResponse> result = await businessProfileApi.GetBusinessProfileAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBusinessProfileResponseErrorException)
    {
       // TODO: Handle GetBusinessProfileResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |


# Update Business Profile

This endpoint allows partners to update the business data associated with a business account. It supports the following business types:

- ConsumerProfileType
- Individual
- SoleProp
- LLC
- Corp
- Partnership
- Nonprofit
- SingleLLC
- ProCorp

Note: If the business name on the account is updated, the next card replacement request will use the updated business name.

Currently, both plaintext and encrypted data are supported. If both plaintext and encrypted data are provided, the encrypted data is processed first, and the plaintext is ignored.

```csharp
UpdateBusinessProfileAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string baaSVersion = null,
    Models.UpdateBusinessProfileRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `baaSVersion` | `string` | Header, Optional | The BaaS API version. Supported values: "1.0" and "2.0". |
| `body` | [`UpdateBusinessProfileRequestEncrypted`](../../doc/models/update-business-profile-request-encrypted.md) | Body, Optional | The update request payload. See Gd.Bos.DataTransfer.Request.UpdateBusinessProfileRequestEncrypted for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateBusinessProfileResponse](../../doc/models/update-business-profile-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<UpdateBusinessProfileResponse> result = await businessProfileApi.UpdateBusinessProfileAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateBusinessProfileResponseErrorException)
    {
       // TODO: Handle UpdateBusinessProfileResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateBusinessProfileResponseErrorException`](../../doc/models/update-business-profile-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateBusinessProfileResponseErrorException`](../../doc/models/update-business-profile-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateBusinessProfileResponseErrorException`](../../doc/models/update-business-profile-response-error-exception.md) |


# Get Business Profile Unencrypted

Retrieves the business profile data associated with a business account. This endpoint returns unencrypted data and is intended for internal use only.

```csharp
GetBusinessProfileUnencryptedAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBusinessProfileResponse](../../doc/models/get-business-profile-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetBusinessProfileResponse> result = await businessProfileApi.GetBusinessProfileUnencryptedAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBusinessProfileResponseErrorException)
    {
       // TODO: Handle GetBusinessProfileResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBusinessProfileResponseErrorException`](../../doc/models/get-business-profile-response-error-exception.md) |


# Get Business Lookup Data

Retrieves business lookup data for the specified program.

```csharp
GetBusinessLookupDataAsync(
    string xGdRequestId,
    string programCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBusinessLookupResponse](../../doc/models/get-business-lookup-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetBusinessLookupResponse> result = await businessProfileApi.GetBusinessLookupDataAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBusinessLookupResponseErrorException)
    {
       // TODO: Handle GetBusinessLookupResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBusinessLookupResponseErrorException`](../../doc/models/get-business-lookup-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBusinessLookupResponseErrorException`](../../doc/models/get-business-lookup-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBusinessLookupResponseErrorException`](../../doc/models/get-business-lookup-response-error-exception.md) |


# Save Business Address

Saves the business address for the specified business account.

```csharp
SaveBusinessAddressAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.BusinessAddressRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `body` | [`BusinessAddressRequestEncrypted`](../../doc/models/business-address-request-encrypted.md) | Body, Optional | The request payload containing the business address. See Gd.Bos.DataTransfer.Request.Business.BusinessAddressRequestUnencrypted for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BusinessAddressResponse](../../doc/models/business-address-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<BusinessAddressResponse> result = await businessProfileApi.SaveBusinessAddressAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BusinessAddressResponseErrorException)
    {
       // TODO: Handle BusinessAddressResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`BusinessAddressResponseErrorException`](../../doc/models/business-address-response-error-exception.md) |
| 500 | Internal Server Error | [`BusinessAddressResponseErrorException`](../../doc/models/business-address-response-error-exception.md) |
| 503 | Service Unavailable | [`BusinessAddressResponseErrorException`](../../doc/models/business-address-response-error-exception.md) |


# Create Owner

Sets the owner for the specified business profile.

```csharp
CreateOwnerAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateOwnerEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `body` | [`CreateOwnerEncryptedRequest`](../../doc/models/create-owner-encrypted-request.md) | Body, Optional | The request payload containing owner information. See Gd.Bos.DataTransfer.Request.CreateOwnerEncryptedRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.OwnerResponse](../../doc/models/owner-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<OwnerResponse> result = await businessProfileApi.CreateOwnerAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is OwnerResponseErrorException)
    {
       // TODO: Handle OwnerResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`OwnerResponseErrorException`](../../doc/models/owner-response-error-exception.md) |
| 500 | Internal Server Error | [`OwnerResponseErrorException`](../../doc/models/owner-response-error-exception.md) |
| 503 | Service Unavailable | [`OwnerResponseErrorException`](../../doc/models/owner-response-error-exception.md) |


# Update Business Owner

Updates the owner information for the specified business profile.

```csharp
UpdateBusinessOwnerAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string ownerIdentifier,
    Models.CreateOwnerEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `ownerIdentifier` | `string` | Template, Required | The unique identifier for the business owner. |
| `body` | [`CreateOwnerEncryptedRequest`](../../doc/models/create-owner-encrypted-request.md) | Body, Optional | The request payload containing owner information. See Gd.Bos.DataTransfer.Request.CreateOwnerEncryptedRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateBusinessOwnerResponse](../../doc/models/update-business-owner-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string ownerIdentifier = "ownerIdentifier4";
try
{
    ApiResponse<UpdateBusinessOwnerResponse> result = await businessProfileApi.UpdateBusinessOwnerAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        ownerIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateBusinessOwnerResponseErrorException)
    {
       // TODO: Handle UpdateBusinessOwnerResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateBusinessOwnerResponseErrorException`](../../doc/models/update-business-owner-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateBusinessOwnerResponseErrorException`](../../doc/models/update-business-owner-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateBusinessOwnerResponseErrorException`](../../doc/models/update-business-owner-response-error-exception.md) |


# Delete Owner

Deletes the owner from the specified business profile.

```csharp
DeleteOwnerAsync(
    string programCode,
    string accountIdentifier,
    string owneridentifier,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `owneridentifier` | `string` | Template, Required | The unique identifier for the business owner. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteOwnerResponse](../../doc/models/delete-owner-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string owneridentifier = "owneridentifier8";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<DeleteOwnerResponse> result = await businessProfileApi.DeleteOwnerAsync(
        programCode,
        accountIdentifier,
        owneridentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteOwnerResponseErrorException)
    {
       // TODO: Handle DeleteOwnerResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteOwnerResponseErrorException`](../../doc/models/delete-owner-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteOwnerResponseErrorException`](../../doc/models/delete-owner-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteOwnerResponseErrorException`](../../doc/models/delete-owner-response-error-exception.md) |


# Save Business Info

Saves business information for the specified business account.

```csharp
SaveBusinessInfoAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.BusinessInfoRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |
| `body` | [`BusinessInfoRequestEncrypted`](../../doc/models/business-info-request-encrypted.md) | Body, Optional | The request payload containing business information. See Gd.Bos.DataTransfer.Request.BusinessInfoRequestEncrypted for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.BusinessInfoResponse](../../doc/models/business-info-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<BusinessInfoResponse> result = await businessProfileApi.SaveBusinessInfoAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BusinessInfoResponseErrorException)
    {
       // TODO: Handle BusinessInfoResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`BusinessInfoResponseErrorException`](../../doc/models/business-info-response-error-exception.md) |
| 500 | Internal Server Error | [`BusinessInfoResponseErrorException`](../../doc/models/business-info-response-error-exception.md) |
| 503 | Service Unavailable | [`BusinessInfoResponseErrorException`](../../doc/models/business-info-response-error-exception.md) |


# Get Business Metadata

Retrieves business metadata for the specified business account.

```csharp
GetBusinessMetadataAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetBusinessMetadataResponse](../../doc/models/get-business-metadata-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetBusinessMetadataResponse> result = await businessProfileApi.GetBusinessMetadataAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetBusinessMetadataResponseErrorException)
    {
       // TODO: Handle GetBusinessMetadataResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetBusinessMetadataResponseErrorException`](../../doc/models/get-business-metadata-response-error-exception.md) |
| 500 | Internal Server Error | [`GetBusinessMetadataResponseErrorException`](../../doc/models/get-business-metadata-response-error-exception.md) |
| 503 | Service Unavailable | [`GetBusinessMetadataResponseErrorException`](../../doc/models/get-business-metadata-response-error-exception.md) |


# Save Business Application

Saves a business application for the specified business account.

```csharp
SaveBusinessApplicationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the business profile context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the business account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SaveBusinessApplicationResponse](../../doc/models/save-business-application-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<SaveBusinessApplicationResponse> result = await businessProfileApi.SaveBusinessApplicationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SaveBusinessApplicationResponseErrorException)
    {
       // TODO: Handle SaveBusinessApplicationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SaveBusinessApplicationResponseErrorException`](../../doc/models/save-business-application-response-error-exception.md) |
| 500 | Internal Server Error | [`SaveBusinessApplicationResponseErrorException`](../../doc/models/save-business-application-response-error-exception.md) |
| 503 | Service Unavailable | [`SaveBusinessApplicationResponseErrorException`](../../doc/models/save-business-application-response-error-exception.md) |

