# Product Feature Limits

```csharp
ProductFeatureLimitsApi productFeatureLimitsApi = client.ProductFeatureLimitsApi;
```

## Class Name

`ProductFeatureLimitsApi`


# Get Product Feature Limits

Retrieves the feature limits for a specific product feature within a program, based on the provided program code, product code, feature name, and optional product class and tier class.

```csharp
GetProductFeatureLimitsAsync(
    string xGdRequestId,
    string programCode,
    string productCode,
    string feature,
    string productClass = null,
    string productTierClass = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGdRequestId` | `string` | Header, Required | The unique identifier for the request, provided in the X-GD-RequestId header. |
| `programCode` | `string` | Template, Required | The code identifying the program. |
| `productCode` | `string` | Template, Required | The code identifying the product. |
| `feature` | `string` | Template, Required | The name of the feature for which limits are requested. |
| `productClass` | `string` | Query, Optional | The class of the product (optional). |
| `productTierClass` | `string` | Query, Optional | The tier class of the product (optional). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetProductFeatureLimitsResponse](../../doc/models/get-product-feature-limits-response.md).

## Example Usage

```csharp
string xGdRequestId = "X-GD-RequestId8";
string programCode = "programCode0";
string productCode = "productCode8";
string feature = "feature4";
try
{
    ApiResponse<GetProductFeatureLimitsResponse> result = await productFeatureLimitsApi.GetProductFeatureLimitsAsync(
        xGdRequestId,
        programCode,
        productCode,
        feature
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is GetProductFeatureLimitsResponseErrorException)
    {
       // TODO: Handle GetProductFeatureLimitsResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | [`GetProductFeatureLimitsResponseErrorException`](../../doc/models/get-product-feature-limits-response-error-exception.md) |
| 500 | Internal Server Error | [`GetProductFeatureLimitsResponseErrorException`](../../doc/models/get-product-feature-limits-response-error-exception.md) |
| 503 | Service Unavailable | [`GetProductFeatureLimitsResponseErrorException`](../../doc/models/get-product-feature-limits-response-error-exception.md) |

