
# Card Acceptor

Represents the card acceptor involved in a transaction.

## Structure

`CardAcceptor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `string` | Optional | Unique identifier assigned to the merchant. |
| `MerchantName` | `string` | Optional | The name of the merchant where the transaction occurred. |
| `MerchantIndustryCode` | `string` | Optional | The industry code assigned to the merchant. |
| `MerchantIndustryCategory` | `string` | Optional | The industry category of the merchant. |
| `MerchantIndustryDescription` | `string` | Optional | Human-readable description of the merchant's industry. |
| `AddressLine1` | `string` | Optional | The first line of the merchant's address. |
| `City` | `string` | Optional | The city where the merchant is located. |
| `PostalCode` | `string` | Optional | The postal or ZIP code of the merchant's location. |
| `StateProvReg` | `string` | Optional | The state, province, or region of the merchant's address. |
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

