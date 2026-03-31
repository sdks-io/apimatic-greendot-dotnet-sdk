
# E Gift Catalog Response Error Exception

Represents the response returned for an eGift catalog request.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase to provide standard response metadata and details.
Contains a collection of eGift catalog items and associated sections.

*This model accepts additional fields of type object.*

## Structure

`EGiftCatalogResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CatalogItems` | [`List<EGiftCatalogItem>`](../../doc/models/e-gift-catalog-item.md) | Optional | Gets or sets the collection of eGift catalog items included in the response.<br>Each item represents a product available in the eGift catalog. |
| `Sections` | [`List<Section>`](../../doc/models/section.md) | Optional | Gets or sets the collection of sections associated with the eGift catalog.<br>Each section provides grouping or categorization for catalog items. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "catalogItems": [
    {
      "productId": "productId0",
      "universalproductcode": "universalproductcode0",
      "productConfigurationId": "productConfigurationId8",
      "category": [
        "category8",
        "category9",
        "category0"
      ],
      "productDescription": "productDescription4"
    },
    {
      "productId": "productId0",
      "universalproductcode": "universalproductcode0",
      "productConfigurationId": "productConfigurationId8",
      "category": [
        "category8",
        "category9",
        "category0"
      ],
      "productDescription": "productDescription4"
    }
  ],
  "sections": [
    {
      "tier": 92,
      "title": "title0",
      "description": "description4",
      "templateId": "templateId4",
      "isActive": false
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

