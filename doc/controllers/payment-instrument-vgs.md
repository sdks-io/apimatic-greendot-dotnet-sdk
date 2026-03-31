# Payment Instrument Vgs

```csharp
PaymentInstrumentVgsApi paymentInstrumentVgsApi = client.PaymentInstrumentVgsApi;
```

## Class Name

`PaymentInstrumentVgsApi`


# Get Payment Instrument Vgs

Get Payment Instrument Details

```csharp
GetPaymentInstrumentVgsAsync(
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
| `baaSVersion` | `string` | Header, Optional | The BaaS API version to use for the request. Supported values: "2.0". |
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
    ApiResponse<GetPaymentInstrumentResponse> result = await paymentInstrumentVgsApi.GetPaymentInstrumentVgsAsync(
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

