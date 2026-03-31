# Payment Instrument

```csharp
PaymentInstrumentApi paymentInstrumentApi = client.PaymentInstrumentApi;
```

## Class Name

`PaymentInstrumentApi`

## Methods

* [Get Payment Instrument](../../doc/controllers/payment-instrument.md#get-payment-instrument)
* [Set Pin](../../doc/controllers/payment-instrument.md#set-pin)
* [Get Payment Instrument List](../../doc/controllers/payment-instrument.md#get-payment-instrument-list)
* [Complete Registration](../../doc/controllers/payment-instrument.md#complete-registration)
* [Verify Pin](../../doc/controllers/payment-instrument.md#verify-pin)
* [Validate Card](../../doc/controllers/payment-instrument.md#validate-card)
* [Activate Card via Account Identifier](../../doc/controllers/payment-instrument.md#activate-card-via-account-identifier)
* [Activate Card via Payment Instrument Identifier](../../doc/controllers/payment-instrument.md#activate-card-via-payment-instrument-identifier)
* [Activate Card for Prelogin](../../doc/controllers/payment-instrument.md#activate-card-for-prelogin)
* [Update Payment Instrument](../../doc/controllers/payment-instrument.md#update-payment-instrument)
* [Get Mail Tracking Info](../../doc/controllers/payment-instrument.md#get-mail-tracking-info)
* [Replace Card Eligibility](../../doc/controllers/payment-instrument.md#replace-card-eligibility)
* [Get Prelogin Validation](../../doc/controllers/payment-instrument.md#get-prelogin-validation)
* [Create Wallet Push Provision](../../doc/controllers/payment-instrument.md#create-wallet-push-provision)


# Get Payment Instrument

Get Payment Instrument Details

```csharp
GetPaymentInstrumentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    string baaSVersion = null,
    string extend = null,
    string usage = null,
    string pciData = null,
    string ipAddress = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account whose payment instrument is being retrieved. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument to retrieve details for. |
| `baaSVersion` | `string` | Header, Optional | The BaaS API version to use for the request. Supported values: "1.0" or "2.0". |
| `extend` | `string` | Query, Optional | Optional. If set to "privatePaymentInstrumentData", includes sensitive payment instrument data in the response. |
| `usage` | `string` | Query, Optional | Optional. Specifies the intended usage context for the payment instrument. Expected values: "cardholder" or "partner". |
| `pciData` | `string` | Query, Optional | Optional. Comma-separated list of PCI data fields to include in the response. Supported values: "pan", "cvv", "exp". |
| `ipAddress` | `string` | Query, Optional | Optional. The IPv4 or IPv6 address of the client making the request. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPaymentInstrumentResponse](../../doc/models/get-payment-instrument-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<GetPaymentInstrumentResponse> result = await paymentInstrumentApi.GetPaymentInstrumentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPaymentInstrumentResponseErrorException)
    {
       // TODO: Handle GetPaymentInstrumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPaymentInstrumentResponseErrorException`](../../doc/models/get-payment-instrument-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPaymentInstrumentResponseErrorException`](../../doc/models/get-payment-instrument-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPaymentInstrumentResponseErrorException`](../../doc/models/get-payment-instrument-response-error-exception.md) |


# Set Pin

Set and Reset an ATM Pin This endpoint gives the partner the ability to update the ATM pin data of a payment instrument.

```csharp
SetPinAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.SetPinRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |
| `body` | [`SetPinRequestEncrypted`](../../doc/models/set-pin-request-encrypted.md) | Body, Optional | The request object containing the encrypted PIN and related data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SetPinResponse](../../doc/models/set-pin-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<SetPinResponse> result = await paymentInstrumentApi.SetPinAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is SetPinResponseErrorException)
    {
       // TODO: Handle SetPinResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`SetPinResponseErrorException`](../../doc/models/set-pin-response-error-exception.md) |
| 500 | Internal Server Error | [`SetPinResponseErrorException`](../../doc/models/set-pin-response-error-exception.md) |
| 503 | Service Unavailable | [`SetPinResponseErrorException`](../../doc/models/set-pin-response-error-exception.md) |


# Get Payment Instrument List

Retrieves a List of Payment Instruments for a Specific Account

```csharp
GetPaymentInstrumentListAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string userIdentifier = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account whose payment instruments are being retrieved. |
| `userIdentifier` | `string` | Query, Optional | Optional. Unique identifier for the user to filter payment instruments. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPaymentInstrumentListResponse](../../doc/models/get-payment-instrument-list-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<GetPaymentInstrumentListResponse> result = await paymentInstrumentApi.GetPaymentInstrumentListAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPaymentInstrumentListResponseErrorException)
    {
       // TODO: Handle GetPaymentInstrumentListResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPaymentInstrumentListResponseErrorException`](../../doc/models/get-payment-instrument-list-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPaymentInstrumentListResponseErrorException`](../../doc/models/get-payment-instrument-list-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPaymentInstrumentListResponseErrorException`](../../doc/models/get-payment-instrument-list-response-error-exception.md) |


# Complete Registration

Create a New Payment Instrument This endpoint may be called after an enrollment is cured using the kycGates/IDV endpoint.

If the parameter "upgradeFlag" is true,it will be upgrade flow.It should insert new product terms, update the history data, send webhook and return upgrade success when upgrade success.

```csharp
CompleteRegistrationAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.CompleteRegistrationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `body` | [`CompleteRegistrationRequest`](../../doc/models/complete-registration-request.md) | Body, Optional | The request object containing registration details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CompleteRegistrationResponse](../../doc/models/complete-registration-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<CompleteRegistrationResponse> result = await paymentInstrumentApi.CompleteRegistrationAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CompleteRegistrationResponseErrorException)
    {
       // TODO: Handle CompleteRegistrationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CompleteRegistrationResponseErrorException`](../../doc/models/complete-registration-response-error-exception.md) |
| 500 | Internal Server Error | [`CompleteRegistrationResponseErrorException`](../../doc/models/complete-registration-response-error-exception.md) |
| 503 | Service Unavailable | [`CompleteRegistrationResponseErrorException`](../../doc/models/complete-registration-response-error-exception.md) |


# Verify Pin

Verify ATM Pin for Payment Instrument

```csharp
VerifyPinAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.VerifyPinRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |
| `body` | [`VerifyPinRequestEncrypted`](../../doc/models/verify-pin-request-encrypted.md) | Body, Optional | The request object containing the encrypted PIN to verify. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.VerifyPinResponse](../../doc/models/verify-pin-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<VerifyPinResponse> result = await paymentInstrumentApi.VerifyPinAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is VerifyPinResponseErrorException)
    {
       // TODO: Handle VerifyPinResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`VerifyPinResponseErrorException`](../../doc/models/verify-pin-response-error-exception.md) |
| 500 | Internal Server Error | [`VerifyPinResponseErrorException`](../../doc/models/verify-pin-response-error-exception.md) |
| 503 | Service Unavailable | [`VerifyPinResponseErrorException`](../../doc/models/verify-pin-response-error-exception.md) |


# Validate Card

Validate Card CVV

```csharp
ValidateCardAsync(
    string xGdRequestId,
    string programCode,
    Models.ValidateCardRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `body` | [`ValidateCardRequestEncrypted`](../../doc/models/validate-card-request-encrypted.md) | Body, Optional | The request object containing encrypted card data for validation. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ValidateCardResponse](../../doc/models/validate-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<ValidateCardResponse> result = await paymentInstrumentApi.ValidateCardAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ValidateCardResponseErrorException)
    {
       // TODO: Handle ValidateCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ValidateCardResponseErrorException`](../../doc/models/validate-card-response-error-exception.md) |
| 500 | Internal Server Error | [`ValidateCardResponseErrorException`](../../doc/models/validate-card-response-error-exception.md) |
| 503 | Service Unavailable | [`ValidateCardResponseErrorException`](../../doc/models/validate-card-response-error-exception.md) |


# Activate Card via Account Identifier

Activate a Card This endpoint gives the partner the ability to activate a card, if the customer (user) has the PAN, Expiration Date, and CVV. Once activated, the payment instrument identifier is returned. Also, the pan must be exactly 16 digits for the card to be activated. Things to Remember:

* There are no limits on activateCard attempts.
* If there is more than one “notActivated” Payment Instrument, when a newer Payment Instrument is “activated”, all older “notActivated” Payment Instruments will be set to “deactivated”.
* Partners who accept Matricula Identification will be allowed to use the last four digits of the ID to activate a customer’s payment instrument(s) (cards). This allows the successful activation of their payment instrument and validation of their card verification value (CVV).

```csharp
ActivateCardViaAccountIdentifierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.ActivateCardRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `body` | [`ActivateCardRequestEncrypted`](../../doc/models/activate-card-request-encrypted.md) | Body, Optional | The request object containing encrypted card activation data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateCardResponse](../../doc/models/activate-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<ActivateCardResponse> result = await paymentInstrumentApi.ActivateCardViaAccountIdentifierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ActivateCardResponseErrorException)
    {
       // TODO: Handle ActivateCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 500 | Internal Server Error | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 503 | Service Unavailable | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |


# Activate Card via Payment Instrument Identifier

Activate Card via Payment Instrument Identifier

```csharp
ActivateCardViaPaymentInstrumentIdentifierAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.ActivateCardWithIdentifierRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |
| `body` | [`ActivateCardWithIdentifierRequest`](../../doc/models/activate-card-with-identifier-request.md) | Body, Optional | The request object containing encrypted card activation data. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateCardResponse](../../doc/models/activate-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<ActivateCardResponse> result = await paymentInstrumentApi.ActivateCardViaPaymentInstrumentIdentifierAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ActivateCardResponseErrorException)
    {
       // TODO: Handle ActivateCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 500 | Internal Server Error | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 503 | Service Unavailable | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |


# Activate Card for Prelogin

Activate Card for Pre-Login

```csharp
ActivateCardForPreloginAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    Models.ActivateCardRequestEncrypted body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `body` | [`ActivateCardRequestEncrypted`](../../doc/models/activate-card-request-encrypted.md) | Body, Optional | The request object containing encrypted card activation data for pre-login. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ActivateCardResponse](../../doc/models/activate-card-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
try
{
    ApiResponse<ActivateCardResponse> result = await paymentInstrumentApi.ActivateCardForPreloginAsync(
        xGdRequestId,
        programCode,
        accountIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ActivateCardResponseErrorException)
    {
       // TODO: Handle ActivateCardResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 500 | Internal Server Error | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |
| 503 | Service Unavailable | [`ActivateCardResponseErrorException`](../../doc/models/activate-card-response-error-exception.md) |


# Update Payment Instrument

Update Lifecycle Event

```csharp
UpdatePaymentInstrumentAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.UpdatePaymentInstrumentRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |
| `body` | [`UpdatePaymentInstrumentRequest`](../../doc/models/update-payment-instrument-request.md) | Body, Optional | The request object containing lifecycle event details. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UpdatePaymentInstrumentResponse](../../doc/models/update-payment-instrument-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<UpdatePaymentInstrumentResponse> result = await paymentInstrumentApi.UpdatePaymentInstrumentAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is UpdatePaymentInstrumentResponseErrorException)
    {
       // TODO: Handle UpdatePaymentInstrumentResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`UpdatePaymentInstrumentResponseErrorException`](../../doc/models/update-payment-instrument-response-error-exception.md) |
| 500 | Internal Server Error | [`UpdatePaymentInstrumentResponseErrorException`](../../doc/models/update-payment-instrument-response-error-exception.md) |
| 503 | Service Unavailable | [`UpdatePaymentInstrumentResponseErrorException`](../../doc/models/update-payment-instrument-response-error-exception.md) |


# Get Mail Tracking Info

Get Delivery Status

```csharp
GetMailTrackingInfoAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TrackMyMailResponse](../../doc/models/track-my-mail-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<TrackMyMailResponse> result = await paymentInstrumentApi.GetMailTrackingInfoAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is TrackMyMailResponseErrorException)
    {
       // TODO: Handle TrackMyMailResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`TrackMyMailResponseErrorException`](../../doc/models/track-my-mail-response-error-exception.md) |
| 500 | Internal Server Error | [`TrackMyMailResponseErrorException`](../../doc/models/track-my-mail-response-error-exception.md) |
| 503 | Service Unavailable | [`TrackMyMailResponseErrorException`](../../doc/models/track-my-mail-response-error-exception.md) |


# Replace Card Eligibility

Get Replace Card Eligibility

```csharp
ReplaceCardEligibilityAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `accountIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the account. |
| `paymentInstrumentIdentifier` | `string` | Template, Required | Unique identifier (UID or GUID) for the payment instrument. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ReplaceCardEligibilityResponse](../../doc/models/replace-card-eligibility-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<ReplaceCardEligibilityResponse> result = await paymentInstrumentApi.ReplaceCardEligibilityAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ReplaceCardEligibilityResponseErrorException)
    {
       // TODO: Handle ReplaceCardEligibilityResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`ReplaceCardEligibilityResponseErrorException`](../../doc/models/replace-card-eligibility-response-error-exception.md) |
| 500 | Internal Server Error | [`ReplaceCardEligibilityResponseErrorException`](../../doc/models/replace-card-eligibility-response-error-exception.md) |
| 503 | Service Unavailable | [`ReplaceCardEligibilityResponseErrorException`](../../doc/models/replace-card-eligibility-response-error-exception.md) |


# Get Prelogin Validation

Validate Card CVV

```csharp
GetPreloginValidationAsync(
    string xGdRequestId,
    string programCode,
    Models.GetPreloginValidationRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | A unique identifier for tracking the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The program code associated with the account. |
| `body` | [`GetPreloginValidationRequest`](../../doc/models/get-prelogin-validation-request.md) | Body, Optional | The request object containing encrypted card data for pre-login validation. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetPreloginValidationResponse](../../doc/models/get-prelogin-validation-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
try
{
    ApiResponse<GetPreloginValidationResponse> result = await paymentInstrumentApi.GetPreloginValidationAsync(
        xGdRequestId,
        programCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetPreloginValidationResponseErrorException)
    {
       // TODO: Handle GetPreloginValidationResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetPreloginValidationResponseErrorException`](../../doc/models/get-prelogin-validation-response-error-exception.md) |
| 500 | Internal Server Error | [`GetPreloginValidationResponseErrorException`](../../doc/models/get-prelogin-validation-response-error-exception.md) |
| 503 | Service Unavailable | [`GetPreloginValidationResponseErrorException`](../../doc/models/get-prelogin-validation-response-error-exception.md) |


# Create Wallet Push Provision

Create wallet OnePay

```csharp
CreateWalletPushProvisionAsync(
    string xGdRequestId,
    string programCode,
    string accountIdentifier,
    string paymentInstrumentIdentifier,
    Models.CreateWalletPushProvisionRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | - |
| `programCode` | `string` | Template, Required | - |
| `accountIdentifier` | `string` | Template, Required | - |
| `paymentInstrumentIdentifier` | `string` | Template, Required | - |
| `body` | [`CreateWalletPushProvisionRequest`](../../doc/models/create-wallet-push-provision-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateWalletPushProvisionResponse](../../doc/models/create-wallet-push-provision-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string accountIdentifier = "accountIdentifier2";
string paymentInstrumentIdentifier = "paymentInstrumentIdentifier8";
try
{
    ApiResponse<CreateWalletPushProvisionResponse> result = await paymentInstrumentApi.CreateWalletPushProvisionAsync(
        xGdRequestId,
        programCode,
        accountIdentifier,
        paymentInstrumentIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is CreateWalletPushProvisionResponseErrorException)
    {
       // TODO: Handle CreateWalletPushProvisionResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`CreateWalletPushProvisionResponseErrorException`](../../doc/models/create-wallet-push-provision-response-error-exception.md) |
| 500 | Internal Server Error | [`CreateWalletPushProvisionResponseErrorException`](../../doc/models/create-wallet-push-provision-response-error-exception.md) |
| 503 | Service Unavailable | [`CreateWalletPushProvisionResponseErrorException`](../../doc/models/create-wallet-push-provision-response-error-exception.md) |

