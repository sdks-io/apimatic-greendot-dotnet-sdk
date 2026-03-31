# Products

```csharp
ProductsApi productsApi = client.ProductsApi;
```

## Class Name

`ProductsApi`


# Get Product Interest Rate Tier

Returns a list of all Interest Rate Tiers and Annual Percentage Yields based on productCode. This endpoint allows Partners to retrieve a list of all Interest Rate Tiers and Annual Percentage Yields (APYs) associated with a specific productCode.

```csharp
GetProductInterestRateTierAsync(
    string xGdRequestId,
    string programCode,
    string productCode,
    DateTime? effectiveDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique request identifier provided in the request header. |
| `programCode` | `string` | Template, Required | The code of the program to which the product belongs. |
| `productCode` | `string` | Template, Required | The code of the product for which interest rate tiers are requested. |
| `effectiveDate` | `DateTime?` | Query, Optional | The effective date for which the interest rate tiers are to be retrieved. If not provided, the current date is used. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetProductInterestRateTierResponse](../../doc/models/get-product-interest-rate-tier-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string productCode = "productCode8";
try
{
    ApiResponse<GetProductInterestRateTierResponse> result = await productsApi.GetProductInterestRateTierAsync(
        xGdRequestId,
        programCode,
        productCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetProductInterestRateTierResponseErrorException)
    {
       // TODO: Handle GetProductInterestRateTierResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetProductInterestRateTierResponseErrorException`](../../doc/models/get-product-interest-rate-tier-response-error-exception.md) |
| 500 | Internal Server Error | [`GetProductInterestRateTierResponseErrorException`](../../doc/models/get-product-interest-rate-tier-response-error-exception.md) |
| 503 | Service Unavailable | [`GetProductInterestRateTierResponseErrorException`](../../doc/models/get-product-interest-rate-tier-response-error-exception.md) |

