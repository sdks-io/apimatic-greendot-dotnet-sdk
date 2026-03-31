# VIP Feature

```csharp
VipFeatureApi vipFeatureApi = client.VipFeatureApi;
```

## Class Name

`VipFeatureApi`

## Methods

* [Update Feature](../../doc/controllers/vip-feature.md#update-feature)
* [Get Features](../../doc/controllers/vip-feature.md#get-features)
* [Get Features for Showcase](../../doc/controllers/vip-feature.md#get-features-for-showcase)


# Update Feature

· Enroll or Unenroll a Customer into or from an Additional Account Feature.<br>· Negative Balance:   The Negative Balance feature is available to be used by Partners. This feature can only be requested during onboarding.<br>·  Feature ID: NB100 – Negative balance $100 feature code.  Depending on the terms and conditions included in the daa that is accepted during account registration, some features may need to be explicitly accepted via the PUT /accounts endpoint.  Initially, all programs will be configured to not enforce terms acceptance.  Once the system is configured to enforce terms acceptance for a feature, any customer that does not accept the terms for that feature will not be allowed to use the feature.  For any programs, where customers are already using features that may require explicit terms acceptance, a data backfill will be required for those customers prior to enforcement being enabled.  Please work with your Green Dot Account Manager and/or Product Manager to understand the impact and transition plan for your program and features.<br>· UCB 1 – 4:  UCB tiers are cash back reward tiers based on program setup. These features are mutually exclusive. For example, if a customer is enrolled in UCB 1, then they cannot be enrolled in UCB 2, 3, or 4.<br>  However, a customer can be enrolled in NB100 and a UCB feature. For example, NB100 and UCB 2.<br>· Remote Check Deposit Tiers (RCDTier):   Check Deposit Tiers are required to use MRDC and to manage MRDC hold periods on an account.<br>· CDTiers are mutually exclusive, meaning an account can only be enrolled in one CDTier at a time.<br>· Call PUT /accounts/{accountIdentifier}/features/{featureId} to assign a CDTier to an account.<br>

```csharp
UpdateFeatureAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string featureId,
    Models.UpdateFeatureRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. |
| `featureId` | `string` | Template, Required | The feature identifier to enroll or unenroll. |
| `body` | [`UpdateFeatureRequest`](../../doc/models/update-feature-request.md) | Body, Optional | The request payload containing feature update details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateFeatureResponse](../../doc/models/update-feature-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string featureId = "featureId4";
try
{
    ApiResponse<UpdateFeatureResponse> result = await vipFeatureApi.UpdateFeatureAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        featureId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateFeatureResponseErrorException)
    {
       // TODO: Handle UpdateFeatureResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateFeatureResponseErrorException`](../../doc/models/update-feature-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateFeatureResponseErrorException`](../../doc/models/update-feature-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateFeatureResponseErrorException`](../../doc/models/update-feature-response-error-exception.md) |


# Get Features

Allows Partners to retrieve the active features that customers are enrolled in, including the startDate and expiredDate of the features.

```csharp
GetFeaturesAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeaturesResponse](../../doc/models/get-features-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetFeaturesResponse> result = await vipFeatureApi.GetFeaturesAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeaturesResponseErrorException)
    {
       // TODO: Handle GetFeaturesResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeaturesResponseErrorException`](../../doc/models/get-features-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeaturesResponseErrorException`](../../doc/models/get-features-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeaturesResponseErrorException`](../../doc/models/get-features-response-error-exception.md) |


# Get Features for Showcase

Allows Partners to retrieve: The active features that customers are enrolled in

- The startDate and expiredDate of the features

```csharp
GetFeaturesForShowcaseAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier for the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetFeaturesForShowcaseResponse](../../doc/models/get-features-for-showcase-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetFeaturesForShowcaseResponse> result = await vipFeatureApi.GetFeaturesForShowcaseAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetFeaturesForShowcaseResponseErrorException)
    {
       // TODO: Handle GetFeaturesForShowcaseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetFeaturesForShowcaseResponseErrorException`](../../doc/models/get-features-for-showcase-response-error-exception.md) |
| 500 | Internal Server Error | [`GetFeaturesForShowcaseResponseErrorException`](../../doc/models/get-features-for-showcase-response-error-exception.md) |
| 503 | Service Unavailable | [`GetFeaturesForShowcaseResponseErrorException`](../../doc/models/get-features-for-showcase-response-error-exception.md) |

