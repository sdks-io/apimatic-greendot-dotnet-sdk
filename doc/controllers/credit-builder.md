# Credit Builder

```csharp
CreditBuilderApi creditBuilderApi = client.CreditBuilderApi;
```

## Class Name

`CreditBuilderApi`


# Enroll

Enroll a user in the Credit Builder program

```csharp
EnrollAsync(
    string xGdRequestId,
    string programCode,
    Models.CreditBuilderEnrollRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the X-GD-RequestId header for tracking the request. |
| `programCode` | `string` | Template, Required | The program code identifying the program for which the user is enrolling in Credit Builder. |
| `body` | [`CreditBuilderEnrollRequest`](../../doc/models/credit-builder-enroll-request.md) | Body, Optional | The enrollment request payload containing account identifier and terms acceptances. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreditBuilderEnrollResponse](../../doc/models/credit-builder-enroll-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<CreditBuilderEnrollResponse> result = await creditBuilderApi.EnrollAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreditBuilderEnrollResponseErrorException)
    {
       // TODO: Handle CreditBuilderEnrollResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreditBuilderEnrollResponseErrorException`](../../doc/models/credit-builder-enroll-response-error-exception.md) |
| 500 | Internal Server Error | [`CreditBuilderEnrollResponseErrorException`](../../doc/models/credit-builder-enroll-response-error-exception.md) |
| 503 | Service Unavailable | [`CreditBuilderEnrollResponseErrorException`](../../doc/models/credit-builder-enroll-response-error-exception.md) |

