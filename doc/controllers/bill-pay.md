# Bill Pay

```csharp
BillPayApi billPayApi = client.BillPayApi;
```

## Class Name

`BillPayApi`

## Methods

* [Create Payee](../../doc/controllers/bill-pay.md#create-payee)
* [Get Payee List](../../doc/controllers/bill-pay.md#get-payee-list)
* [Get Payee](../../doc/controllers/bill-pay.md#get-payee)
* [Update Payee](../../doc/controllers/bill-pay.md#update-payee)
* [Delete Payee](../../doc/controllers/bill-pay.md#delete-payee)
* [Search Payee](../../doc/controllers/bill-pay.md#search-payee)
* [Create Payment](../../doc/controllers/bill-pay.md#create-payment)
* [Get Payment List](../../doc/controllers/bill-pay.md#get-payment-list)
* [Get Payment](../../doc/controllers/bill-pay.md#get-payment)
* [Update Payment](../../doc/controllers/bill-pay.md#update-payment)
* [Delete Payment](../../doc/controllers/bill-pay.md#delete-payment)


# Create Payee

Create a new payee for a customer’s account.<br/>
• A payee can be a merchant or a person.<br/>
• A Person payee is a custom individual not listed in Green Dot’s vendor payee directory, so the full address information must be provided in order to send the bill payment.<br/>
• This endpoint allows the creation of a new payee for a customer’s account.<br/>
• The payee can be used for future bill payments.<br/>
• The response includes the new payee identifier and status.<br/>
• The payeeType must be either 'Merchant' or 'Person'.<br/>
• For merchant payees, merchantId should be provided.<br/>
• For person payees, full address and contact information must be provided.<br/>
• The accountIdentifier must be a valid GUID.<br/>
• The requestId must be provided in the X-GD-RequestId header for idempotency and tracking.<br/>

```csharp
CreatePayeeAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.CreatePayeeRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. This identifies the specific program context for the payee. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account to which the payee will be added. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `body` | [`CreatePayeeRequest`](../../doc/models/create-payee-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreatePayeeRequest object containing payee details such as name, type, and address information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePayeeResponse](../../doc/models/create-payee-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreatePayeeResponse> result = await billPayApi.CreatePayeeAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreatePayeeResponseErrorException)
    {
       // TODO: Handle CreatePayeeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreatePayeeResponseErrorException`](../../doc/models/create-payee-response-error-exception.md) |
| 500 | Internal Server Error | [`CreatePayeeResponseErrorException`](../../doc/models/create-payee-response-error-exception.md) |
| 503 | Service Unavailable | [`CreatePayeeResponseErrorException`](../../doc/models/create-payee-response-error-exception.md) |


# Get Payee List

Retrieves all active payees for a given account. This endpoint allows a list of all active payees to be retrieved according to their accountIdentifier.

```csharp
GetPayeeListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve payees. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPayeeListResponse](../../doc/models/get-payee-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetPayeeListResponse> result = await billPayApi.GetPayeeListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPayeeListResponseErrorException)
    {
       // TODO: Handle GetPayeeListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPayeeListResponseErrorException`](../../doc/models/get-payee-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPayeeListResponseErrorException`](../../doc/models/get-payee-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPayeeListResponseErrorException`](../../doc/models/get-payee-list-response-error-exception.md) |


# Get Payee

<br/>•Retrieves payee information for a given payee identifier. <br/>•If a customer has been enrolled in BillPay and has added at least one Payee, <br/>•call the endpoint and include the payeeID. <br/>•The API will use the payeeID provided to retrieve and return the associated Payee information in the response.

```csharp
GetPayeeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string payeeIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payee. Must be a valid GUID. |
| `payeeIdentifier` | `string` | Template, Required | The unique identifier of the payee to retrieve. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPayeeResponse](../../doc/models/get-payee-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string payeeIdentifier = "payeeIdentifier4";
try
{
    ApiResponse<GetPayeeResponse> result = await billPayApi.GetPayeeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        payeeIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPayeeResponseErrorException)
    {
       // TODO: Handle GetPayeeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPayeeResponseErrorException`](../../doc/models/get-payee-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPayeeResponseErrorException`](../../doc/models/get-payee-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPayeeResponseErrorException`](../../doc/models/get-payee-response-error-exception.md) |


# Update Payee

Update existing payee information. This endpoint allows an existing payee’s information to be updated using the payeeIdentifier. The payee can be a merchant or a person. You must provide the payeeIdentifier, accountIdentifier, and the updated payee details in the request body. The response contains the result of the update operation.

```csharp
UpdatePayeeAsync(
    string programCode,
    string accountIdentifier,
    string payeeIdentifier,
    string xGdRequestId,
    Models.UpdatePayeeRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payee. Must be a valid GUID. |
| `payeeIdentifier` | `string` | Template, Required | The unique identifier of the payee to update. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `body` | [`UpdatePayeeRequest`](../../doc/models/update-payee-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdatePayeeRequest object containing updated payee information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdatePayeeResponse](../../doc/models/update-payee-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string payeeIdentifier = "payeeIdentifier4";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdatePayeeResponse> result = await billPayApi.UpdatePayeeAsync(
        programCode,
        accountIdentifier,
        payeeIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdatePayeeResponseErrorException)
    {
       // TODO: Handle UpdatePayeeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdatePayeeResponseErrorException`](../../doc/models/update-payee-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdatePayeeResponseErrorException`](../../doc/models/update-payee-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdatePayeeResponseErrorException`](../../doc/models/update-payee-response-error-exception.md) |


# Delete Payee

Deletes an existing payee from a user’s account using the payeeIdentifier. Once the payee is deleted, all associated scheduled bill payments will be canceled as well.

```csharp
DeletePayeeAsync(
    string programCode,
    string accountIdentifier,
    string payeeIdentifier,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payee. Must be a valid GUID. |
| `payeeIdentifier` | `string` | Template, Required | The unique identifier of the payee to delete. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeletePayeeResponse](../../doc/models/delete-payee-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string payeeIdentifier = "payeeIdentifier4";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<DeletePayeeResponse> result = await billPayApi.DeletePayeeAsync(
        programCode,
        accountIdentifier,
        payeeIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeletePayeeResponseErrorException)
    {
       // TODO: Handle DeletePayeeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeletePayeeResponseErrorException`](../../doc/models/delete-payee-response-error-exception.md) |
| 500 | Internal Server Error | [`DeletePayeeResponseErrorException`](../../doc/models/delete-payee-response-error-exception.md) |
| 503 | Service Unavailable | [`DeletePayeeResponseErrorException`](../../doc/models/delete-payee-response-error-exception.md) |


# Search Payee

This endpoint allows you to search for a payee in the payee directory by name.
<br/>• To search the payee directory, you must enter a minimum of 3 characters and a maximum of 32 characters from the payee’s name.
<br/>• Once the search is completed, a list of payee names that match the searched payee name will be returned.
<br/>• This endpoint applies to merchant payees only. To add a payee, you must first use the search payee API to locate the payee and their merchantId in the directory.
<br/>• The payee name search is a full text search, so the payee’s full name must be provided.
<br/>• This endpoint is not designed for rapid asynchronous calls, because it pulls not only the payee’s names, but also the payee’s complete profile information. Requests may be denied if too many are called in a short period of time.
<br/>• Therefore, a two second wait is required between each search.
<br/>• Partners should submit payee search requests after the customer stops typing or after the response to the initial payee search request is received.

```csharp
SearchPayeeAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.SearchPayeeRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to search payees. Must be a valid GUID. |
| `body` | [`SearchPayeeRequest`](../../doc/models/search-payee-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.SearchPayeeRequest object containing the payee name to search for. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SearchPayeeResponse](../../doc/models/search-payee-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<SearchPayeeResponse> result = await billPayApi.SearchPayeeAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SearchPayeeResponseErrorException)
    {
       // TODO: Handle SearchPayeeResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SearchPayeeResponseErrorException`](../../doc/models/search-payee-response-error-exception.md) |
| 500 | Internal Server Error | [`SearchPayeeResponseErrorException`](../../doc/models/search-payee-response-error-exception.md) |
| 503 | Service Unavailable | [`SearchPayeeResponseErrorException`](../../doc/models/search-payee-response-error-exception.md) |


# Create Payment

Schedule a Bill Payment. <br/>• This endpoint allows the scheduling of a one-time or recurring future bill payment to the selected payee, using their payeeIdentifier. <br/>• Recurring future bill payments: The payee needs to be added using POST /billpayPayees to obtain a payeeIdentifier.The frequencyType is required. If the recurring billPay schedule has an ending date, then the paymentEndDate should be the same date.If the recurring billPay schedule is unknown, the paymentEndDate can be set to null.<br/>• The send date set at the time when the original recurring bill payment was scheduled will be revised automatically when the deliver by date lands on either a weekend or federal holiday to ensure there is enough time (5 business days) for the check to arrive by the original expected date.Once the payee is added, the paymentIdentifier will be assigned for the recurring future bill payment.<br/>• The confirmation number will also be returned to the user for schedule confirmation. The scheduled bill payment will be debited from the user’s account on the payment date.After the first scheduled bill payment is processed, future recurring bill payments will be automatically scheduled for the next payment due date, based on frequencyType. Note: If there are issues with debiting a payment, it can be retried up to two times the same morning. <br/>• If the payment still fails, the paymentStatus will show as failed and it will not be tried again. Terms and Conditions Enforcement Depending on the terms and conditions included in the daa that is accepted during account registration, some features may need to be explicitly accepted via the PUT /accounts endpoint.Initially, all programs will be configured to not enforce terms acceptance.Once the system is configured to enforce terms acceptance for a feature, any customer that does not accept the terms for that feature will not be allowed to use the feature.<br/>• For any programs, where customers are already using features that may require explicit terms acceptance, a data backfill will be required for those customers prior to enforcement being enabled.Please work with your Green Dot Account Manager and/or Product Manager to understand the impact and transition plan for your program and features. Bill Pay Transaction Limits Programs configured for Bill Pay will have a $7,500 limit per Bill Pay transaction. Note: Some programs may have custom limits configured for Bill Pay transactions.

```csharp
CreatePaymentAsync(
    string programCode,
    string accountIdentifier,
    string xGdRequestId,
    Models.CreatePaymentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account from which the payment will be made. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `body` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.CreatePaymentRequest object containing payment details such as amount, payee, and schedule. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreatePaymentResponse](../../doc/models/create-payment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<CreatePaymentResponse> result = await billPayApi.CreatePaymentAsync(
        programCode,
        accountIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreatePaymentResponseErrorException)
    {
       // TODO: Handle CreatePaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreatePaymentResponseErrorException`](../../doc/models/create-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`CreatePaymentResponseErrorException`](../../doc/models/create-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`CreatePaymentResponseErrorException`](../../doc/models/create-payment-response-error-exception.md) |


# Get Payment List

Retrieves a list of payments for an account, with optional filtering and pagination.
<br/>• This endpoint allows you to view payments associated with the specified account.
<br/>• You can filter results by starting and ending payment dates, as well as by payment status.
<br/>• Pagination options are available via the offset and pageSize query parameters.
<br/>• The response includes payment details such as payee, amount, status, and payment dates.

```csharp
GetPaymentListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string startingPaymentDate = null,
    string endingPaymentDate = null,
    string statusFilter = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account for which to retrieve payments. Must be a valid GUID. |
| `startingPaymentDate` | `string` | Query, Optional | The start date for filtering payments (optional, format: yyyy-MM-dd). |
| `endingPaymentDate` | `string` | Query, Optional | The end date for filtering payments (optional, format: yyyy-MM-dd). |
| `statusFilter` | `string` | Query, Optional | The status filter for payments (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetAllPaymentResponse](../../doc/models/get-all-payment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetAllPaymentResponse> result = await billPayApi.GetPaymentListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetAllPaymentResponseErrorException)
    {
       // TODO: Handle GetAllPaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetAllPaymentResponseErrorException`](../../doc/models/get-all-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetAllPaymentResponseErrorException`](../../doc/models/get-all-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetAllPaymentResponseErrorException`](../../doc/models/get-all-payment-response-error-exception.md) |


# Get Payment

Retrieves the details of a scheduled bill payment for the specified account and payment identifier. <br/>• This endpoint returns payment information such as payee, status, amount, schedule, delivery, memo, and confirmation details.

```csharp
GetPaymentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payment. Must be a valid GUID. |
| `paymentIdentifier` | `string` | Template, Required | The unique identifier of the payment to retrieve. Must be a valid GUID. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPaymentResponse](../../doc/models/get-payment-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentIdentifier = "paymentIdentifier6";
try
{
    ApiResponse<GetPaymentResponse> result = await billPayApi.GetPaymentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPaymentResponseErrorException)
    {
       // TODO: Handle GetPaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPaymentResponseErrorException`](../../doc/models/get-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPaymentResponseErrorException`](../../doc/models/get-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPaymentResponseErrorException`](../../doc/models/get-payment-response-error-exception.md) |


# Update Payment

Update Scheduled Bill Payment. This endpoint allows the scheduled bill payment to be updated, using the paymentIdentifier.
<br/>• A one-time Bill Pay schedule cannot be changed to a recurring schedule by changing the frequencyType, because one time and recurring bill pay are under different model schema.
<br/>• To change Bill Pay schedules, the customer must delete the one-time bill Pay schedule and create a new recurring bill Pay schedule.
<br/>• The frequencyType for recurring bill Pay schedules cannot be changed to oneTime or the frequencyType that was previously set for the bill Pay schedule.
<br/>• The frequencyType of 'oneTime' cannot be updated to another frequencyType. Recurring frequencyType can be updated to another recurring frequencyType (i.e. weekly or every2weeks, etc.), except oneTime.

```csharp
UpdatePaymentAsync(
    string programCode,
    string accountIdentifier,
    string paymentIdentifier,
    string xGdRequestId,
    Models.UpdatePaymentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payment. Must be a valid GUID. |
| `paymentIdentifier` | `string` | Template, Required | The unique identifier of the payment to update. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |
| `body` | [`UpdatePaymentRequest`](../../doc/models/update-payment-request.md) | Body, Optional | The Gd.Bos.DataTransfer.Request.UpdatePaymentRequest object containing updated payment information. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdatePaymentResponse](../../doc/models/update-payment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentIdentifier = "paymentIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<UpdatePaymentResponse> result = await billPayApi.UpdatePaymentAsync(
        programCode,
        accountIdentifier,
        paymentIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdatePaymentResponseErrorException)
    {
       // TODO: Handle UpdatePaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdatePaymentResponseErrorException`](../../doc/models/update-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdatePaymentResponseErrorException`](../../doc/models/update-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdatePaymentResponseErrorException`](../../doc/models/update-payment-response-error-exception.md) |


# Delete Payment

Deletes or cancels a scheduled bill payment using the paymentIdentifier. Both one-time and recurring scheduled bill payments can be deleted. Once deleted, the payment will no longer be processed or available for future operations.

```csharp
DeletePaymentAsync(
    string programCode,
    string accountIdentifier,
    string paymentIdentifier,
    string xGdRequestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `programCode` | `string` | Template, Required | The program code associated with the partner implementation. |
| `accountIdentifier` | `string` | Template, Required | The unique identifier of the account associated with the payment. Must be a valid GUID. |
| `paymentIdentifier` | `string` | Template, Required | The unique identifier of the payment to delete. Must be a valid GUID. |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier for idempotency and tracking. Must be provided in the X-GD-RequestId header. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DeletePaymentResponse](../../doc/models/delete-payment-response.md).

## Example Usage

```csharp
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentIdentifier = "paymentIdentifier6";
string xGdRequestId = "X-GD-RequestId8";
try
{
    ApiResponse<DeletePaymentResponse> result = await billPayApi.DeletePaymentAsync(
        programCode,
        accountIdentifier,
        paymentIdentifier,
        xGdRequestId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DeletePaymentResponseErrorException)
    {
       // TODO: Handle DeletePaymentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`DeletePaymentResponseErrorException`](../../doc/models/delete-payment-response-error-exception.md) |
| 500 | Internal Server Error | [`DeletePaymentResponseErrorException`](../../doc/models/delete-payment-response-error-exception.md) |
| 503 | Service Unavailable | [`DeletePaymentResponseErrorException`](../../doc/models/delete-payment-response-error-exception.md) |

