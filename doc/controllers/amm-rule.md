# AMM Rule

```csharp
AmmRuleApi ammRuleApi = client.AmmRuleApi;
```

## Class Name

`AmmRuleApi`

## Methods

* [Create Rule](../../doc/controllers/amm-rule.md#create-rule)
* [Delete Rule](../../doc/controllers/amm-rule.md#delete-rule)
* [Update Rule](../../doc/controllers/amm-rule.md#update-rule)
* [Update Rule Priority](../../doc/controllers/amm-rule.md#update-rule-priority)
* [Get Rules by Account Id](../../doc/controllers/amm-rule.md#get-rules-by-account-id)
* [Get Rules by Target Account Id](../../doc/controllers/amm-rule.md#get-rules-by-target-account-id)
* [Update Rule Status](../../doc/controllers/amm-rule.md#update-rule-status)


# Create Rule

Adds a new Auto Money Movement (AMM) rule to the specified account. Once applied, money can be automatically moved based on the rule parameters.

```csharp
CreateRuleAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.CreateAmmRuleRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account to which the rule will be applied. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`CreateAmmRuleRequest`](../../doc/models/create-amm-rule-request.md) | Body, Optional | The request payload containing AMM rule details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateAmmRuleResponse](../../doc/models/create-amm-rule-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreateAmmRuleResponse> result = await ammRuleApi.CreateRuleAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateAmmRuleResponseErrorException)
    {
       // TODO: Handle CreateAmmRuleResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateAmmRuleResponseErrorException`](../../doc/models/create-amm-rule-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateAmmRuleResponseErrorException`](../../doc/models/create-amm-rule-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateAmmRuleResponseErrorException`](../../doc/models/create-amm-rule-response-error-exception.md) |


# Delete Rule

Deletes an Auto Money Movement (AMM) rule for the specified account and rule ID.

```csharp
DeleteRuleAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.DeleteAmmRuleRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the rule. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`DeleteAmmRuleRequest`](../../doc/models/delete-amm-rule-request.md) | Body, Optional | The request payload containing the rule ID to delete. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteAmmRuleResponse](../../doc/models/delete-amm-rule-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<DeleteAmmRuleResponse> result = await ammRuleApi.DeleteRuleAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteAmmRuleResponseErrorException)
    {
       // TODO: Handle DeleteAmmRuleResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteAmmRuleResponseErrorException`](../../doc/models/delete-amm-rule-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteAmmRuleResponseErrorException`](../../doc/models/delete-amm-rule-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteAmmRuleResponseErrorException`](../../doc/models/delete-amm-rule-response-error-exception.md) |


# Update Rule

Updates the details of an existing Auto Money Movement (AMM) rule for the specified account and rule ID.

```csharp
UpdateRuleAsync(
    string programCode,
    string accountIdentifier,
    long ruleId,
    string xGdRequestId,
    Models.UpdateAmmRuleRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the rule. |
| `ruleId` | `long` | Template, Required | The unique identifier for the rule to update. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`UpdateAmmRuleRequest`](../../doc/models/update-amm-rule-request.md) | Body, Optional | The request payload containing updated AMM rule details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateAmmRuleResponse](../../doc/models/update-amm-rule-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
long ruleId = 170L;
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdateAmmRuleResponse> result = await ammRuleApi.UpdateRuleAsync(
        programCode,
        accountIdentifier,
        ruleId,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateAmmRuleResponseErrorException)
    {
       // TODO: Handle UpdateAmmRuleResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateAmmRuleResponseErrorException`](../../doc/models/update-amm-rule-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateAmmRuleResponseErrorException`](../../doc/models/update-amm-rule-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateAmmRuleResponseErrorException`](../../doc/models/update-amm-rule-response-error-exception.md) |


# Update Rule Priority

Updates the priorities of multiple Auto Money Movement (AMM) rules for the specified account.

```csharp
UpdateRulePriorityAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.UpdateAmmRulePriorityRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the rules. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`UpdateAmmRulePriorityRequest`](../../doc/models/update-amm-rule-priority-request.md) | Body, Optional | The request payload containing rule priorities to update. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateAmmRulePriorityResponse](../../doc/models/update-amm-rule-priority-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
UpdateAmmRulePriorityRequest body = new UpdateAmmRulePriorityRequest
{
    RulePriorities = new List<AmmRulePriority>
    {
        new AmmRulePriority
        {
        },
    },
};

try
{
    ApiResponse<UpdateAmmRulePriorityResponse> result = await ammRuleApi.UpdateRulePriorityAsync(
        programCode,
        accountIdentifier,
        xGdRequestId,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateAmmRulePriorityResponseErrorException)
    {
       // TODO: Handle UpdateAmmRulePriorityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateAmmRulePriorityResponseErrorException`](../../doc/models/update-amm-rule-priority-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateAmmRulePriorityResponseErrorException`](../../doc/models/update-amm-rule-priority-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateAmmRulePriorityResponseErrorException`](../../doc/models/update-amm-rule-priority-response-error-exception.md) |


# Get Rules by Account Id

Retrieves the Auto Money Movement (AMM) rules for the specified account and rule status.

```csharp
GetRulesByAccountIdAsync(
    string programCode,
    string accountIdentifier,
    string ruleStatus,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account whose rules are being retrieved. |
| `ruleStatus` | `string` | Template, Required | The status of the rules to filter by (e.g., Active, Inactive). |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAmmRuleResponse](../../doc/models/get-amm-rule-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string ruleStatus = "ruleStatus0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetAmmRuleResponse> result = await ammRuleApi.GetRulesByAccountIdAsync(
        programCode,
        accountIdentifier,
        ruleStatus,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAmmRuleResponseErrorException)
    {
       // TODO: Handle GetAmmRuleResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |


# Get Rules by Target Account Id

Retrieves the Auto Money Movement (AMM) rules for the specified target account, with optional filters for rule status, transfer type, and rule IDs.

```csharp
GetRulesByTargetAccountIdAsync(
    string programCode,
    string accountIdentifier,
    string ruleStatus,
    string xGdRequestId,
    bool? includeTransactions = null,
    string transferType = null,
    string ruleIds = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the target account whose rules are being retrieved. |
| `ruleStatus` | `string` | Template, Required | The status of the rules to filter by (e.g., Active, Inactive). |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `includeTransactions` | `bool?` | Query, Optional | Whether to include transactions in the response. |
| `transferType` | `string` | Query, Optional | The transfer type to filter by (optional). |
| `ruleIds` | `string` | Query, Optional | A comma-separated list of rule IDs to filter by (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAmmRuleResponse](../../doc/models/get-amm-rule-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string ruleStatus = "ruleStatus0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetAmmRuleResponse> result = await ammRuleApi.GetRulesByTargetAccountIdAsync(
        programCode,
        accountIdentifier,
        ruleStatus,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAmmRuleResponseErrorException)
    {
       // TODO: Handle GetAmmRuleResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAmmRuleResponseErrorException`](../../doc/models/get-amm-rule-response-error-exception.md) |


# Update Rule Status

Updates the status, name, maximum cap amount, or fixed transfer amount for a specific Auto Money Movement (AMM) rule based on rule ID.

```csharp
UpdateRuleStatusAsync(
    string programCode,
    string accountIdentifier,
    long ruleId,
    string xGdRequestId,
    Models.UpdateAmmRuleStatusRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account associated with the rule. |
| `ruleId` | `long` | Template, Required | The unique identifier for the rule to update. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `body` | [`UpdateAmmRuleStatusRequest`](../../doc/models/update-amm-rule-status-request.md) | Body, Optional | The request payload containing the rule ID and new status. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateAmmRuleStatusResponse](../../doc/models/update-amm-rule-status-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
long ruleId = 170L;
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdateAmmRuleStatusResponse> result = await ammRuleApi.UpdateRuleStatusAsync(
        programCode,
        accountIdentifier,
        ruleId,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateAmmRuleStatusResponseErrorException)
    {
       // TODO: Handle UpdateAmmRuleStatusResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateAmmRuleStatusResponseErrorException`](../../doc/models/update-amm-rule-status-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateAmmRuleStatusResponseErrorException`](../../doc/models/update-amm-rule-status-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateAmmRuleStatusResponseErrorException`](../../doc/models/update-amm-rule-status-response-error-exception.md) |

