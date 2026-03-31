
# E Gift Catalog Item

Represents an item in the eGift catalog, including product details, configuration, and metadata.

## Structure

`EGiftCatalogItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductId` | `string` | Optional | Gets or sets the unique identifier for the product. |
| `Universalproductcode` | `string` | Optional | Gets or sets the universal product code (UPC) for the product. |
| `ProductConfigurationId` | `string` | Optional | Gets or sets the product configuration identifier. |
| `Category` | `List<string>` | Optional | Gets or sets the categories associated with the product. |
| `ProductDescription` | `string` | Optional | Gets or sets the description of the product. |
| `FrontImage` | `string` | Optional | Gets or sets the URL or path to the front image of the product. |
| `ImageSize` | `string` | Optional | Gets or sets the size of the product image. |
| `Tier` | `int?` | Optional | Gets or sets the tier of the product. |
| `RewardPercentage` | `double?` | Optional | Gets or sets the reward percentage for the product. |
| `ProductName` | `string` | Optional | Gets or sets the name of the product. |
| `BrandName` | `string` | Optional | Gets or sets the brand name associated with the product. |
| `ActivationCharacteristics` | [`DollarValue`](../../doc/models/dollar-value.md) | Optional | Represents a dollar value, which can be either a variable value (with a range) or a set of fixed values. |
| `TermsAndConditions` | `List<string>` | Optional | Gets or sets the terms and conditions for the product. |
| `IsActive` | `bool?` | Optional | Gets or sets a value indicating whether the product is active. |
| `Netgreendotcommision` | `double?` | Optional | Gets or sets the net Green Dot commission for the product. |
| `Productpairingkey` | `string` | Optional | Gets or sets the product pairing key for related products. |
| `Productpairorderingkey` | `string` | Optional | Gets or sets the ordering key for product pairing. |
| `Producttype` | [`Producttype1?`](../../doc/models/producttype-1.md) | Optional | Gets or sets the type of the product. |
| `Productmiscdetails` | `string` | Optional | Gets or sets miscellaneous details about the product. |
| `Createdate` | `DateTime?` | Optional | Gets or sets the creation date of the product record. |
| `Changedate` | `DateTime?` | Optional | Gets or sets the date when the product record was last changed. |
| `DoubleCbPoints` | `int?` | Optional | Gets or sets the double cashback points associated with the product. |

## Example (as JSON)

```json
{
  "productId": "productId0",
  "universalproductcode": "universalproductcode0",
  "productConfigurationId": "productConfigurationId8",
  "category": [
    "category8"
  ],
  "productDescription": "productDescription4"
}
```

