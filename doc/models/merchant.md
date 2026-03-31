
# Merchant

Represents merchant details for a payment transaction.
Contains merchant identification, industry, and address information.

## Structure

`Merchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `string` | Optional | The unique identifier for the merchant. |
| `MerchantName` | `string` | Optional | The name of the merchant. |
| `MerchantIndustryCode` | `string` | Optional | The industry code for the merchant (e.g., "5411" for grocery stores). |
| `MerchantIndustryCategory` | `string` | Optional | The industry category for the merchant. |
| `MerchantIndustryDescription` | `string` | Optional | The industry description for the merchant. |
| `AddressLine1` | `string` | Optional | The first line of the merchant's address. |
| `City` | `string` | Optional | The city where the merchant is located. |
| `PostalCode` | `string` | Optional | The postal code for the merchant's address. |
| `StateProvReg` | `string` | Optional | The state, province, or region for the merchant's address. |
| `Country` | `string` | Optional | The country where the merchant is located. |

## Example (as JSON)

```json
{
  "merchantId": "merchantId8",
  "merchantName": "merchantName2",
  "merchantIndustryCode": "merchantIndustryCode2",
  "merchantIndustryCategory": "merchantIndustryCategory2",
  "merchantIndustryDescription": "merchantIndustryDescription4"
}
```

