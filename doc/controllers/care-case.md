# Care Case

```csharp
CareCaseApi careCaseApi = client.CareCaseApi;
```

## Class Name

`CareCaseApi`


# Create Care Case

Create customer support cases. How it works:

- The partner’s customer creates a case using their mobile app by calling POST programs/{programCode}/customerCare/cases.
- A new case for the customer is created in Salesforce for Green Dot’s agents, allowing them to handle the case.
- The partner receives the case number in their response details. The case number can also be displayed to the customer.

```csharp
CreateCareCaseAsync(
    string xGdRequestId,
    string programCode,
    Models.CareCaseRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for tracking and logging. Should be a GUID. |
| `programCode` | `string` | Template, Required | The program code identifying the BaaS program context for the care case. |
| `body` | [`CareCaseRequest`](../../doc/models/care-case-request.md) | Body, Optional | The request payload containing customer care case details.<br><br>- <b>Subject</b>: The subject of the customer's inquiry.<br><br>- <b>FirstName</b>: The customer's first name.<br><br>- <b>LastName</b>: The customer's last name.<br><br>- <b>CustomerQuestion</b>: The question or issue submitted by the customer.<br><br>- <b>EmailAddress</b>: The customer's email address.<br><br>- <b>AccountIdentifier</b>: The unique identifier for the customer's account.<br><br>- <b>PhoneNumbers</b>: The customer's phone number and type.<br><br>- <b>Device</b>: Device information from which the request originated.<br><br>- <b>AccountHolderIdentifier</b>: The unique identifier for the account holder. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CareCaseResponse](../../doc/models/care-case-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<CareCaseResponse> result = await careCaseApi.CreateCareCaseAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CareCaseResponseErrorException)
    {
       // TODO: Handle CareCaseResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CareCaseResponseErrorException`](../../doc/models/care-case-response-error-exception.md) |
| 500 | Internal Server Error | [`CareCaseResponseErrorException`](../../doc/models/care-case-response-error-exception.md) |
| 503 | Service Unavailable | [`CareCaseResponseErrorException`](../../doc/models/care-case-response-error-exception.md) |

