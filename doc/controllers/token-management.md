# Token Management

```csharp
TokenManagementApi tokenManagementApi = client.TokenManagementApi;
```

## Class Name

`TokenManagementApi`

## Methods

* [Generate User Token Name Suggestioins](../../doc/controllers/token-management.md#generate-user-token-name-suggestioins)
* [Create Token Identifier](../../doc/controllers/token-management.md#create-token-identifier)
* [Get User Tokens by Account Id](../../doc/controllers/token-management.md#get-user-tokens-by-account-id)
* [Update Token Identifier by Resource Id](../../doc/controllers/token-management.md#update-token-identifier-by-resource-id)
* [Update Recipient by Id](../../doc/controllers/token-management.md#update-recipient-by-id)
* [Get User Tokens by Resource Id](../../doc/controllers/token-management.md#get-user-tokens-by-resource-id)
* [Directory Search Token](../../doc/controllers/token-management.md#directory-search-token)
* [Get All Recipients Token](../../doc/controllers/token-management.md#get-all-recipients-token)
* [Add Token to Recipients List](../../doc/controllers/token-management.md#add-token-to-recipients-list)


# Generate User Token Name Suggestioins

Generates a list of suggested user token names based on the customer's name and external resource.

```csharp
GenerateUserTokenNameSuggestioinsAsync(
    string xGdRequestId,
    string programCode,
    Models.GenerateTokenNameRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`GenerateTokenNameRequest`](../../doc/models/generate-token-name-request.md) | Body, Optional | The request payload containing customer name and external resource.<br><br>- <b>FirstName</b>: The customer's first name.<br><br>- <b>LastName</b>: The customer's last name.<br><br>- <b>ExternalResource</b>: The external resource identifier. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GenerateTokenNameResponse](../../doc/models/generate-token-name-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GenerateTokenNameResponse> result = await tokenManagementApi.GenerateUserTokenNameSuggestioinsAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GenerateTokenNameResponseErrorException)
    {
       // TODO: Handle GenerateTokenNameResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GenerateTokenNameResponseErrorException`](../../doc/models/generate-token-name-response-error-exception.md) |
| 500 | Internal Server Error | [`GenerateTokenNameResponseErrorException`](../../doc/models/generate-token-name-response-error-exception.md) |
| 503 | Service Unavailable | [`GenerateTokenNameResponseErrorException`](../../doc/models/generate-token-name-response-error-exception.md) |


# Create Token Identifier

Creates a new P2P user token for the specified account and program.

```csharp
CreateTokenIdentifierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CreateTokenRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | - |
| `body` | [`CreateTokenRequest`](../../doc/models/create-token-request.md) | Body, Optional | The request payload containing token creation details.<br><br>- <b>ExternalResource</b>: The external resource identifier.<br><br>- <b>Identifier</b>: The identifier data for the token. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateTokenIdentifierResponse](../../doc/models/create-token-identifier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CreateTokenIdentifierResponse> result = await tokenManagementApi.CreateTokenIdentifierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateTokenIdentifierResponseErrorException)
    {
       // TODO: Handle CreateTokenIdentifierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateTokenIdentifierResponseErrorException`](../../doc/models/create-token-identifier-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateTokenIdentifierResponseErrorException`](../../doc/models/create-token-identifier-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateTokenIdentifierResponseErrorException`](../../doc/models/create-token-identifier-response-error-exception.md) |


# Get User Tokens by Account Id

Retrieves all user tokens associated with the specified account identifier.

```csharp
GetUserTokensByAccountIdAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose tokens are being retrieved. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetUserTokenResponse](../../doc/models/get-user-token-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetUserTokenResponse> result = await tokenManagementApi.GetUserTokensByAccountIdAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetUserTokenResponseErrorException)
    {
       // TODO: Handle GetUserTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |
| 500 | Internal Server Error | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |
| 503 | Service Unavailable | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |


# Update Token Identifier by Resource Id

Updates the P2P user token name and status for the specified resource identifier.

```csharp
UpdateTokenIdentifierByResourceIdAsync(
    string xGdRequestId,
    string programCode,
    string externalResource,
    string accountIdentifier,
    Models.UpdateTokenIdentifierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `externalResource` | `string` | Template, Required | The external resource identifier for the token to update. |
| `accountIdentifier` | `string` | Template, Required | - |
| `body` | [`UpdateTokenIdentifierRequest`](../../doc/models/update-token-identifier-request.md) | Body, Optional | The request payload containing updated token details.<br><br>- <b>AccountIdentifier</b>: The account identifier.<br><br>- <b>TokenName</b>: The token name.<br><br>- <b>Status</b>: The status of the token.<br><br>- <b>ExternalResource</b>: The external resource identifier. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateTokenIdentifierResponse](../../doc/models/update-token-identifier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string externalResource = "externalResource8";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<UpdateTokenIdentifierResponse> result = await tokenManagementApi.UpdateTokenIdentifierByResourceIdAsync(
        xGdRequestId,
        programCode,
        externalResource,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateTokenIdentifierResponseErrorException)
    {
       // TODO: Handle UpdateTokenIdentifierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateTokenIdentifierResponseErrorException`](../../doc/models/update-token-identifier-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateTokenIdentifierResponseErrorException`](../../doc/models/update-token-identifier-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateTokenIdentifierResponseErrorException`](../../doc/models/update-token-identifier-response-error-exception.md) |


# Update Recipient by Id

Updates the nickname and status of a recipient in the P2P directory.

```csharp
UpdateRecipientByIdAsync(
    string xGdRequestId,
    string programCode,
    Models.UpdateRecipientRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`UpdateRecipientRequest`](../../doc/models/update-recipient-request.md) | Body, Optional | The request payload containing recipient update details.<br><br>- <b>ConsumerProfileDirectoryKey</b>: The directory key for the recipient.<br><br>- <b>RecipientStatus</b>: The status of the recipient.<br><br>- <b>NickName</b>: The nickname for the recipient.<br><br>- <b>ResourceId</b>: The resource identifier.<br><br>- <b>ProgramCode</b>: The program code. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateRecipientResponse](../../doc/models/update-recipient-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateRecipientResponse> result = await tokenManagementApi.UpdateRecipientByIdAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateRecipientResponseErrorException)
    {
       // TODO: Handle UpdateRecipientResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateRecipientResponseErrorException`](../../doc/models/update-recipient-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateRecipientResponseErrorException`](../../doc/models/update-recipient-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateRecipientResponseErrorException`](../../doc/models/update-recipient-response-error-exception.md) |


# Get User Tokens by Resource Id

Retrieves user tokens associated with the specified resource identifier.

```csharp
GetUserTokensByResourceIdAsync(
    string xGdRequestId,
    string programCode,
    string resourceId,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `resourceId` | `string` | Template, Required | The resource identifier for the token. |
| `accountIdentifier` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetUserTokenResponse](../../doc/models/get-user-token-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string resourceId = "resourceId0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetUserTokenResponse> result = await tokenManagementApi.GetUserTokensByResourceIdAsync(
        xGdRequestId,
        programCode,
        resourceId,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetUserTokenResponseErrorException)
    {
       // TODO: Handle GetUserTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |
| 500 | Internal Server Error | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |
| 503 | Service Unavailable | [`GetUserTokenResponseErrorException`](../../doc/models/get-user-token-response-error-exception.md) |


# Directory Search Token

Searches for contacts in the P2P directory using the provided search criteria.

```csharp
DirectorySearchTokenAsync(
    string xGdRequestId,
    string programCode,
    Models.DirectorySearchRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`DirectorySearchRequest`](../../doc/models/directory-search-request.md) | Body, Optional | The request payload containing search criteria.<br><br>- <b>SearchCriteria</b>: The search criteria (name, token name, phone number, or email). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DirectorySearchResponse](../../doc/models/directory-search-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<DirectorySearchResponse> result = await tokenManagementApi.DirectorySearchTokenAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DirectorySearchResponseErrorException)
    {
       // TODO: Handle DirectorySearchResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DirectorySearchResponseErrorException`](../../doc/models/directory-search-response-error-exception.md) |
| 500 | Internal Server Error | [`DirectorySearchResponseErrorException`](../../doc/models/directory-search-response-error-exception.md) |
| 503 | Service Unavailable | [`DirectorySearchResponseErrorException`](../../doc/models/directory-search-response-error-exception.md) |


# Get All Recipients Token

Retrieves all recipients associated with a token for the specified program.

```csharp
GetAllRecipientsTokenAsync(
    string xGdRequestId,
    string programCode,
    Models.GetAllRecipientRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `body` | [`GetAllRecipientRequest`](../../doc/models/get-all-recipient-request.md) | Body, Optional | The request payload containing recipient search details.<br><br>- <b>Identifier</b>: The identifier data for the recipient search. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllRecipientsResponse](../../doc/models/get-all-recipients-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetAllRecipientsResponse> result = await tokenManagementApi.GetAllRecipientsTokenAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllRecipientsResponseErrorException)
    {
       // TODO: Handle GetAllRecipientsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAllRecipientsResponseErrorException`](../../doc/models/get-all-recipients-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAllRecipientsResponseErrorException`](../../doc/models/get-all-recipients-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAllRecipientsResponseErrorException`](../../doc/models/get-all-recipients-response-error-exception.md) |


# Add Token to Recipients List

Adds a token to the user's recipient list for the specified program.

```csharp
AddTokenToRecipientsListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.AddTokenToRecipientsRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | - |
| `body` | [`AddTokenToRecipientsRequest`](../../doc/models/add-token-to-recipients-request.md) | Body, Optional | The request payload containing token and recipient details.<br><br>- <b>SenderAccountIdentifier</b>: The sender's account identifier.<br><br>- <b>SenderTokenName</b>: The sender's token name.<br><br>- <b>LinkedAccountIdentifier</b>: The linked account identifier.<br><br>- <b>LinkedTokenName</b>: The linked token name.<br><br>- <b>Nickname</b>: The nickname for the recipient. |

## Response Type

`Task`

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    await tokenManagementApi.AddTokenToRecipientsListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |

