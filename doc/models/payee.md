
# Payee

Payee – Represents a payee entity returned in payee search results.
Used to provide details about a merchant or person payee, including name, merchant information, address, and contact details.

## Structure

`Payee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of the payee (merchant or person). |
| `MerchantId` | `string` | Optional | The unique merchant identifier for merchant payees.<br>Null or empty for person payees. |
| `MerchantZipRequired` | `bool?` | Optional | Indicates whether the merchant requires a ZIP code for bill payments. |
| `Address1` | `string` | Optional | The first line of the payee's address. |
| `Address2` | `string` | Optional | The second line of the payee's address (optional). |
| `City` | `string` | Optional | The city of the payee's address. |
| `State` | `string` | Optional | The state or province of the payee's address. |
| `Country` | `string` | Optional | The country of the payee's address (e.g., "US"). |
| `Zip` | `string` | Optional | The ZIP or postal code of the payee's address. |
| `PhoneNumber` | `string` | Optional | The payee's phone number. |

## Example (as JSON)

```json
{
  "name": "name6",
  "merchantId": "merchantId2",
  "merchantZipRequired": false,
  "address1": "address14",
  "address2": "address28"
}
```

