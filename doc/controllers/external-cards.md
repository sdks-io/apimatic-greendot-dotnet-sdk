# External Cards

```csharp
ExternalCardsApi externalCardsApi = client.ExternalCardsApi;
```

## Class Name

`ExternalCardsApi`

## Methods

* [Add External Card](../../doc/controllers/external-cards.md#add-external-card)
* [Get External Card Profile](../../doc/controllers/external-cards.md#get-external-card-profile)


# Add External Card

Adds or validates an external bank card for a customer using encrypted card data. This endpoint is intended for external and general use.

```csharp
AddExternalCardAsync(
    string programCode,
    string xGdRequestId,
    Models.AddExternalCardEncryptedRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the external card context. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |
| `body` | [`AddExternalCardEncryptedRequest`](../../doc/models/add-external-card-encrypted-request.md) | Body, Optional | The encrypted request payload containing external card details. See Gd.Bos.DataTransfer.Request.AddExternalCardEncryptedRequest for details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AddExternalCardResponse](../../doc/models/add-external-card-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<AddExternalCardResponse> result = await externalCardsApi.AddExternalCardAsync(
        programCode,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AddExternalCardResponseErrorException)
    {
       // TODO: Handle AddExternalCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`AddExternalCardResponseErrorException`](../../doc/models/add-external-card-response-error-exception.md) |
| 500 | Internal Server Error | [`AddExternalCardResponseErrorException`](../../doc/models/add-external-card-response-error-exception.md) |
| 503 | Service Unavailable | [`AddExternalCardResponseErrorException`](../../doc/models/add-external-card-response-error-exception.md) |


# Get External Card Profile

Retrieves the external card profile for a customer using the provided customer token.

```csharp
GetExternalCardProfileAsync(
    string programCode,
    string customerToken,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code for the external card context. |
| `customerToken` | `string` | Template, Required | The unique customer token identifying the customer profile. |
| `xGdRequestId` | `string` | Header, Required | A unique request identifier for tracking and logging. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetExternalCardProfileResponse](../../doc/models/get-external-card-profile-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string customerToken = "customerToken8";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<GetExternalCardProfileResponse> result = await externalCardsApi.GetExternalCardProfileAsync(
        programCode,
        customerToken,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetExternalCardProfileResponseErrorException)
    {
       // TODO: Handle GetExternalCardProfileResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetExternalCardProfileResponseErrorException`](../../doc/models/get-external-card-profile-response-error-exception.md) |
| 500 | Internal Server Error | [`GetExternalCardProfileResponseErrorException`](../../doc/models/get-external-card-profile-response-error-exception.md) |
| 503 | Service Unavailable | [`GetExternalCardProfileResponseErrorException`](../../doc/models/get-external-card-profile-response-error-exception.md) |

