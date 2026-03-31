# Custom Card

```csharp
CustomCardApi customCardApi = client.CustomCardApi;
```

## Class Name

`CustomCardApi`

## Methods

* [Get Custom Card](../../doc/controllers/custom-card.md#get-custom-card)
* [Create Custom Card](../../doc/controllers/custom-card.md#create-custom-card)
* [Cancel Custom Card](../../doc/controllers/custom-card.md#cancel-custom-card)


# Get Custom Card

Retrieve and use the Custom Card ID to request a custom card. How it works:

- Call GET /programs/{programCode}/accounts/{accountIdentifier}/paymentInstruments/{paymentInstrumentIdentifier}
- If a custom card is available, your response will contain the customCardImageIdentifier field, which is a unique identifier for the custom card.
- Call GET /programs/{programCode}/userIdentifiers/{userIdentifier}/getCustomCard?customCardImageIdentifier=GUID
  - Search for the custom card you are looking for using the customCardImageIdentifier.
  - If the custom card is found, you will receive a response containing the custom card information.
  - If the custom card is not found, you will receive the following:
    - Code: 4
    - Subcode: 1024
    - Description: customCardImageIdentifier not found or not supplied.

Note: GET customCard can be called with or without the customCardImageIdentifier. Sample response: GET paymentInstrument element.

```csharp
GetCustomCardAsync(
    string xGdRequestId,
    string programCode,
    string userIdentifier,
    string customCardImageIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `userIdentifier` | `string` | Template, Required | The unique identifier for the user whose custom card is being retrieved. |
| `customCardImageIdentifier` | `string` | Query, Optional | The unique identifier for the custom card image (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetCustomCardResponse](../../doc/models/get-custom-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<GetCustomCardResponse> result = await customCardApi.GetCustomCardAsync(
        xGdRequestId,
        programCode,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetCustomCardResponseErrorException)
    {
       // TODO: Handle GetCustomCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetCustomCardResponseErrorException`](../../doc/models/get-custom-card-response-error-exception.md) |
| 500 | Internal Server Error | [`GetCustomCardResponseErrorException`](../../doc/models/get-custom-card-response-error-exception.md) |
| 503 | Service Unavailable | [`GetCustomCardResponseErrorException`](../../doc/models/get-custom-card-response-error-exception.md) |


# Create Custom Card

Creates a custom card for a user using the provided image data and user identifier.

```csharp
CreateCustomCardAsync(
    string xGdRequestId,
    string programCode,
    string userIdentifier,
    Models.CreateCustomCardRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `userIdentifier` | `string` | Template, Required | The unique identifier for the user creating the custom card. |
| `body` | [`CreateCustomCardRequest`](../../doc/models/create-custom-card-request.md) | Body, Optional | The request payload containing custom card creation details.<br><br>- <b>ImageData</b>: The image data for the custom card.<br><br>- <b>UserIdentifier</b>: The unique identifier for the user. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateCustomCardResponse](../../doc/models/create-custom-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<CreateCustomCardResponse> result = await customCardApi.CreateCustomCardAsync(
        xGdRequestId,
        programCode,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateCustomCardResponseErrorException)
    {
       // TODO: Handle CreateCustomCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateCustomCardResponseErrorException`](../../doc/models/create-custom-card-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateCustomCardResponseErrorException`](../../doc/models/create-custom-card-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateCustomCardResponseErrorException`](../../doc/models/create-custom-card-response-error-exception.md) |


# Cancel Custom Card

Cancels a custom card for a user using the provided user identifier.

```csharp
CancelCustomCardAsync(
    string xGdRequestId,
    string programCode,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context. |
| `userIdentifier` | `string` | Template, Required | The unique identifier for the user whose custom card is being canceled. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CancelCustomCardResponse](../../doc/models/cancel-custom-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string userIdentifier = "userIdentifier6";
try
{
    ApiResponse<CancelCustomCardResponse> result = await customCardApi.CancelCustomCardAsync(
        xGdRequestId,
        programCode,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CancelCustomCardResponseErrorException)
    {
       // TODO: Handle CancelCustomCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CancelCustomCardResponseErrorException`](../../doc/models/cancel-custom-card-response-error-exception.md) |
| 500 | Internal Server Error | [`CancelCustomCardResponseErrorException`](../../doc/models/cancel-custom-card-response-error-exception.md) |
| 503 | Service Unavailable | [`CancelCustomCardResponseErrorException`](../../doc/models/cancel-custom-card-response-error-exception.md) |

