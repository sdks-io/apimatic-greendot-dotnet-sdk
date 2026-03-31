# External Account

```csharp
ExternalAccountApi externalAccountApi = client.ExternalAccountApi;
```

## Class Name

`ExternalAccountApi`

## Methods

* [Create Customer Profile](../../doc/controllers/external-account.md#create-customer-profile)
* [Update Customer Profile](../../doc/controllers/external-account.md#update-customer-profile)
* [Get Customer Profile](../../doc/controllers/external-account.md#get-customer-profile)
* [Get Transfer Limits and Fee Rates](../../doc/controllers/external-account.md#get-transfer-limits-and-fee-rates)
* [Link Customer Profile Bank](../../doc/controllers/external-account.md#link-customer-profile-bank)
* [Link Customer Profile Card](../../doc/controllers/external-account.md#link-customer-profile-card)
* [Get Transfer](../../doc/controllers/external-account.md#get-transfer)
* [Delete Bank Link](../../doc/controllers/external-account.md#delete-bank-link)
* [Update Bank Link](../../doc/controllers/external-account.md#update-bank-link)
* [Delete Card Link](../../doc/controllers/external-account.md#delete-card-link)
* [Update Card Link](../../doc/controllers/external-account.md#update-card-link)
* [Link Card to Source Profile](../../doc/controllers/external-account.md#link-card-to-source-profile)
* [Get Card Links](../../doc/controllers/external-account.md#get-card-links)
* [Get Card Links by Customer Token](../../doc/controllers/external-account.md#get-card-links-by-customer-token)
* [Search Transfers](../../doc/controllers/external-account.md#search-transfers)


# Create Customer Profile

This API creates a customer profile. Afterwards, the customer must go through Green Dot's verification process before initiating any further API calls.

**Business Logic**

**CustomerToken** -- Depending on the partner configuration, this field can be mandatory or optional.

- When this field is mandatory, the partner must provide a unique value.
- When this field is mandatory, the partner must provide a unique value.
- When this field is optional and the request contains a **CustomerToken** value, the same value is used. Otherwise, the Instant Transfer Service generates a GUID as the **CustomerToken**.

**Idempotent Check** -- This check is based on the CustomerToken. If the request contains a value that already exists in the database, it returns the Record already exists error.

**DB Level Encryption** -- This encryption is based on DateOfBirth.

**CustomerID in DB** --  As per Green Dot standards, the CustomerID is a GUID that the the Instant Transfer service generates.

```csharp
CreateCustomerProfileAsync(
    string programCode,
    string xGdRequestId,
    string xGdCustomerType = "external",
    Models.CreateCustomerProfileGlobalFundTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`CreateCustomerProfileGlobalFundTransferRequest`](../../doc/models/create-customer-profile-global-fund-transfer-request.md) | Body, Optional | Encrypted customer profile data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateCustomerProfileGlobalFundTransferResponse](../../doc/models/create-customer-profile-global-fund-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
CreateCustomerProfileGlobalFundTransferRequest body = new CreateCustomerProfileGlobalFundTransferRequest
{
    Salt = "eb6c967d-765a-4b18-9a6e-d4eb4df69efa",
    CustomerToken = "eb6c967d-765a-4b18-9a6e-d4eb4df69efa",
};

try
{
    ApiResponse<CreateCustomerProfileGlobalFundTransferResponse> result = await externalAccountApi.CreateCustomerProfileAsync(
        programCode,
        xGdRequestId,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateCustomerProfileGlobalFundTransferResponseErrorException)
    {
       // TODO: Handle CreateCustomerProfileGlobalFundTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid or missing parameters. | `ApiException` |
| 401 | Unauthorized access. | `ApiException` |
| 403 | Forbidden | [`CreateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/create-customer-profile-global-fund-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/create-customer-profile-global-fund-transfer-response-error-exception.md) |
| 503 | Service unavailable. | [`CreateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/create-customer-profile-global-fund-transfer-response-error-exception.md) |


# Update Customer Profile

Update an existing customer profile with encrypted data. The customer profile must exist and the request must be authorized.

```csharp
UpdateCustomerProfileAsync(
    string programCode,
    string customerToken,
    string xGdRequestId,
    string xGdCustomerType = "external",
    Models.UpdateCustomerProfileGlobalFundTransferRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`UpdateCustomerProfileGlobalFundTransferRequestEncrypted`](../../doc/models/update-customer-profile-global-fund-transfer-request-encrypted.md) | Body, Optional | Encrypted update request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateCustomerProfileGlobalFundTransferResponse](../../doc/models/update-customer-profile-global-fund-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
try
{
    ApiResponse<UpdateCustomerProfileGlobalFundTransferResponse> result = await externalAccountApi.UpdateCustomerProfileAsync(
        programCode,
        customerToken,
        xGdRequestId,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateCustomerProfileGlobalFundTransferResponseErrorException)
    {
       // TODO: Handle UpdateCustomerProfileGlobalFundTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid or missing parameters. | `ApiException` |
| 401 | Unauthorized access. | `ApiException` |
| 403 | Forbidden | [`UpdateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/update-customer-profile-global-fund-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/update-customer-profile-global-fund-transfer-response-error-exception.md) |
| 503 | Service unavailable. | [`UpdateCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/update-customer-profile-global-fund-transfer-response-error-exception.md) |


# Get Customer Profile

Retrieve the details of a customer profile by customer token. Returns encrypted customer profile data.

```csharp
GetCustomerProfileAsync(
    string programCode,
    string customerToken,
    string xGdRequestId,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCustomerProfileGlobalFundTransferResponseEncrypted](../../doc/models/get-customer-profile-global-fund-transfer-response-encrypted.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
try
{
    ApiResponse<GetCustomerProfileGlobalFundTransferResponseEncrypted> result = await externalAccountApi.GetCustomerProfileAsync(
        programCode,
        customerToken,
        xGdRequestId,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerProfileGlobalFundTransferResponseEncryptedErrorException)
    {
       // TODO: Handle GetCustomerProfileGlobalFundTransferResponseEncryptedErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized access. | `ApiException` |
| 403 | Forbidden | [`GetCustomerProfileGlobalFundTransferResponseEncryptedErrorException`](../../doc/models/get-customer-profile-global-fund-transfer-response-encrypted-error-exception.md) |
| 404 | Customer profile not found. | `ApiException` |
| 500 | Internal Server Error | [`GetCustomerProfileGlobalFundTransferResponseEncryptedErrorException`](../../doc/models/get-customer-profile-global-fund-transfer-response-encrypted-error-exception.md) |
| 503 | Service Unavailable | [`GetCustomerProfileGlobalFundTransferResponseEncryptedErrorException`](../../doc/models/get-customer-profile-global-fund-transfer-response-encrypted-error-exception.md) |


# Get Transfer Limits and Fee Rates

Retrieve the transfer limits and fee rates for a specific program and transfer type.

```csharp
GetTransferLimitsAndFeeRatesAsync(
    string xGdRequestId,
    string programCode,
    string transferType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `transferType` | `string` | Query, Optional | Type of transfer (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransferLimitsAndFeeRatesResponse](../../doc/models/get-transfer-limits-and-fee-rates-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetTransferLimitsAndFeeRatesResponse> result = await externalAccountApi.GetTransferLimitsAndFeeRatesAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransferLimitsAndFeeRatesResponseErrorException)
    {
       // TODO: Handle GetTransferLimitsAndFeeRatesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransferLimitsAndFeeRatesResponseErrorException`](../../doc/models/get-transfer-limits-and-fee-rates-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransferLimitsAndFeeRatesResponseErrorException`](../../doc/models/get-transfer-limits-and-fee-rates-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransferLimitsAndFeeRatesResponseErrorException`](../../doc/models/get-transfer-limits-and-fee-rates-response-error-exception.md) |


# Link Customer Profile Bank

Link a bank account to a customer profile using encrypted data. The bank account will be associated with the customer for future transfers.

```csharp
LinkCustomerProfileBankAsync(
    string programCode,
    string customerToken,
    string xGdRequestId,
    string xGdCustomerType = "external",
    Models.LinkCustomerProfileBankGlobalFundTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`LinkCustomerProfileBankGlobalFundTransferRequest`](../../doc/models/link-customer-profile-bank-global-fund-transfer-request.md) | Body, Optional | Encrypted bank link request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LinkCustomerProfileGlobalFundTransferResponse](../../doc/models/link-customer-profile-global-fund-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
LinkCustomerProfileBankGlobalFundTransferRequest body = new LinkCustomerProfileBankGlobalFundTransferRequest
{
    Salt = "00000000-0000-0000-0000-000000000000",
    EncryptedData = new EncryptedData
    {
    },
};

try
{
    ApiResponse<LinkCustomerProfileGlobalFundTransferResponse> result = await externalAccountApi.LinkCustomerProfileBankAsync(
        programCode,
        customerToken,
        xGdRequestId,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is LinkCustomerProfileGlobalFundTransferResponseErrorException)
    {
       // TODO: Handle LinkCustomerProfileGlobalFundTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid or missing parameters. | `ApiException` |
| 401 | Unauthorized access. | `ApiException` |
| 403 | Forbidden | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 503 | Service unavailable. | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |


# Link Customer Profile Card

Link a card to a customer profile using encrypted data. The card will be associated with the customer for future transfers.

```csharp
LinkCustomerProfileCardAsync(
    string programCode,
    string customerToken,
    string xGdRequestId,
    string xGdCustomerType = "external",
    Models.LinkCustomerProfileCardGlobalFundTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`LinkCustomerProfileCardGlobalFundTransferRequest`](../../doc/models/link-customer-profile-card-global-fund-transfer-request.md) | Body, Optional | Encrypted card link request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LinkCustomerProfileGlobalFundTransferResponse](../../doc/models/link-customer-profile-global-fund-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
LinkCustomerProfileCardGlobalFundTransferRequest body = new LinkCustomerProfileCardGlobalFundTransferRequest
{
    Salt = "00000000-0000-0000-0000-000000000000",
    EncryptedData = new EncryptedData
    {
    },
};

try
{
    ApiResponse<LinkCustomerProfileGlobalFundTransferResponse> result = await externalAccountApi.LinkCustomerProfileCardAsync(
        programCode,
        customerToken,
        xGdRequestId,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is LinkCustomerProfileGlobalFundTransferResponseErrorException)
    {
       // TODO: Handle LinkCustomerProfileGlobalFundTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid or missing parameters. | `ApiException` |
| 401 | Unauthorized access. | `ApiException` |
| 403 | Forbidden | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 503 | Service unavailable. | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |


# Get Transfer

Retrieve the details of a specific transfer for a customer profile using the transfer ID.

```csharp
GetTransferAsync(
    string programCode,
    string customerToken,
    string transferId,
    string xGdRequestId,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `transferId` | `string` | Template, Required | Unique transfer identifier. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetTransferResponse](../../doc/models/get-transfer-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string transferId = "transferId8";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
try
{
    ApiResponse<GetTransferResponse> result = await externalAccountApi.GetTransferAsync(
        programCode,
        customerToken,
        transferId,
        xGdRequestId,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetTransferResponseErrorException)
    {
       // TODO: Handle GetTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |
| 404 | Transfer not found. | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`GetTransferResponseErrorException`](../../doc/models/get-transfer-response-error-exception.md) |


# Delete Bank Link

Delete a linked bank account from a customer profile. The bank link will be removed and cannot be used for future transfers.

```csharp
DeleteBankLinkAsync(
    string programCode,
    string customerToken,
    string linkId,
    string xGdRequestId,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `linkId` | `string` | Template, Required | Unique link identifier. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.ResponseDetail>](../../doc/models/response-detail.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string linkId = "linkId6";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
try
{
    ApiResponse<List<ResponseDetail>> result = await externalAccountApi.DeleteBankLinkAsync(
        programCode,
        customerToken,
        linkId,
        xGdRequestId,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseDetailErrorException)
    {
       // TODO: Handle ResponseDetailErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 500 | Internal Server Error | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 503 | Service Unavailable | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |


# Update Bank Link

Update the details of a linked bank account for a customer profile.

```csharp
UpdateBankLinkAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string linkId,
    string xGdCustomerType = "external",
    Models.UpdateBankLinkRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `linkId` | `string` | Template, Required | Unique link identifier. |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`UpdateBankLinkRequest`](../../doc/models/update-bank-link-request.md) | Body, Optional | Bank link update request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateLinkResponse](../../doc/models/update-link-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string linkId = "linkId6";
string xGdCustomerType = "external";
UpdateBankLinkRequest body = new UpdateBankLinkRequest
{
    Salt = "00000000-0000-0000-0000-000000000000",
    EncryptedData = new EncryptedData
    {
    },
};

try
{
    ApiResponse<UpdateLinkResponse> result = await externalAccountApi.UpdateBankLinkAsync(
        xGdRequestId,
        programCode,
        customerToken,
        linkId,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateLinkResponseErrorException)
    {
       // TODO: Handle UpdateLinkResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |


# Delete Card Link

Delete a linked card from a customer profile. The card link will be removed and cannot be used for future transfers.

```csharp
DeleteCardLinkAsync(
    string programCode,
    string customerToken,
    string linkId,
    string xGdRequestId,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `linkId` | `string` | Template, Required | Unique link identifier. |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.ResponseDetail>](../../doc/models/response-detail.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string linkId = "linkId6";
string xGdRequestId = "X-GD-RequestId8";
string xGdCustomerType = "external";
try
{
    ApiResponse<List<ResponseDetail>> result = await externalAccountApi.DeleteCardLinkAsync(
        programCode,
        customerToken,
        linkId,
        xGdRequestId,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ResponseDetailErrorException)
    {
       // TODO: Handle ResponseDetailErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 500 | Internal Server Error | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |
| 503 | Service Unavailable | [`ResponseDetailErrorException`](../../doc/models/response-detail-error-exception.md) |


# Update Card Link

Update the details of a linked card for a customer profile.

```csharp
UpdateCardLinkAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string linkId,
    string xGdCustomerType = "external",
    Models.UpdateCardLinkRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `linkId` | `string` | Template, Required | Unique link identifier. |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`UpdateCardLinkRequest`](../../doc/models/update-card-link-request.md) | Body, Optional | Card link update request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateLinkResponse](../../doc/models/update-link-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string linkId = "linkId6";
string xGdCustomerType = "external";
UpdateCardLinkRequest body = new UpdateCardLinkRequest
{
    Salt = "00000000-0000-0000-0000-000000000000",
    EncryptedData = new EncryptedData
    {
    },
};

try
{
    ApiResponse<UpdateLinkResponse> result = await externalAccountApi.UpdateCardLinkAsync(
        xGdRequestId,
        programCode,
        customerToken,
        linkId,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateLinkResponseErrorException)
    {
       // TODO: Handle UpdateLinkResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateLinkResponseErrorException`](../../doc/models/update-link-response-error-exception.md) |


# Link Card to Source Profile

Link a card to a source customer profile for global fund transfer operations.

```csharp
LinkCardToSourceProfileAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string xGdCustomerType = "external",
    Models.LinkCustomerProfileCardGlobalFundTransferRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |
| `body` | [`LinkCustomerProfileCardGlobalFundTransferRequest`](../../doc/models/link-customer-profile-card-global-fund-transfer-request.md) | Body, Optional | Encrypted card link request payload. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LinkCustomerProfileGlobalFundTransferResponse](../../doc/models/link-customer-profile-global-fund-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdCustomerType = "external";
LinkCustomerProfileCardGlobalFundTransferRequest body = new LinkCustomerProfileCardGlobalFundTransferRequest
{
    Salt = "00000000-0000-0000-0000-000000000000",
    EncryptedData = new EncryptedData
    {
    },
};

try
{
    ApiResponse<LinkCustomerProfileGlobalFundTransferResponse> result = await externalAccountApi.LinkCardToSourceProfileAsync(
        xGdRequestId,
        programCode,
        customerToken,
        xGdCustomerType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is LinkCustomerProfileGlobalFundTransferResponseErrorException)
    {
       // TODO: Handle LinkCustomerProfileGlobalFundTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`LinkCustomerProfileGlobalFundTransferResponseErrorException`](../../doc/models/link-customer-profile-global-fund-transfer-response-error-exception.md) |


# Get Card Links

Retrieve all card links associated with a source customer profile.

```csharp
GetCardLinksAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCardLinksResponse](../../doc/models/get-card-links-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdCustomerType = "external";
try
{
    ApiResponse<GetCardLinksResponse> result = await externalAccountApi.GetCardLinksAsync(
        xGdRequestId,
        programCode,
        customerToken,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCardLinksResponseErrorException)
    {
       // TODO: Handle GetCardLinksResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |


# Get Card Links by Customer Token

Retrieve all links (cards or banks) for a customer profile, optionally filtered by link type.

```csharp
GetCardLinksByCustomerTokenAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string linkType = null,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `linkType` | `string` | Query, Optional | Type of link (optional). |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCardLinksResponse](../../doc/models/get-card-links-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdCustomerType = "external";
try
{
    ApiResponse<GetCardLinksResponse> result = await externalAccountApi.GetCardLinksByCustomerTokenAsync(
        xGdRequestId,
        programCode,
        customerToken,
        null,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCardLinksResponseErrorException)
    {
       // TODO: Handle GetCardLinksResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCardLinksResponseErrorException`](../../doc/models/get-card-links-response-error-exception.md) |


# Search Transfers

Search for transfers associated with a customer profile within a specified date range and pagination.

```csharp
SearchTransfersAsync(
    string xGdRequestId,
    string programCode,
    string customerToken,
    string startDate = null,
    string endDate = null,
    int? pageNumber = null,
    int? pageSize = null,
    string xGdCustomerType = "external")
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request identifier (GUID). |
| `programCode` | `string` | Template, Required | Program code assigned to the partner. |
| `customerToken` | `string` | Template, Required | Unique customer token. |
| `startDate` | `string` | Query, Optional | Start date for search (ISO format). |
| `endDate` | `string` | Query, Optional | End date for search (ISO format). |
| `pageNumber` | `int?` | Query, Optional | Page number for pagination. |
| `pageSize` | `int?` | Query, Optional | Page size for pagination. |
| `xGdCustomerType` | `string` | Header, Optional | Type of customer (default: External).<br><br>**Default**: `"external"` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SearchTransfersResponse](../../doc/models/search-transfers-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdCustomerType = "external";
try
{
    ApiResponse<SearchTransfersResponse> result = await externalAccountApi.SearchTransfersAsync(
        xGdRequestId,
        programCode,
        customerToken,
        null,
        null,
        null,
        null,
        xGdCustomerType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SearchTransfersResponseErrorException)
    {
       // TODO: Handle SearchTransfersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SearchTransfersResponseErrorException`](../../doc/models/search-transfers-response-error-exception.md) |
| 404 | No transfers found. | [`SearchTransfersResponseErrorException`](../../doc/models/search-transfers-response-error-exception.md) |
| 500 | Internal Server Error | [`SearchTransfersResponseErrorException`](../../doc/models/search-transfers-response-error-exception.md) |
| 503 | Service Unavailable | [`SearchTransfersResponseErrorException`](../../doc/models/search-transfers-response-error-exception.md) |

