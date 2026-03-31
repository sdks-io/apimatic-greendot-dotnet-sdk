
# Get Product Feature Limits Response

Represents the API response containing the feature limits for a product.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to convey a list of feature limits, such as transaction or usage restrictions, for a given product.

## Structure

`GetProductFeatureLimitsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Limits` | [`List<FeatureLimit>`](../../doc/models/feature-limit.md) | Optional | Gets or sets the list of feature limits associated with the product.<br>Each Gd.Bos.DataTransfer.FeatureLimit describes a specific type of limit, such as amount, frequency, or count restrictions.<br>Serialized as "limits" in the response payload. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "limits": [
    {
      "limitType": "limitType8",
      "frequency": "frequency4",
      "minAmount": "minAmount2",
      "maxAmount": "maxAmount6",
      "countLimit": "countLimit8"
    },
    {
      "limitType": "limitType8",
      "frequency": "frequency4",
      "minAmount": "minAmount2",
      "maxAmount": "maxAmount6",
      "countLimit": "countLimit8"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

