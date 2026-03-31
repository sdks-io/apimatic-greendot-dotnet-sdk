# Interest Rate

```csharp
InterestRateApi interestRateApi = client.InterestRateApi;
```

## Class Name

`InterestRateApi`

## Methods

* [Get Interest Rate Tiers Retrieveslistall Interest](../../doc/controllers/interest-rate.md#get-interest-rate-tiers-retrieveslistall-interest)
* [Add Interest Rate Tier](../../doc/controllers/interest-rate.md#add-interest-rate-tier)
* [Update Interest Rate Tier](../../doc/controllers/interest-rate.md#update-interest-rate-tier)
* [Delete Interest Rate Tier](../../doc/controllers/interest-rate.md#delete-interest-rate-tier)
* [Add Program Interest Rate Tier](../../doc/controllers/interest-rate.md#add-program-interest-rate-tier)
* [Update Program Interest Rate Tier](../../doc/controllers/interest-rate.md#update-program-interest-rate-tier)
* [Add Interest Rate Change Request](../../doc/controllers/interest-rate.md#add-interest-rate-change-request)


# Get Interest Rate Tiers Retrieveslistall Interest

Returns a list of all Interest Rate Tiers and Annual Percentage Yields based on purseIdentifier<br>This endpoint allows Partners to retrieve a list of all Interest Rate Tiers and Annual Percentage Yields (APYs) associated with a specific purseIdentifier.<br>Note: Interest Rate Tiers that are deleted will not be included in responses to this endpoint.

```csharp
GetInterestRateTiersRetrieveslistallInterestAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The account identifier (GUID format) for which to retrieve interest rate tiers. |
| `purseIdentifier` | `string` | Template, Required | The purse identifier (GUID format) for which to retrieve interest rate tiers. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPurseInterestRateTiersResponse](../../doc/models/get-purse-interest-rate-tiers-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<GetPurseInterestRateTiersResponse> result = await interestRateApi.GetInterestRateTiersRetrieveslistallInterestAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPurseInterestRateTiersResponseErrorException)
    {
       // TODO: Handle GetPurseInterestRateTiersResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPurseInterestRateTiersResponseErrorException`](../../doc/models/get-purse-interest-rate-tiers-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPurseInterestRateTiersResponseErrorException`](../../doc/models/get-purse-interest-rate-tiers-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPurseInterestRateTiersResponseErrorException`](../../doc/models/get-purse-interest-rate-tiers-response-error-exception.md) |


# Add Interest Rate Tier

This endpoint allows Partners to add Interest Rate Tiers to an existing primary and savings purses.<br><br>Notes: <br>• The interestYieldStartDate will be set to the current date, if you are adding an interestRateTier to the purse for the first time.
<br>• If the interestYieldStartDate is not provided, the accountCycleDay will be on or after the current date of the request.
<br>• If the purse already has an interestRateTier applied, then the interestYieldStartDate will be set to the next anniversary of the billing cycle.
<br>• The next anniversary of the billing cycle will be returned as the accountCycleDay in the POST /enrollments, GET /accounts, and GET /enrollments endpoint responses.
<br>• The interestYieldEndDate of the previous Interest Rate Tier on the purse is automatically set to the day before the new Interest Rate.
<br>• If the purse has no Interest Rate Tiers applied yet, and autoAlignStartDate is False then the interestYieldStartDate is set to the current date of the request, otherwise it is set to the date provided in the request. On the new additional tiers, when the autoAlignStartDate is True, the interestYieldStartDate is set to start on the next accountCycleDay (Bill Cycle Date).

```csharp
AddInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier,
    Models.AddInterestRateTierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The account identifier (GUID format) for which to add the interest rate tier. |
| `purseIdentifier` | `string` | Template, Required | The purse identifier (GUID format) for which to add the interest rate tier. |
| `body` | [`AddInterestRateTierRequest`](../../doc/models/add-interest-rate-tier-request.md) | Body, Optional | The request object containing details of the interest rate tier to add. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddInterestRateTierResponse](../../doc/models/add-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
try
{
    ApiResponse<AddInterestRateTierResponse> result = await interestRateApi.AddInterestRateTierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddInterestRateTierResponseErrorException)
    {
       // TODO: Handle AddInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddInterestRateTierResponseErrorException`](../../doc/models/add-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`AddInterestRateTierResponseErrorException`](../../doc/models/add-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`AddInterestRateTierResponseErrorException`](../../doc/models/add-interest-rate-tier-response-error-exception.md) |


# Update Interest Rate Tier

This endpoint allows Partners to:

- Add an end date to an interest rate tier
- Remove an end date from an interest rate tier
- Update an interest rate tier end date
- End an interest rate tier on a user’s account by adding an end date.
- Remove an end date from an interest rate tier and return it to active on a user’s account.
- Update an interest rate tier end date to the day before the next bill cycle date.

How to add an end date to an interest rate tier:

- An interestRateTier can be ended or closed by adding an end date to it. Simply call PUT /purses/{purseIdentifier}/interestRateTier/{interestRateTierIdentifier} with:
  - A valid interestRateTierIdentifier
  - A valid end date (must be in the future and the last day of a monthly cycle for the account)
  - Note: The interestRateTier that the end date is being applied to, cannot have an end date already and it must have the most recent start date if there are multiple tiers on the account.
- An interestRateTier that is scheduled to start at a future date can be updated if it has a valid interestRateTierIdentifier and a valid interestRateTier enum.
  - Simply call PUT /purses/{purseIdentifier}/interestRateTier/{interestRateTierIdentifier} to update.
  - Note: Adding an end date to an interestRateTier and updating an interestRateTier that is scheduled to start at a future date can both be done in a single call. So, submitting a valid end date AND a new interestRateTier will update both fields.

How to remove an end date from an interest rate tier:

- Partner calls PUT …/purses/{purseIdentifier}/interestRateTier/{interestRateTierIdentifier} and the following is true:
  - Current interest rate tier has an end date that is today or in the future
  - No interest rate tier is scheduled to follow the current interest rate tier
  - removeEndDateFlag is true
  - Optional interestYieldEndDate is provided – Ignored if removeEndDateFlag is true
- The end date is removed, and the interest rate tier remains active.

How to update an end date on an interest rate tier:

- Partner calls PUT …/purses/{purseIdentifier}/interestRateTier/{interestRateTierIdentifier} and the following is true:
  - Current interest rate tier has an end date that is today or in the future
  - Provided interest rate tier has an end date that is today or in the future
  - No interest rate tier is scheduled to follow the current interest rate tier
- The interest rate tier end date is updated to:
  - The day before the next bill cycle on or after the new interestYieldEndDate
  - If no interestYieldEndDate is provided, the day before the very next bill cycle date occurs
- The updated end date is included in the response.

```csharp
UpdateInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier,
    string interestRateTierIdentifier,
    Models.UpdateInterestRateTierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The account identifier (GUID format) for which to update the interest rate tier. |
| `purseIdentifier` | `string` | Template, Required | The purse identifier (GUID format) for which to update the interest rate tier. |
| `interestRateTierIdentifier` | `string` | Template, Required | The interest rate tier identifier (GUID format) to update. |
| `body` | [`UpdateInterestRateTierRequest`](../../doc/models/update-interest-rate-tier-request.md) | Body, Optional | The request object containing details of the interest rate tier update. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateInterestRateTierResponse](../../doc/models/update-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
string interestRateTierIdentifier = "interestRateTierIdentifier4";
try
{
    ApiResponse<UpdateInterestRateTierResponse> result = await interestRateApi.UpdateInterestRateTierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier,
        interestRateTierIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateInterestRateTierResponseErrorException)
    {
       // TODO: Handle UpdateInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateInterestRateTierResponseErrorException`](../../doc/models/update-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateInterestRateTierResponseErrorException`](../../doc/models/update-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateInterestRateTierResponseErrorException`](../../doc/models/update-interest-rate-tier-response-error-exception.md) |


# Delete Interest Rate Tier

This endpoint allows Partners to delete interest rate tiers.

- Delete Interest Rate Tier

```csharp
DeleteInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string purseIdentifier,
    string interestRateTierIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `accountIdentifier` | `string` | Template, Required | The account identifier (GUID format) for which to delete the interest rate tier. |
| `purseIdentifier` | `string` | Template, Required | The purse identifier (GUID format) for which to delete the interest rate tier. |
| `interestRateTierIdentifier` | `string` | Template, Required | The interest rate tier identifier (GUID format) to delete. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeleteInterestRateTierResponse](../../doc/models/delete-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string purseIdentifier = "purseIdentifier0";
string interestRateTierIdentifier = "interestRateTierIdentifier4";
try
{
    ApiResponse<DeleteInterestRateTierResponse> result = await interestRateApi.DeleteInterestRateTierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        purseIdentifier,
        interestRateTierIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeleteInterestRateTierResponseErrorException)
    {
       // TODO: Handle DeleteInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeleteInterestRateTierResponseErrorException`](../../doc/models/delete-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`DeleteInterestRateTierResponseErrorException`](../../doc/models/delete-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`DeleteInterestRateTierResponseErrorException`](../../doc/models/delete-interest-rate-tier-response-error-exception.md) |


# Add Program Interest Rate Tier

This endpoint allows Partners to create a new interest rate tier.

```csharp
AddProgramInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    Models.AddProgramInterestRateTierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `body` | [`AddProgramInterestRateTierRequest`](../../doc/models/add-program-interest-rate-tier-request.md) | Body, Optional | The request object containing details of the program interest rate tier to add. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddProgramInterestRateTierResponse](../../doc/models/add-program-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<AddProgramInterestRateTierResponse> result = await interestRateApi.AddProgramInterestRateTierAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddProgramInterestRateTierResponseErrorException)
    {
       // TODO: Handle AddProgramInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddProgramInterestRateTierResponseErrorException`](../../doc/models/add-program-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`AddProgramInterestRateTierResponseErrorException`](../../doc/models/add-program-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`AddProgramInterestRateTierResponseErrorException`](../../doc/models/add-program-interest-rate-tier-response-error-exception.md) |


# Update Program Interest Rate Tier

This endpoint allows Partners to update an existing interest rate tier.

```csharp
UpdateProgramInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    Models.UpdateProgramInterestRateTierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `body` | [`UpdateProgramInterestRateTierRequest`](../../doc/models/update-program-interest-rate-tier-request.md) | Body, Optional | The request object containing details of the program interest rate tier to update. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdateProgramInterestRateTierResponse](../../doc/models/update-program-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<UpdateProgramInterestRateTierResponse> result = await interestRateApi.UpdateProgramInterestRateTierAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdateProgramInterestRateTierResponseErrorException)
    {
       // TODO: Handle UpdateProgramInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdateProgramInterestRateTierResponseErrorException`](../../doc/models/update-program-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdateProgramInterestRateTierResponseErrorException`](../../doc/models/update-program-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdateProgramInterestRateTierResponseErrorException`](../../doc/models/update-program-interest-rate-tier-response-error-exception.md) |


# Add Interest Rate Change Request

This endpoint allows Partners to create a new interest rate change request.

```csharp
AddInterestRateChangeRequestAsync(
    string xGdRequestId,
    string programCode,
    Models.AddInterestRateChangeRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier from the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the request. |
| `body` | [`AddInterestRateChangeRequest`](../../doc/models/add-interest-rate-change-request.md) | Body, Optional | The request object containing details of the interest rate change request. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddInterestRateChangeRequestResponse](../../doc/models/add-interest-rate-change-request-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<AddInterestRateChangeRequestResponse> result = await interestRateApi.AddInterestRateChangeRequestAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddInterestRateChangeRequestResponseErrorException)
    {
       // TODO: Handle AddInterestRateChangeRequestResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddInterestRateChangeRequestResponseErrorException`](../../doc/models/add-interest-rate-change-request-response-error-exception.md) |
| 500 | Internal Server Error | [`AddInterestRateChangeRequestResponseErrorException`](../../doc/models/add-interest-rate-change-request-response-error-exception.md) |
| 503 | Service Unavailable | [`AddInterestRateChangeRequestResponseErrorException`](../../doc/models/add-interest-rate-change-request-response-error-exception.md) |

