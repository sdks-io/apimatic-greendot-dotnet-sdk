# Cashback Reward

```csharp
CashbackRewardApi cashbackRewardApi = client.CashbackRewardApi;
```

## Class Name

`CashbackRewardApi`

## Methods

* [Get Cashback Reward Business Process Rules](../../doc/controllers/cashback-reward.md#get-cashback-reward-business-process-rules)
* [Get Cashback Reward Summary](../../doc/controllers/cashback-reward.md#get-cashback-reward-summary)
* [Get Cashback Reward Inquiry](../../doc/controllers/cashback-reward.md#get-cashback-reward-inquiry)
* [OBS Redeem](../../doc/controllers/cashback-reward.md#obs-redeem)
* [Redeem](../../doc/controllers/cashback-reward.md#redeem)
* [OBS Inquiry](../../doc/controllers/cashback-reward.md#obs-inquiry)


# Get Cashback Reward Business Process Rules

Retrieve a list of process rules to determine customer cashback percentage incentives for which accountholders are eligible.

```csharp
GetCashbackRewardBusinessProcessRulesAsync(
    string xGdRequestId,
    string programCode,
    string features = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |
| `features` | `string` | Query, Optional | The comma-separated list of features to filter business process rules (e.g., "tier1,tier2"). Optional. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCashbackRewardBusinessProcessRulesResponse](../../doc/models/get-cashback-reward-business-process-rules-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetCashbackRewardBusinessProcessRulesResponse> result = await cashbackRewardApi.GetCashbackRewardBusinessProcessRulesAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCashbackRewardBusinessProcessRulesResponseErrorException)
    {
       // TODO: Handle GetCashbackRewardBusinessProcessRulesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCashbackRewardBusinessProcessRulesResponseErrorException`](../../doc/models/get-cashback-reward-business-process-rules-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCashbackRewardBusinessProcessRulesResponseErrorException`](../../doc/models/get-cashback-reward-business-process-rules-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCashbackRewardBusinessProcessRulesResponseErrorException`](../../doc/models/get-cashback-reward-business-process-rules-response-error-exception.md) |


# Get Cashback Reward Summary

Provides accountholders the following:

- A summary of how much cashback rewards they’ve earned based off their tier level within specific time frames
- Cashback rewards in their statements
- Categorized cashback rewards earned for different merchants

```csharp
GetCashbackRewardSummaryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startDate = null,
    string endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier for the account. |
| `startDate` | `string` | Query, Optional | The start date for the summary period. Optional. |
| `endDate` | `string` | Query, Optional | The end date for the summary period. Optional. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCashbackRewardSummaryResponse](../../doc/models/get-cashback-reward-summary-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCashbackRewardSummaryResponse> result = await cashbackRewardApi.GetCashbackRewardSummaryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCashbackRewardSummaryResponseErrorException)
    {
       // TODO: Handle GetCashbackRewardSummaryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCashbackRewardSummaryResponseErrorException`](../../doc/models/get-cashback-reward-summary-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCashbackRewardSummaryResponseErrorException`](../../doc/models/get-cashback-reward-summary-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCashbackRewardSummaryResponseErrorException`](../../doc/models/get-cashback-reward-summary-response-error-exception.md) |


# Get Cashback Reward Inquiry

Provides accountholders the following:

- Eligibility for redemption
- List of redeemable items
- Redeemable amount
- Account identifier
- Finished period amount
- Unfinished period amount
- Total redeemed amount
- Period in months
- Yearly capable amount
- Next redemption generation date
- Remaining capable amount
- Accrued cycle months

```csharp
GetCashbackRewardInquiryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCashbackRewardInquiryResponse](../../doc/models/get-cashback-reward-inquiry-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCashbackRewardInquiryResponse> result = await cashbackRewardApi.GetCashbackRewardInquiryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCashbackRewardInquiryResponseErrorException)
    {
       // TODO: Handle GetCashbackRewardInquiryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCashbackRewardInquiryResponseErrorException`](../../doc/models/get-cashback-reward-inquiry-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCashbackRewardInquiryResponseErrorException`](../../doc/models/get-cashback-reward-inquiry-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCashbackRewardInquiryResponseErrorException`](../../doc/models/get-cashback-reward-inquiry-response-error-exception.md) |


# OBS Redeem

Redeems eligible cashback rewards for the specified account using OBS (Online Banking System). Returns the account identifier and the redeemed cashback amount.

```csharp
ObsRedeemAsync(
    string xGdRequestId,
    string accountIdentifier,
    string programCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ObsRedeemResponse](../../doc/models/obs-redeem-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string programCode = "programCode0";
try
{
    ApiResponse<ObsRedeemResponse> result = await cashbackRewardApi.ObsRedeemAsync(
        xGdRequestId,
        accountIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ObsRedeemResponseErrorException)
    {
       // TODO: Handle ObsRedeemResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ObsRedeemResponseErrorException`](../../doc/models/obs-redeem-response-error-exception.md) |
| 500 | Internal Server Error | [`ObsRedeemResponseErrorException`](../../doc/models/obs-redeem-response-error-exception.md) |
| 503 | Service Unavailable | [`ObsRedeemResponseErrorException`](../../doc/models/obs-redeem-response-error-exception.md) |


# Redeem

Redeems eligible cashback rewards for the specified account. Returns the account identifier and the redeemed cashback amount.

```csharp
RedeemAsync(
    string xGdRequestId,
    string accountIdentifier,
    string programCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. Required. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CashbackRewardRedeemResponse](../../doc/models/cashback-reward-redeem-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string accountIdentifier = "accountIdentifier2";
string programCode = "programCode0";
try
{
    ApiResponse<CashbackRewardRedeemResponse> result = await cashbackRewardApi.RedeemAsync(
        xGdRequestId,
        accountIdentifier,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CashbackRewardRedeemResponseErrorException)
    {
       // TODO: Handle CashbackRewardRedeemResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CashbackRewardRedeemResponseErrorException`](../../doc/models/cashback-reward-redeem-response-error-exception.md) |
| 500 | Internal Server Error | [`CashbackRewardRedeemResponseErrorException`](../../doc/models/cashback-reward-redeem-response-error-exception.md) |
| 503 | Service Unavailable | [`CashbackRewardRedeemResponseErrorException`](../../doc/models/cashback-reward-redeem-response-error-exception.md) |


# OBS Inquiry

Provides accountholders with details about cashback rewards inquiry for OBS (Online Banking System).

```csharp
ObsInquiryAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. |
| `programCode` | `string` | Template, Required | The program code for the cashback reward context. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCashbackRewardObsInquiryResponse](../../doc/models/get-cashback-reward-obs-inquiry-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetCashbackRewardObsInquiryResponse> result = await cashbackRewardApi.ObsInquiryAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCashbackRewardObsInquiryResponseErrorException)
    {
       // TODO: Handle GetCashbackRewardObsInquiryResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCashbackRewardObsInquiryResponseErrorException`](../../doc/models/get-cashback-reward-obs-inquiry-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCashbackRewardObsInquiryResponseErrorException`](../../doc/models/get-cashback-reward-obs-inquiry-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCashbackRewardObsInquiryResponseErrorException`](../../doc/models/get-cashback-reward-obs-inquiry-response-error-exception.md) |

