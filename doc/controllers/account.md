# Account

```csharp
AccountApi accountApi = client.AccountApi;
```

## Class Name

`AccountApi`

## Methods

* [Get Account](../../doc/controllers/account.md#get-account)
* [Update Account](../../doc/controllers/account.md#update-account)
* [Get Account for Showcase](../../doc/controllers/account.md#get-account-for-showcase)
* [Get Linked Accounts Info](../../doc/controllers/account.md#get-linked-accounts-info)
* [Get E Statement](../../doc/controllers/account.md#get-e-statement)
* [Get List E Statement](../../doc/controllers/account.md#get-list-e-statement)
* [Search Account](../../doc/controllers/account.md#search-account)
* [Close Account](../../doc/controllers/account.md#close-account)
* [Set Partner Account Status](../../doc/controllers/account.md#set-partner-account-status)
* [Get Users](../../doc/controllers/account.md#get-users)
* [Update User Update User](../../doc/controllers/account.md#update-user-update-user)
* [Update Itin](../../doc/controllers/account.md#update-itin)
* [Execute Kyc](../../doc/controllers/account.md#execute-kyc)
* [Get ACH Transfer](../../doc/controllers/account.md#get-ach-transfer)
* [Update Check](../../doc/controllers/account.md#update-check)
* [Get Mrdc Transfer](../../doc/controllers/account.md#get-mrdc-transfer)
* [Get Fund Fulfillment Mrdc Transfer](../../doc/controllers/account.md#get-fund-fulfillment-mrdc-transfer)
* [Get Mrdc Transfer List](../../doc/controllers/account.md#get-mrdc-transfer-list)
* [Get Fund Fulfillment Mrdc Transfer List](../../doc/controllers/account.md#get-fund-fulfillment-mrdc-transfer-list)
* [Get Check Images](../../doc/controllers/account.md#get-check-images)
* [Get on Hold Transfers](../../doc/controllers/account.md#get-on-hold-transfers)
* [Get P2 P Transfer](../../doc/controllers/account.md#get-p2-p-transfer)
* [Get All P2 P Transfer](../../doc/controllers/account.md#get-all-p2-p-transfer)
* [Get All External Cards](../../doc/controllers/account.md#get-all-external-cards)
* [Delete External Card](../../doc/controllers/account.md#delete-external-card)
* [Add Account Holder](../../doc/controllers/account.md#add-account-holder)
* [Get Linked Account](../../doc/controllers/account.md#get-linked-account)
* [Get Auth Customer SSO Token](../../doc/controllers/account.md#get-auth-customer-sso-token)
* [Get Auth Customer Enrollment](../../doc/controllers/account.md#get-auth-customer-enrollment)
* [Od Eligibility Check](../../doc/controllers/account.md#od-eligibility-check)
* [Get Tax Document No Doc Type](../../doc/controllers/account.md#get-tax-document-no-doc-type)
* [Get Tax Document](../../doc/controllers/account.md#get-tax-document)
* [Get List Tax Document No Doc Type](../../doc/controllers/account.md#get-list-tax-document-no-doc-type)
* [Get List Tax Document](../../doc/controllers/account.md#get-list-tax-document)
* [Get Account Fees](../../doc/controllers/account.md#get-account-fees)
* [Get Account Type](../../doc/controllers/account.md#get-account-type)


# Get Account

This endpoint allows the retrieval of detailed information about a specific account. If the GET request is successful, the following response message will be returned along with a 200 HTTP status code.

Note:UpgradeKycStateData will be return when customer upgrade their account to DDA

```csharp
GetAccountAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string extend = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `extend` | `string` | Query, Optional | Optional. Set to "privatePaymentInstrumentData" to include sensitive payment instrument data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAccountResponse](../../doc/models/get-account-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAccountResponse> result = await accountApi.GetAccountAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAccountResponseErrorException)
    {
       // TODO: Handle GetAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAccountResponseErrorException`](../../doc/models/get-account-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAccountResponseErrorException`](../../doc/models/get-account-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAccountResponseErrorException`](../../doc/models/get-account-response-error-exception.md) |


# Update Account

This endpoint can be used to assign account identifiers to customer accounts or to opt in or out of any terms or agreements that were agreed to or declined during enrollment

```csharp
UpdateAccountAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.UpdateTermsAcceptancesEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `body` | [`UpdateTermsAcceptancesEncryptedRequest`](../../doc/models/update-terms-acceptances-encrypted-request.md) | Body, Optional | Encrypted request to update terms acceptances. See Gd.Bos.DataTransfer.Request.UpdateTermsAcceptancesEncryptedRequest for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateTermsAcceptancesResponse](../../doc/models/update-terms-acceptances-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<UpdateTermsAcceptancesResponse> result = await accountApi.UpdateAccountAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateTermsAcceptancesResponseErrorException)
    {
       // TODO: Handle UpdateTermsAcceptancesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateTermsAcceptancesResponseErrorException`](../../doc/models/update-terms-acceptances-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateTermsAcceptancesResponseErrorException`](../../doc/models/update-terms-acceptances-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateTermsAcceptancesResponseErrorException`](../../doc/models/update-terms-acceptances-response-error-exception.md) |


# Get Account for Showcase

Retrieves account information for display in showcase scenarios. Used for limited or demo account views.

```csharp
GetAccountForShowcaseAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAccountForShowcaseResponse](../../doc/models/get-account-for-showcase-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAccountForShowcaseResponse> result = await accountApi.GetAccountForShowcaseAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAccountForShowcaseResponseErrorException)
    {
       // TODO: Handle GetAccountForShowcaseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAccountForShowcaseResponseErrorException`](../../doc/models/get-account-for-showcase-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAccountForShowcaseResponseErrorException`](../../doc/models/get-account-for-showcase-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAccountForShowcaseResponseErrorException`](../../doc/models/get-account-for-showcase-response-error-exception.md) |


# Get Linked Accounts Info

Retrieves detailed information about accounts linked to the specified account. Optionally includes sensitive payment instrument data and additional details.

```csharp
GetLinkedAccountsInfoAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string extend = null,
    bool? includeDetails = false)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `extend` | `string` | Query, Optional | Optional. Set to "privatePaymentInstrumentData" to include sensitive payment instrument data. |
| `includeDetails` | `bool?` | Query, Optional | If true, includes detailed linked account information.<br><br>**Default**: `false` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetLinkedAccountsInfoResponse](../../doc/models/get-linked-accounts-info-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
bool? includeDetails = false;
try
{
    ApiResponse<GetLinkedAccountsInfoResponse> result = await accountApi.GetLinkedAccountsInfoAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        null,
        includeDetails
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetLinkedAccountsInfoResponseErrorException)
    {
       // TODO: Handle GetLinkedAccountsInfoResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetLinkedAccountsInfoResponseErrorException`](../../doc/models/get-linked-accounts-info-response-error-exception.md) |
| 500 | Internal Server Error | [`GetLinkedAccountsInfoResponseErrorException`](../../doc/models/get-linked-accounts-info-response-error-exception.md) |
| 503 | Service Unavailable | [`GetLinkedAccountsInfoResponseErrorException`](../../doc/models/get-linked-accounts-info-response-error-exception.md) |


# Get E Statement

This endpoint allows the retrieval of a PDF statement for an account and for a given period. The PDF will be base64 coded and it will return the transaction details on all transaction types.

If the GET request is successful, the following response message will be returned along with a 200 HTTP status code
Programs configured for the Interest Rate feature only:

- The following changes will be made to the eStatement interest details section:
  - Interest Paid this Period changed to Interest Earned this Period
  - Interest Paid Year to Date – Will reflect the posted YTD interest total amount

```csharp
GetEStatementAsync(
    string xGdRequestId,
    string statementPeriod,
    string programCode,
    string accountIdentifier,
    bool? isCbl = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `statementPeriod` | `string` | Template, Required | Statement period (e.g., "2024-01"). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `isCbl` | `bool?` | Query, Optional | Indicates if the statement is for a CBL account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetEStatementResponse](../../doc/models/get-e-statement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string statementPeriod = "statementPeriod8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetEStatementResponse> result = await accountApi.GetEStatementAsync(
        xGdRequestId,
        statementPeriod,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetEStatementResponseErrorException)
    {
       // TODO: Handle GetEStatementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetEStatementResponseErrorException`](../../doc/models/get-e-statement-response-error-exception.md) |
| 500 | Internal Server Error | [`GetEStatementResponseErrorException`](../../doc/models/get-e-statement-response-error-exception.md) |
| 503 | Service Unavailable | [`GetEStatementResponseErrorException`](../../doc/models/get-e-statement-response-error-exception.md) |


# Get List E Statement

Structure of API Call: GET /programs/{programCode}/accounts/{accountIdentifier}/statements

- List Available Statements for an Account This endpoint allows a list of available statements to be retrieved

If the GET request is successful, the following response message will be returned along with a 200 HTTP status code.

Note: If a statement is not available, and the accountIdentifier exists, then an empty list will be returned along with the 200 HTTP status code. If the accountIdentifier does not exist, a 404 HTTP status code will be returned.

**eStatements List**

All available eStatements will be included in the accountholder’s online Statements list. The Statements list may become long over time, so it is recommended that Partners:

- Limit the list to 2 years or less
- Implement a hide/unhide tab for accountholders to view eStatements older than 2 years

```csharp
GetListEStatementAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    bool? isCbl = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `isCbl` | `bool?` | Query, Optional | Indicates if the statement is for a CBL account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetListEStatementResponse](../../doc/models/get-list-e-statement-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetListEStatementResponse> result = await accountApi.GetListEStatementAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetListEStatementResponseErrorException)
    {
       // TODO: Handle GetListEStatementResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetListEStatementResponseErrorException`](../../doc/models/get-list-e-statement-response-error-exception.md) |
| 500 | Internal Server Error | [`GetListEStatementResponseErrorException`](../../doc/models/get-list-e-statement-response-error-exception.md) |
| 503 | Service Unavailable | [`GetListEStatementResponseErrorException`](../../doc/models/get-list-e-statement-response-error-exception.md) |


# Search Account

Searches for accounts based on encrypted search criteria. Requires a valid program code and search details in the request body. Returns a list of accounts matching the search parameters.

```csharp
SearchAccountAsync(
    string xGdRequestId,
    string programCode,
    Models.EncryptedData body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `body` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Body, Optional | The encrypted search criteria for the account. See Gd.Bos.DataTransfer.Request.SearchAccountRequestUnEncrypted for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SearchAccountResponse](../../doc/models/search-account-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<SearchAccountResponse> result = await accountApi.SearchAccountAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SearchAccountResponseErrorException)
    {
       // TODO: Handle SearchAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SearchAccountResponseErrorException`](../../doc/models/search-account-response-error-exception.md) |
| 500 | Internal Server Error | [`SearchAccountResponseErrorException`](../../doc/models/search-account-response-error-exception.md) |
| 503 | Service Unavailable | [`SearchAccountResponseErrorException`](../../doc/models/search-account-response-error-exception.md) |


# Close Account

This endpoint provides the ability to close accounts without the assistance of the Green Dot Care team.

- Close an Account
- To set an account to restricted customer initiated spend down:
  - Submit a request to close the account by calling PUT /programs/{programCode}/accounts/{accountIdentifier}/close
  - Once the request is processed by the system, the partner will receive a response containing the following account status information:
    - The account status will be changed to restricted
    - The account status reason will be customerInitiatedSpendDown
    - There will not be a kycPendingGate (cure) (i.e. kycPendingGate: none)
  - All funds currently in the spend purses will be moved back to the primary purse automatically.
    - Note: For an account to be closed, it must be set to a restricted customer initiated spend down state.
  - The current status of the account must be normal.
  - An account with a negative balance cannot be closed using the API

```csharp
CloseAccountAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CloseAccountRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `body` | [`CloseAccountRequest`](../../doc/models/close-account-request.md) | Body, Optional | Request to close the account. The reason must be 'customerInitiatedSpendDown'. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CloseAccountResponse](../../doc/models/close-account-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CloseAccountResponse> result = await accountApi.CloseAccountAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CloseAccountResponseErrorException)
    {
       // TODO: Handle CloseAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CloseAccountResponseErrorException`](../../doc/models/close-account-response-error-exception.md) |
| 500 | Internal Server Error | [`CloseAccountResponseErrorException`](../../doc/models/close-account-response-error-exception.md) |
| 503 | Service Unavailable | [`CloseAccountResponseErrorException`](../../doc/models/close-account-response-error-exception.md) |


# Set Partner Account Status

Structure of API Call: PUT /programs/{programCode}/accounts/{accountIdentifier}/status

- Update account status and status reason

This endpoint allows Partners to update account statuses, account status reasons, and cures under certain conditions. When a valid request is submitted and completed successfully, the updated status, status reason, and kycPendingGate will be returned in GET /accounts/{accountIdentifier} and GET /enrollments/accounts/{accountIdentifier} responses. An Account Updated Webhook will also be published.

Note: This endpoint can only be used if the Partner is configured to change statuses.

```csharp
SetPartnerAccountStatusAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.SetPartnerAccountStatusRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `body` | [`SetPartnerAccountStatusRequest`](../../doc/models/set-partner-account-status-request.md) | Body, Optional | Request to update account status and reason. See Gd.Bos.DataTransfer.Request.SetPartnerAccountStatusRequest for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SetPartnerAccountStatusResponse](../../doc/models/set-partner-account-status-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<SetPartnerAccountStatusResponse> result = await accountApi.SetPartnerAccountStatusAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SetPartnerAccountStatusResponseErrorException)
    {
       // TODO: Handle SetPartnerAccountStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SetPartnerAccountStatusResponseErrorException`](../../doc/models/set-partner-account-status-response-error-exception.md) |
| 500 | Internal Server Error | [`SetPartnerAccountStatusResponseErrorException`](../../doc/models/set-partner-account-status-response-error-exception.md) |
| 503 | Service Unavailable | [`SetPartnerAccountStatusResponseErrorException`](../../doc/models/set-partner-account-status-response-error-exception.md) |


# Get Users

This endpoint allows the retrieval of the users’ profile information, associated with a specific account.

Request Parameters

- Retrieve profile information for all associated users See Structure of API Calls for details.

Response Message

- If the GET request is successful, the following response message will be returned along with a 200 HTTP status code.

```csharp
GetUsersAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetUsersResponse](../../doc/models/get-users-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetUsersResponse> result = await accountApi.GetUsersAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetUsersResponseErrorException)
    {
       // TODO: Handle GetUsersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetUsersResponseErrorException`](../../doc/models/get-users-response-error-exception.md) |
| 500 | Internal Server Error | [`GetUsersResponseErrorException`](../../doc/models/get-users-response-error-exception.md) |
| 503 | Service Unavailable | [`GetUsersResponseErrorException`](../../doc/models/get-users-response-error-exception.md) |


# Update User Update User

Structure of API Call: PUT /programs/{programCode}/accounts/{accountIdentifier}/users/{userIdentifier}

- Updates Select Properties of a User

This endpoint gives the partner the ability to update an existing user’s information.

```csharp
UpdateUserUpdateUserAsync(
    string xGdRequestId,
    string accountIdentifier,
    string userIdentifier,
    string programCode,
    Models.UpdateUserRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `userIdentifier` | `string` | Template, Required | Unique user identifier (UID or GUID). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `body` | [`UpdateUserRequestEncrypted`](../../doc/models/update-user-request-encrypted.md) | Body, Optional | Encrypted request to update user information. See Gd.Bos.DataTransfer.Request.UpdateUserRequestEncrypted for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateUserResponse](../../doc/models/update-user-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateUserResponse> result = await accountApi.UpdateUserUpdateUserAsync(
        xGdRequestId,
        accountIdentifier,
        userIdentifier,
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


# Update Itin

Structure of API Call: POST /accounts/{accountIdentifier}/users/{userIdentifier}/identity

This endpoint allows an Individual Taxpayer Identification Number (ITIN) to be added to a customer’s account that originally enrolled using a Mexican Matricula ID only. This is primarily for U.S. tax purposes.

ITIN Limits:

- Up to 1 active account with the same ITIN per consumer program is allowed
- Up to 3 lifetime accounts with the same ITIN per consumer program are allowed

```csharp
UpdateItinAsync(
    string xGdRequestId,
    string accountIdentifier,
    string userIdentifier,
    string programCode,
    Models.UpdateItinResquestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `userIdentifier` | `string` | Template, Required | Unique user identifier (UID or GUID). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `body` | [`UpdateItinResquestEncrypted`](../../doc/models/update-itin-resquest-encrypted.md) | Body, Optional | Encrypted request to update ITIN. See Gd.Bos.DataTransfer.Request.UpdateItinResquestEncrypted for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateItinResponse](../../doc/models/update-itin-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateItinResponse> result = await accountApi.UpdateItinAsync(
        xGdRequestId,
        accountIdentifier,
        userIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateItinResponseErrorException)
    {
       // TODO: Handle UpdateItinResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateItinResponseErrorException`](../../doc/models/update-itin-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateItinResponseErrorException`](../../doc/models/update-itin-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateItinResponseErrorException`](../../doc/models/update-itin-response-error-exception.md) |


# Execute Kyc

Performs Know Your Customer (KYC) verification for a user on the account. Requires encrypted KYC details in the request body.

```csharp
ExecuteKycAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier,
    string xGdEnrollmentRequestIdentifier = null,
    Models.FraudKycCureRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `userIdentifier` | `string` | Template, Required | Unique user identifier (UID or GUID). |
| `xGdEnrollmentRequestIdentifier` | `string` | Header, Optional | Enrollment request identifier (X-GD-EnrollmentRequestIdentifier header). |
| `body` | [`FraudKycCureRequest`](../../doc/models/fraud-kyc-cure-request.md) | Body, Optional | Encrypted KYC request. See Gd.Bos.DataTransfer.Request.FraudKycCureRequest for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.FraudKycCureResponse](../../doc/models/fraud-kyc-cure-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<FraudKycCureResponse> result = await accountApi.ExecuteKycAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is FraudKycCureResponseErrorException)
    {
       // TODO: Handle FraudKycCureResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`FraudKycCureResponseErrorException`](../../doc/models/fraud-kyc-cure-response-error-exception.md) |
| 500 | Internal Server Error | [`FraudKycCureResponseErrorException`](../../doc/models/fraud-kyc-cure-response-error-exception.md) |
| 503 | Service Unavailable | [`FraudKycCureResponseErrorException`](../../doc/models/fraud-kyc-cure-response-error-exception.md) |


# Get ACH Transfer

This endpoint allows the retrieval of a list of transfers for an account.

Note: The maximum number of transfers in a list is 180 per request.

If the GET request is successful, the following response message will be returned along with a 200 HTTP status code. Filtering ACH Transfers ACH transfers can be filtered based on the following ACH Transfer Statuses, so specific ACH transfers can be viewed by the Partner. If GET /achTransfers is called and the status provided is one or more of the valid ACH Transfer Statuses (listed above), then the response will contain the ACH transfers within the selected (or defaulted) date range that have an ACH Transfer Status that matches one of the statuses that was provided in the call.

```csharp
GetAchTransferAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    string startDate = null,
    string endDate = null,
    string status = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `startDate` | `string` | Query, Optional | Start date for filtering transfers (yyyy-MM-dd). |
| `endDate` | `string` | Query, Optional | End date for filtering transfers (yyyy-MM-dd). |
| `status` | `string` | Query, Optional | Comma-separated list of ACH transfer statuses (see ACHTransferStatus enum). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAchTransfersResponse](../../doc/models/get-ach-transfers-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetAchTransfersResponse> result = await accountApi.GetAchTransferAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAchTransfersResponseErrorException)
    {
       // TODO: Handle GetAchTransfersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAchTransfersResponseErrorException`](../../doc/models/get-ach-transfers-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAchTransfersResponseErrorException`](../../doc/models/get-ach-transfers-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAchTransfersResponseErrorException`](../../doc/models/get-ach-transfers-response-error-exception.md) |


# Update Check

After a check is submitted and the checkDepositStatus is either pending or in review, this endpoint forces the customer to either accept or cancel the check deposit request.

- Accept or Cancel Check Deposit Request

```csharp
UpdateCheckAsync(
    string xGdRequestId,
    string accountIdentifier,
    string transferIdentifier,
    string programCode,
    Models.UpdateCheckRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `transferIdentifier` | `string` | Template, Required | Unique transfer identifier (UID or GUID). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `body` | [`UpdateCheckRequest`](../../doc/models/update-check-request.md) | Body, Optional | Request to update check deposit status. See Gd.Bos.DataTransfer.Request.UpdateCheckRequest for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateCheckResponse](../../doc/models/update-check-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateCheckResponse> result = await accountApi.UpdateCheckAsync(
        xGdRequestId,
        accountIdentifier,
        transferIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateCheckResponseErrorException)
    {
       // TODO: Handle UpdateCheckResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateCheckResponseErrorException`](../../doc/models/update-check-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateCheckResponseErrorException`](../../doc/models/update-check-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateCheckResponseErrorException`](../../doc/models/update-check-response-error-exception.md) |


# Get Mrdc Transfer

This endpoint allows retrieval of MRDC related transfers, one at a time, for an account.

- Allows retrieval of MRDC related transfers

```csharp
GetMrdcTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `transferIdentifier` | `string` | Template, Required | Unique transfer identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetMrdcTransferResponse](../../doc/models/get-mrdc-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<GetMrdcTransferResponse> result = await accountApi.GetMrdcTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetMrdcTransferResponseErrorException)
    {
       // TODO: Handle GetMrdcTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetMrdcTransferResponseErrorException`](../../doc/models/get-mrdc-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`GetMrdcTransferResponseErrorException`](../../doc/models/get-mrdc-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`GetMrdcTransferResponseErrorException`](../../doc/models/get-mrdc-transfer-response-error-exception.md) |


# Get Fund Fulfillment Mrdc Transfer

Get Fund Fulfillment MRDC Transfer

```csharp
GetFundFulfillmentMrdcTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `transferIdentifier` | `string` | Template, Required | Unique transfer identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFundFulfillmentMrdcTransferResponse](../../doc/models/get-fund-fulfillment-mrdc-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<GetFundFulfillmentMrdcTransferResponse> result = await accountApi.GetFundFulfillmentMrdcTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFundFulfillmentMrdcTransferResponseErrorException)
    {
       // TODO: Handle GetFundFulfillmentMrdcTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFundFulfillmentMrdcTransferResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFundFulfillmentMrdcTransferResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFundFulfillmentMrdcTransferResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-response-error-exception.md) |


# Get Mrdc Transfer List

After a check is submitted and the checkDepositStatus is either pending or in review, this endpoint forces the customer to either accept or cancel the check deposit request.

- Accept or Cancel Check Deposit Request

```csharp
GetMrdcTransferListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null,
    string offset = null,
    string limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `startDate` | `string` | Query, Optional | Start date for filtering transfers (yyyy-MM-dd). |
| `endDate` | `string` | Query, Optional | End date for filtering transfers (yyyy-MM-dd). |
| `offset` | `string` | Query, Optional | Paging offset for results. |
| `limit` | `string` | Query, Optional | Paging limit for results. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetMrdcTransferListResponse](../../doc/models/get-mrdc-transfer-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetMrdcTransferListResponse> result = await accountApi.GetMrdcTransferListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetMrdcTransferListResponseErrorException)
    {
       // TODO: Handle GetMrdcTransferListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetMrdcTransferListResponseErrorException`](../../doc/models/get-mrdc-transfer-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetMrdcTransferListResponseErrorException`](../../doc/models/get-mrdc-transfer-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetMrdcTransferListResponseErrorException`](../../doc/models/get-mrdc-transfer-list-response-error-exception.md) |


# Get Fund Fulfillment Mrdc Transfer List

Retrieves a paginated list of fund fulfillment MRDC transfers for the specified account, filtered by date range. Returns transfer details and status.

```csharp
GetFundFulfillmentMrdcTransferListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null,
    string offset = null,
    string limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `startDate` | `string` | Query, Optional | Start date for filtering transfers (yyyy-MM-dd). |
| `endDate` | `string` | Query, Optional | End date for filtering transfers (yyyy-MM-dd). |
| `offset` | `string` | Query, Optional | Paging offset for results. |
| `limit` | `string` | Query, Optional | Paging limit for results. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFundFulfillmentMrdcTransferListResponse](../../doc/models/get-fund-fulfillment-mrdc-transfer-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetFundFulfillmentMrdcTransferListResponse> result = await accountApi.GetFundFulfillmentMrdcTransferListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFundFulfillmentMrdcTransferListResponseErrorException)
    {
       // TODO: Handle GetFundFulfillmentMrdcTransferListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFundFulfillmentMrdcTransferListResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFundFulfillmentMrdcTransferListResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFundFulfillmentMrdcTransferListResponseErrorException`](../../doc/models/get-fund-fulfillment-mrdc-transfer-list-response-error-exception.md) |


# Get Check Images

Retrieves a full color or grayscale image of a check for a specific MRDC transfer.

```csharp
GetCheckImagesAsync(
    string xGdRequestId,
    string accountIdentifier,
    string transferIdentifier,
    string programCode,
    bool? colorImage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `transferIdentifier` | `string` | Template, Required | Unique transfer identifier (UID or GUID). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `colorImage` | `bool?` | Query, Optional | If true, retrieves a full color image of the check. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCheckImagesResponse](../../doc/models/get-check-images-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
string programCode = "programCode0";
try
{
    ApiResponse<GetCheckImagesResponse> result = await accountApi.GetCheckImagesAsync(
        xGdRequestId,
        accountIdentifier,
        transferIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCheckImagesResponseErrorException)
    {
       // TODO: Handle GetCheckImagesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCheckImagesResponseErrorException`](../../doc/models/get-check-images-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCheckImagesResponseErrorException`](../../doc/models/get-check-images-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCheckImagesResponseErrorException`](../../doc/models/get-check-images-response-error-exception.md) |


# Get on Hold Transfers

Retrieves a list of MRDC (Mobile Remote Deposit Capture) transfers that are currently on hold for the specified account. Returns transfer details and status.

```csharp
GetOnHoldTransfersAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetOnHoldTransfersResponse](../../doc/models/get-on-hold-transfers-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetOnHoldTransfersResponse> result = await accountApi.GetOnHoldTransfersAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetOnHoldTransfersResponseErrorException)
    {
       // TODO: Handle GetOnHoldTransfersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetOnHoldTransfersResponseErrorException`](../../doc/models/get-on-hold-transfers-response-error-exception.md) |
| 500 | Internal Server Error | [`GetOnHoldTransfersResponseErrorException`](../../doc/models/get-on-hold-transfers-response-error-exception.md) |
| 503 | Service Unavailable | [`GetOnHoldTransfersResponseErrorException`](../../doc/models/get-on-hold-transfers-response-error-exception.md) |


# Get P2 P Transfer

Retrieves details for a specific P2P (peer-to-peer) transfer by transfer identifier for the given account. Returns transfer status, amount, and participant information.

```csharp
GetP2PTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string transferIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `transferIdentifier` | `string` | Template, Required | Unique transfer identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetP2PTransferResponse](../../doc/models/get-p2-p-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string transferIdentifier = "transferIdentifier6";
try
{
    ApiResponse<GetP2PTransferResponse> result = await accountApi.GetP2PTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        transferIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetP2PTransferResponseErrorException)
    {
       // TODO: Handle GetP2PTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetP2PTransferResponseErrorException`](../../doc/models/get-p2-p-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`GetP2PTransferResponseErrorException`](../../doc/models/get-p2-p-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`GetP2PTransferResponseErrorException`](../../doc/models/get-p2-p-transfer-response-error-exception.md) |


# Get All P2 P Transfer

- Retrieves a list of P2P transfers

This API is used to retrieve information about P2P requests between two different account holders within a program. It should be used to retrieve a list of P2Ps that could still be:

- Accepted by the recipient
- Cancelled by the sender
- Rejected by the recipient
- Expired by the system

```csharp
GetAllP2PTransferAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null,
    string transferType = null,
    string status = null,
    bool? isInitiator = null,
    int? offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `startDate` | `string` | Query, Optional | Start date for filtering transfers (yyyy-MM-dd). |
| `endDate` | `string` | Query, Optional | End date for filtering transfers (yyyy-MM-dd). |
| `transferType` | `string` | Query, Optional | Pipe-separated list of transfer types (see FundTransferType enum). |
| `status` | `string` | Query, Optional | Pipe-separated list of transfer statuses (see FundTransferStatus enum). |
| `isInitiator` | `bool?` | Query, Optional | If true, filters transfers where the account is the initiator. |
| `offset` | `int?` | Query, Optional | Paging offset for results. |
| `limit` | `int?` | Query, Optional | Paging limit for results. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllP2PTransferResponse](../../doc/models/get-all-p2-p-transfer-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAllP2PTransferResponse> result = await accountApi.GetAllP2PTransferAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllP2PTransferResponseErrorException)
    {
       // TODO: Handle GetAllP2PTransferResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAllP2PTransferResponseErrorException`](../../doc/models/get-all-p2-p-transfer-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAllP2PTransferResponseErrorException`](../../doc/models/get-all-p2-p-transfer-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAllP2PTransferResponseErrorException`](../../doc/models/get-all-p2-p-transfer-response-error-exception.md) |


# Get All External Cards

Retrieves all external debit or credit cards linked to the specified account. Returns card details and status for each linked card.

```csharp
GetAllExternalCardsAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllExternalCardsResponse](../../doc/models/get-all-external-cards-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAllExternalCardsResponse> result = await accountApi.GetAllExternalCardsAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllExternalCardsResponseErrorException)
    {
       // TODO: Handle GetAllExternalCardsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAllExternalCardsResponseErrorException`](../../doc/models/get-all-external-cards-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAllExternalCardsResponseErrorException`](../../doc/models/get-all-external-cards-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAllExternalCardsResponseErrorException`](../../doc/models/get-all-external-cards-response-error-exception.md) |


# Delete External Card

This endpoint allows a specific external card to be deleted from an account. Simply call DELETE /externalCards/{cardIdentifier} and include the accountIdentifier and cardIdentifier

```csharp
DeleteExternalCardAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string cardIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `cardIdentifier` | `string` | Template, Required | Unique card identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteExternalCardResponse](../../doc/models/delete-external-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string cardIdentifier = "cardIdentifier0";
try
{
    ApiResponse<DeleteExternalCardResponse> result = await accountApi.DeleteExternalCardAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        cardIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteExternalCardResponseErrorException)
    {
       // TODO: Handle DeleteExternalCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteExternalCardResponseErrorException`](../../doc/models/delete-external-card-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteExternalCardResponseErrorException`](../../doc/models/delete-external-card-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteExternalCardResponseErrorException`](../../doc/models/delete-external-card-response-error-exception.md) |


# Add Account Holder

This endpoint allows an account holder to be added to an existing account.Account must have the ability to be a joint account and not be a corp account.Account holder must first pass a validation check if validation check is successful, the account holder will be created and the request will returned the account holders linked to the account.

```csharp
AddAccountHolderAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.EncryptedAddAccountHolderRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `body` | [`EncryptedAddAccountHolderRequest`](../../doc/models/encrypted-add-account-holder-request.md) | Body, Optional | Encrypted request to add an account holder. See Gd.Bos.DataTransfer.Request.EncryptedAddAccountHolderRequest for required fields. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddAccountHolderResponse](../../doc/models/add-account-holder-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
EncryptedAddAccountHolderRequest body = new EncryptedAddAccountHolderRequest
{
    RequestPhysicalCard = true,
};

try
{
    ApiResponse<AddAccountHolderResponse> result = await accountApi.AddAccountHolderAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddAccountHolderResponseErrorException)
    {
       // TODO: Handle AddAccountHolderResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddAccountHolderResponseErrorException`](../../doc/models/add-account-holder-response-error-exception.md) |
| 500 | Internal Server Error | [`AddAccountHolderResponseErrorException`](../../doc/models/add-account-holder-response-error-exception.md) |
| 503 | Service Unavailable | [`AddAccountHolderResponseErrorException`](../../doc/models/add-account-holder-response-error-exception.md) |


# Get Linked Account

Retrieves all linked accounts for the specified account, including account link type and status.

```csharp
GetLinkedAccountAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetLinkedAccountResponse](../../doc/models/get-linked-account-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetLinkedAccountResponse> result = await accountApi.GetLinkedAccountAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetLinkedAccountResponseErrorException)
    {
       // TODO: Handle GetLinkedAccountResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetLinkedAccountResponseErrorException`](../../doc/models/get-linked-account-response-error-exception.md) |
| 500 | Internal Server Error | [`GetLinkedAccountResponseErrorException`](../../doc/models/get-linked-account-response-error-exception.md) |
| 503 | Service Unavailable | [`GetLinkedAccountResponseErrorException`](../../doc/models/get-linked-account-response-error-exception.md) |


# Get Auth Customer SSO Token

Retrieves a Single Sign-On (SSO) token for the specified user on the account.

```csharp
GetAuthCustomerSsoTokenAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `userIdentifier` | `string` | Template, Required | Unique user identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAuthCustomerSsoTokenResponse](../../doc/models/get-auth-customer-sso-token-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetAuthCustomerSsoTokenResponse> result = await accountApi.GetAuthCustomerSsoTokenAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAuthCustomerSsoTokenResponseErrorException)
    {
       // TODO: Handle GetAuthCustomerSsoTokenResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAuthCustomerSsoTokenResponseErrorException`](../../doc/models/get-auth-customer-sso-token-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAuthCustomerSsoTokenResponseErrorException`](../../doc/models/get-auth-customer-sso-token-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAuthCustomerSsoTokenResponseErrorException`](../../doc/models/get-auth-customer-sso-token-response-error-exception.md) |


# Get Auth Customer Enrollment

Retrieves the enrollment information for the specified user on the account.

```csharp
GetAuthCustomerEnrollmentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `userIdentifier` | `string` | Template, Required | Unique user identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCustomerEnrollmentResponse](../../doc/models/get-customer-enrollment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetCustomerEnrollmentResponse> result = await accountApi.GetAuthCustomerEnrollmentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomerEnrollmentResponseErrorException)
    {
       // TODO: Handle GetCustomerEnrollmentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCustomerEnrollmentResponseErrorException`](../../doc/models/get-customer-enrollment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCustomerEnrollmentResponseErrorException`](../../doc/models/get-customer-enrollment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCustomerEnrollmentResponseErrorException`](../../doc/models/get-customer-enrollment-response-error-exception.md) |


# Od Eligibility Check

Performs an overdraft eligibility check for the specified account based on the inquiry date.

```csharp
OdEligibilityCheckAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.OdEligibilityCheckResponse](../../doc/models/od-eligibility-check-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<OdEligibilityCheckResponse> result = await accountApi.OdEligibilityCheckAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is OdEligibilityCheckResponseErrorException)
    {
       // TODO: Handle OdEligibilityCheckResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`OdEligibilityCheckResponseErrorException`](../../doc/models/od-eligibility-check-response-error-exception.md) |
| 500 | Internal Server Error | [`OdEligibilityCheckResponseErrorException`](../../doc/models/od-eligibility-check-response-error-exception.md) |
| 503 | Service Unavailable | [`OdEligibilityCheckResponseErrorException`](../../doc/models/od-eligibility-check-response-error-exception.md) |


# Get Tax Document No Doc Type

- Retrieve an INT-1099 form for a specific year

This endpoint allows the retrieval of an INT-1099 form for a specific year. INT-1099 forms are only available for interest-bearing accounts that earn $10 USD or more in interest per year.

Note: Contact your Green Dot liaison for assistance with configuration.

```csharp
GetTaxDocumentNoDocTypeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int year)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `year` | `int` | Template, Required | Tax year for the document. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetDocumentResponse](../../doc/models/get-document-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
int year = 248;
try
{
    ApiResponse<GetDocumentResponse> result = await accountApi.GetTaxDocumentNoDocTypeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        year
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetDocumentResponseErrorException)
    {
       // TODO: Handle GetDocumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |
| 500 | Internal Server Error | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |
| 503 | Service Unavailable | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |


# Get Tax Document

- Retrieve different type form for a specific year

This endpoint allows the retrieval of different type form for a specific year. Like INT-1099,S-1042 forms,etc.

Note: Contact your Green Dot liaison for assistance with configuration.

```csharp
GetTaxDocumentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int year,
    int docType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `year` | `int` | Template, Required | Tax year for the document. |
| `docType` | `int` | Template, Required | Document type (see DocumentRequestType enum). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetDocumentResponse](../../doc/models/get-document-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
int year = 248;
int docType = 2;
try
{
    ApiResponse<GetDocumentResponse> result = await accountApi.GetTaxDocumentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        year,
        docType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetDocumentResponseErrorException)
    {
       // TODO: Handle GetDocumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |
| 500 | Internal Server Error | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |
| 503 | Service Unavailable | [`GetDocumentResponseErrorException`](../../doc/models/get-document-response-error-exception.md) |


# Get List Tax Document No Doc Type

- Retrieve an INT-1099 form

This endpoint allows the retrieval of an INT-1099 form. INT-1099 forms are only available for interest-bearing accounts that earn $10 USD or more in interest per year.

Note: Contact your Green Dot liaison for assistance with configuration.

```csharp
GetListTaxDocumentNoDocTypeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetListDocumentResponse](../../doc/models/get-list-document-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetListDocumentResponse> result = await accountApi.GetListTaxDocumentNoDocTypeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetListDocumentResponseErrorException)
    {
       // TODO: Handle GetListDocumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |
| 500 | Internal Server Error | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |
| 503 | Service Unavailable | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |


# Get List Tax Document

- Retrieve tax documents for the account by type

Note: Contact your Green Dot liaison for assistance with configuration.

```csharp
GetListTaxDocumentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    int docType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |
| `docType` | `int` | Template, Required | Document type (see DocumentRequestType enum). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetListDocumentResponse](../../doc/models/get-list-document-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
int docType = 2;
try
{
    ApiResponse<GetListDocumentResponse> result = await accountApi.GetListTaxDocumentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        docType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetListDocumentResponseErrorException)
    {
       // TODO: Handle GetListDocumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |
| 500 | Internal Server Error | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |
| 503 | Service Unavailable | [`GetListDocumentResponseErrorException`](../../doc/models/get-list-document-response-error-exception.md) |


# Get Account Fees

This endpoint allows to retrieve the fee summary of certian account. It returns the prior month fees and the year-to-date fees in this fee summary.

**Http Status Codes**

 <table><thead><tr><th>Status Code</th><th>Code</th><th>Sub Code</th><th>Description</th></tr></thead><tbody><tr><td>200</td><td>0</td><td>0</td><td>API operation was successful.</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: authorization prefix none bearer</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: invalid authorization format</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: invalid authorization token</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: expired authorization token</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: out of credential scopes</td></tr><tr><td>401</td><td></td><td></td><td>Unauthorized: invalid program code</td></tr><tr><td>404</td><td>10</td><td>0</td><td>Account Not Found.</td></tr><tr><td>400</td><td>1000</td><td>0</td><td>The program code in the API path is unknown.</td></tr><tr><td>503</td><td>4610</td><td>4611</td><td>PRODUCT_NOT_SUPPORT_FEE</td></tr></tbody></table>


```csharp
GetAccountFeesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAccountFeesResponse](../../doc/models/get-account-fees-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAccountFeesResponse> result = await accountApi.GetAccountFeesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAccountFeesResponseErrorException)
    {
       // TODO: Handle GetAccountFeesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAccountFeesResponseErrorException`](../../doc/models/get-account-fees-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAccountFeesResponseErrorException`](../../doc/models/get-account-fees-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAccountFeesResponseErrorException`](../../doc/models/get-account-fees-response-error-exception.md) |


# Get Account Type

Retrieves the type of the specified account, such as checking, savings, or other supported types. Useful for partners to determine account capabilities.

```csharp
GetAccountTypeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | Unique request tracking identifier (X-GD-RequestId header). |
| `programCode` | `string` | Template, Required | Partner program code for the account. |
| `accountIdentifier` | `string` | Template, Required | Unique account identifier (UID or GUID). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAccountTypeResponse](../../doc/models/get-account-type-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAccountTypeResponse> result = await accountApi.GetAccountTypeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAccountTypeResponseErrorException)
    {
       // TODO: Handle GetAccountTypeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAccountTypeResponseErrorException`](../../doc/models/get-account-type-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAccountTypeResponseErrorException`](../../doc/models/get-account-type-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAccountTypeResponseErrorException`](../../doc/models/get-account-type-response-error-exception.md) |

